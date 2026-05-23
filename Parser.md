# Parser

Herringbone’s Parser unit turns raw ingested events into structured parse results that downstream services can use for detection, search, and incident workflows.

The Parser unit is made of three services:

- **CardSet** – API for creating, reading, updating, and soft-deleting parse cards
- **Enrichment** – continuous worker that claims unparsed events and runs matching cards
- **Extractor** – stateless internal API that applies regex and JSONPath extraction rules

The current implementation is batch-oriented, context-aware, and designed to let multiple Enrichment replicas process events safely using claim leases.

## Core Data Flow

```mermaid
flowchart LR

subgraph DB[MongoDB]
  EV[(events)]
  ES[(event_state)]
  PC[(parse_cards)]
  PR[(parse_results)]
end

subgraph CS[CardSet API]
  CSCRUD[create/read/update/delete cards]
end

subgraph ENR[Enrichment Worker]
  ECLAIM[claim parsed=false batch]
  ELOAD[load events by events._id]
  ECARDS[load cached parse cards]
  ESELECT[match card selectors]
  EFAST[run fast regex path]
  EFALLBACK[call Extractor fallback]
  EWRITE[write parse_results]
  ESTATE[mark event_state parsed=true]
end

subgraph EXT[Extractor API]
  XPB[POST /parser/extractor/parse/batch]
  XP[POST /parser/extractor/parse]
  XRUN[run regex and JSONPath rules]
end

CSCRUD --> PC
ES --> ECLAIM
ECLAIM --> ELOAD
EV --> ELOAD
ELOAD --> ECARDS
PC --> ECARDS
ECARDS --> ESELECT
ESELECT --> EFAST
EFAST --> EWRITE
EFAST --> EFALLBACK
EFALLBACK --> XPB
EFALLBACK --> XP
XPB --> XRUN
XP --> XRUN
XRUN --> EFALLBACK
EWRITE --> PR
EWRITE --> ESTATE
ESTATE --> ES
```

## Important Semantics

| Field / state | Meaning |
|---|---|
| `event_state.parsed=false` | The event has not completed the Parser stage yet. |
| `event_state.claimed=true` | An Enrichment worker has claimed the event for processing. |
| `event_state.lease_expires_at` | Time when another worker may reclaim the event if the current worker fails. |
| `event_state.parsed=true` | The Parser stage completed. This does **not** mean a card matched. |
| `parse_results` | Stores extracted fields or per-card parser errors. |
| `parse_results.results` | Extracted fields normalized to arrays by Enrichment. |
| `parse_results.error` | Error produced while parsing a matched card. |

## Collections

| Collection | Used by | Purpose |
|---|---|---|
| `events` | Enrichment | Stores the original ingested event. |
| `event_state` | Enrichment | Tracks parser completion, claims, leases, and processing metadata. |
| `parse_cards` | Enrichment | Cards loaded by the Enrichment worker. |
| `parse_results` | Enrichment | Parser output documents written after cards run. |
| `cards` / configurable | CardSet | CardSet writes to `COLLECTION_NAME`, which defaults to `cards`. |

> Operational note: Enrichment currently loads cards from `parse_cards`. CardSet writes to the collection named by `COLLECTION_NAME`, defaulting to `cards`. For the normal Parser pipeline, configure CardSet with `COLLECTION_NAME=parse_cards` so the cards created through the API are visible to Enrichment.

# Parse Cards

A Parse Card tells the Parser when a card should run and what fields should be extracted.

A card has three main parts:

| Part | Purpose |
|---|---|
| `name` | Human-readable card name. Required by the CardSet API model. |
| `selector` | Gate that decides whether the card applies to an event. |
| `regex` and/or `jsonp` | Extraction rules. The schema allows either regex rules, JSONPath rules, or both. |

## Example Card

```json
{
  "name": "Linux SSH authentication",
  "selector": {
    "type": "raw",
    "value": "sshd[",
    "not": {
      "type": "raw",
      "value": "debug"
    }
  },
  "regex": [
    {
      "auth_result": "(Failed|Accepted)"
    },
    {
      "auth_user": "for\\s+(?:invalid\\s+user\\s+)?(\\S+)"
    },
    {
      "source_ip": "from\\s+(\\S+)"
    }
  ]
}
```

## Selector Matching

Selectors are evaluated by Enrichment before a card runs. The schema accepts string `type` and `value`; the worker currently supports these selector types and aliases.

| Selector type | Match behavior |
|---|---|
| `source_address`, `source.address`, `source_ip`, `ip` | Exact match against `event.source.address`. |
| `raw`, `contains`, `raw_contains`, `substring` | `selector.value` must appear in `event.raw`. |
| `not_contains`, `raw_not_contains` | `selector.value` must not appear in `event.raw`. |
| `equals`, `raw_equals` | `event.raw` must equal `selector.value`. |
| `startswith`, `starts_with`, `raw_startswith`, `raw_starts_with` | `event.raw` must start with `selector.value`. |
| `endswith`, `ends_with`, `raw_endswith`, `raw_ends_with` | `event.raw` must end with `selector.value`. |
| `raw_regex`, `regex`, `matches` | Regex match against `event.raw`. |
| `field`, `path`, `json`, `jsonpath` | Dot-path lookup against the event document; `selector.value` must appear in that field value. |

## Negative Selectors

Cards can exclude events by placing negative selectors inside the main selector.

Supported negative selector keys:

- `not`
- `and_not`
- `excludes`
- `exclude`

Each key may be either a single selector object or a list of selector objects.

Example:

```json
{
  "selector": {
    "type": "raw",
    "value": "sshd[",
    "not": [
      {
        "type": "raw",
        "value": "debug"
      },
      {
        "type": "source_address",
        "value": "127.0.0.1"
      }
    ]
  }
}
```

A card only runs when the positive selector matches and none of the negative selectors match.

# Regex Extraction

The Parser currently has two regex paths.

| Regex shape | Example | Used by |
|---|---|---|
| Field-to-pattern rules | `{ "source_ip": "from\\s+(\\S+)" }` | Extractor `/parse` and `/parse/batch`. Enrichment uses this through Extractor fallback. |
| Fast-path rules | `{ "name": "source_ip", "pattern": "from\\s+\\S+" }` | Enrichment in-process fast regex path. |

## Field-to-Pattern Regex Rules

This is the safest user-facing format and is the format used by the Extractor API.

```json
{
  "regex": [
    {
      "auth_result": "(Failed|Accepted)"
    },
    {
      "source_ip": "from\\s+(\\S+)"
    }
  ]
}
```

Extractor behavior:

- regex is compiled case-insensitively
- if the regex has a capture group, the first capture group is returned
- if the regex has no capture group, the full match is returned
- regex errors are returned as field-level error strings

Example Extractor result:

```json
{
  "auth_result": "Failed",
  "source_ip": "203.0.113.45"
}
```

When Enrichment writes the result to `parse_results`, scalar values are normalized to arrays:

```json
{
  "auth_result": ["Failed"],
  "source_ip": ["203.0.113.45"]
}
```

## Fast-Path Regex Rules

Enrichment also supports an in-process fast regex path for rules shaped like this:

```json
{
  "regex": [
    {
      "name": "sudo_command",
      "pattern": "sudo:.*COMMAND=.*"
    }
  ]
}
```

This path runs inside Enrichment before calling Extractor. It is faster because it avoids an HTTP call.

Important behavior:

- only rules containing both `name` and `pattern` are used by the fast path
- the fast path stores the full regex match as the field value
- if the fast path produces results, Enrichment does not call Extractor for that card
- if the fast path produces no results and fallback is enabled, Enrichment calls Extractor

Do not disable `EXTRACTOR_FALLBACK_ENABLED` unless your cards are compatible with the Enrichment fast path or you intentionally want to skip Extractor fallback.

# JSONPath Extraction

Cards may also define `jsonp` rules.

```json
{
  "jsonp": [
    {
      "http_method": "$.request.method"
    },
    {
      "status": "$.response.status"
    }
  ]
}
```

JSONPath extraction is performed by the Extractor service. Enrichment sends JSONPath cards to Extractor when fallback is enabled.

Extractor behavior:

- if the input is already JSON, it is used directly
- if the input is a string, Extractor tries to parse it as JSON
- one JSONPath match returns a single value
- multiple matches return a list
- zero matches return an empty list
- JSONPath errors are returned as field-level error strings


## JSONPath-Only Card Example

Use this format when the raw event body is valid JSON text, such as Cloudflare, nginx JSON logs, or application JSON logs.

```json
{
  "name": "Cloudflare HTTP JSON event",
  "selector": {
    "type": "raw",
    "value": "\"ClientRequestHost\""
  },
  "jsonp": [
    {
      "http_host": "$.ClientRequestHost"
    },
    {
      "http_method": "$.ClientRequestMethod"
    },
    {
      "http_path": "$.ClientRequestPath"
    },
    {
      "http_status": "$.EdgeResponseStatus"
    },
    {
      "source_ip": "$.ClientIP"
    },
    {
      "user_agent": "$.ClientRequestUserAgent"
    }
  ]
}
```

Example raw event:

```json
{
  "ClientIP": "203.0.113.45",
  "ClientRequestHost": "example.com",
  "ClientRequestMethod": "GET",
  "ClientRequestPath": "/login",
  "ClientRequestUserAgent": "curl/8.4.0",
  "EdgeResponseStatus": 403
}
```

Example extracted fields:

```json
{
  "http_host": "example.com",
  "http_method": "GET",
  "http_path": "/login",
  "http_status": 403,
  "source_ip": "203.0.113.45",
  "user_agent": "curl/8.4.0"
}
```

## Mixed Regex and JSONPath Card Example

A card may include both `regex` and `jsonp`. Use this when most fields are available as JSON, but one or more useful values are embedded inside a text field.

For mixed cards, use the Extractor-compatible regex shape:

```json
{
  "field_name": "regex pattern"
}
```

Example mixed card:

```json
{
  "name": "Application JSON login event",
  "selector": {
    "type": "raw",
    "value": "\"event_type\":\"login\""
  },
  "jsonp": [
    {
      "event_type": "$.event_type"
    },
    {
      "source_ip": "$.source.ip"
    },
    {
      "username": "$.user.name"
    },
    {
      "status": "$.auth.status"
    },
    {
      "message": "$.message"
    }
  ],
  "regex": [
    {
      "auth_method": "method=([a-zA-Z0-9_-]+)"
    },
    {
      "target_user": "user=([a-zA-Z0-9_.-]+)"
    }
  ]
}
```

Example raw event:

```json
{
  "event_type": "login",
  "source": {
    "ip": "203.0.113.45"
  },
  "user": {
    "name": "andrew"
  },
  "auth": {
    "status": "failed"
  },
  "message": "login failed user=andrew method=password reason=bad_password"
}
```

Example extracted fields:

```json
{
  "event_type": "login",
  "source_ip": "203.0.113.45",
  "username": "andrew",
  "status": "failed",
  "message": "login failed user=andrew method=password reason=bad_password",
  "auth_method": "password",
  "target_user": "andrew"
}
```

> Mixed regex and JSONPath cards are handled by the Extractor path. Keep `EXTRACTOR_FALLBACK_ENABLED=true` when using JSONPath or mixed cards.

# CardSet Service

The CardSet service is a FastAPI API for managing cards. It validates card shape, applies context-aware MongoDB operations, and audits card actions.

CardSet routes are mounted under:

```text
/parser/cardset
```

CardSet requires user context and scopes:

| Action | Required scope |
|---|---|
| Read cards | `parser:cards:read` |
| Insert, update, or delete cards | `parser:cards:write` |

## CardSet Environment

| Setting | Default | Purpose |
|---|---|---|
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_USER` | empty | MongoDB username. |
| `MONGO_PASS` | empty | MongoDB password. |
| `DB_NAME` | `herringbone` | MongoDB database. |
| `COLLECTION_NAME` | `cards` | Card collection used by CardSet. Set to `parse_cards` for the normal Parser pipeline. |

## Insert Card

`POST /parser/cardset/insert_card`

Inserts a card into the current context. CardSet rejects duplicate cards with the same exact `selector` in the same context.

```json
{
  "name": "Linux SSH authentication",
  "selector": {
    "type": "raw",
    "value": "sshd["
  },
  "regex": [
    {
      "auth_result": "(Failed|Accepted)"
    },
    {
      "source_ip": "from\\s+(\\S+)"
    }
  ]
}
```

Response:

```json
{
  "ok": true,
  "message": "Valid card. Inserted into database."
}
```

## Pull Cards by Selector

`POST /parser/cardset/pull_cards`

```json
{
  "selector_type": "raw",
  "selector_value": "sshd[",
  "limit": 10
}
```

Returns non-deleted cards matching `selector.type` and `selector.value` in the current context.

## Pull All Cards

`GET /parser/cardset/pull_all_cards`

Returns all non-deleted cards in the current context.

## Update Card

`POST /parser/cardset/update_card`

Updates or upserts a card by `selector.type` and `selector.value`. The request must contain the full card.

```json
{
  "name": "Linux SSH authentication v2",
  "selector": {
    "type": "raw",
    "value": "sshd["
  },
  "regex": [
    {
      "auth_result": "(Failed|Accepted)"
    },
    {
      "source_ip": "from\\s+(\\S+)"
    },
    {
      "auth_method": "(password|publickey)"
    }
  ]
}
```

CardSet sets:

- `last_updated`
- `deleted=false`

It also clears `deleted_at` if the card had previously been soft-deleted.

## Delete Cards

`POST /parser/cardset/delete_cards`

```json
{
  "selector_type": "raw",
  "selector_value": "sshd["
}
```

Delete is a soft delete. CardSet sets:

- `deleted=true`
- `deleted_at=<current UTC time>`

## Health Routes

| Route | Behavior |
|---|---|
| `GET /parser/cardset/readyz` | Checks MongoDB access by querying the card collection. |
| `GET /parser/cardset/livez` | Returns `{"ok": true}`. |

# Extractor Service

The Extractor service is a stateless internal API that runs regex and/or JSONPath rules against one input or a batch of inputs.

Extractor routes are mounted under:

```text
/parser/extractor
```

The Extractor does not access MongoDB. It only receives cards and input data, runs extraction, and returns results.

## Extractor Authentication

Extractor calls require an internal service token with one of these scopes:

- `extractor:call`
- `*`

By default, Extractor validates the service JWT locally using the public key at:

```text
/run/secrets/service_jwt_public_key
```

This quiet-auth mode avoids logging a successful auth event for every hot-path extractor call. Set `EXTRACTOR_QUIET_AUTH=false` to use the shared internal auth dependency instead.

## Single Parse

`POST /parser/extractor/parse`

Request:

```json
{
  "card": {
    "selector": {
      "type": "raw",
      "value": "sshd["
    },
    "regex": [
      {
        "auth_result": "(Failed|Accepted)"
      },
      {
        "auth_user": "for\\s+(?:invalid\\s+user\\s+)?(\\S+)"
      },
      {
        "source_ip": "from\\s+(\\S+)"
      }
    ]
  },
  "input": "<34>Jan 7 sshd[1234]: Failed password for invalid user andrew from 203.0.113.45 port 22"
}
```

Response:

```json
{
  "selector": {
    "type": "raw",
    "value": "sshd["
  },
  "results": {
    "auth_result": "Failed",
    "auth_user": "andrew",
    "source_ip": "203.0.113.45"
  }
}
```

## Batch Parse

`POST /parser/extractor/parse/batch`

This is the high-throughput endpoint used by Enrichment when `EXTRACTOR_BATCH_SVC` is set.

Request:

```json
{
  "context_id": "default",
  "items": [
    {
      "event_id": "65f000000000000000000001",
      "card_name": "Linux SSH authentication",
      "card": {
        "selector": {
          "type": "raw",
          "value": "sshd["
        },
        "regex": [
          {
            "auth_result": "(Failed|Accepted)"
          },
          {
            "source_ip": "from\\s+(\\S+)"
          }
        ]
      },
      "input": "sshd[1234]: Failed password for root from 203.0.113.45 port 22"
    }
  ]
}
```

Response:

```json
{
  "results": [
    {
      "event_id": "65f000000000000000000001",
      "card": "Linux SSH authentication",
      "success": true,
      "results": {
        "auth_result": "Failed",
        "source_ip": "203.0.113.45"
      }
    }
  ]
}
```

Batch endpoint behavior:

- intentionally avoids Pydantic validation for every item
- caps the number of processed items at `EXTRACTOR_MAX_BATCH_ITEMS`
- optionally groups jobs by card to reduce repeated card work
- returns one result object per item
- returns HTTP 200 even when individual items fail
- includes per-item `success=false`, `error`, `error_type`, and `error_stage` for item failures

## Extractor Environment

| Setting | Default | Purpose |
|---|---|---|
| `EXTRACTOR_HOST` | `0.0.0.0` | Uvicorn bind host. |
| `EXTRACTOR_PORT` | `7006` | Uvicorn port. |
| `EXTRACTOR_UVICORN_WORKERS` | `1` | Uvicorn worker count. |
| `EXTRACTOR_ACCESS_LOG` | `false` | Enables Uvicorn access logs. |
| `EXTRACTOR_LOG_LEVEL` | `info` | Uvicorn log level. |
| `EXTRACTOR_QUIET_AUTH` | `true` | Uses local quiet service-token validation. |
| `SERVICE_JWT_PUBLIC_KEY_PATH` | `/run/secrets/service_jwt_public_key` | Public key used to validate service JWTs. |
| `SERVICE_JWT_AUDIENCE` | `herringbone-services` | Expected JWT audience. |
| `SERVICE_JWT_ALGORITHM` | `RS256` | JWT algorithm. |
| `AUDIT_EXTRACTOR_AUTH_FAILURES` | `true` | Audits extractor auth failures. |
| `AUDIT_EXTRACTOR_SUCCESS` | `false` | Audits successful parse calls. Usually off for performance. |
| `AUDIT_EXTRACTOR_ERRORS` | `true` | Audits extractor parse errors. |
| `EXTRACTOR_DEBUG_ERRORS` | `true` | Includes shortened traces in error payloads/audit metadata. |
| `EXTRACTOR_TIMING_HEADER` | `true` | Adds timing headers to responses. |
| `EXTRACTOR_USE_ORJSON` | `true` | Uses `orjson` response serialization when available. |
| `EXTRACTOR_GROUP_BATCH_BY_CARD` | `true` | Groups batch items by card. |
| `EXTRACTOR_MAX_BATCH_ITEMS` | `5000` | Maximum items accepted per batch request. |
| `EXTRACTOR_MAX_ERROR_LEN` | `500` | Max error string length. |
| `EXTRACTOR_MAX_TRACE_LEN` | `1500` | Max trace string length. |
| `EXTRACTOR_HEARTBEAT_ENABLED` | `true` | Enables extractor heartbeat audit logs. |
| `EXTRACTOR_HEARTBEAT_INTERVAL` | `5.0` | Extractor heartbeat interval in seconds. |

## Extractor Health Routes

| Route | Behavior |
|---|---|
| `GET /parser/extractor/readyz` | Returns `{"ok": true}`. |
| `GET /parser/extractor/livez` | Returns `{"ok": true}`. |

# Enrichment Service

The Enrichment service is the Parser worker. It runs continuously, claims unparsed events from `event_state`, loads the matching event documents from `events`, applies matching parse cards, writes `parse_results`, and marks the state rows parsed.

Enrichment is not a request/response API service. It is a worker process.

## Enrichment Processing Model

```text
1. Choose a context to process.
2. Claim a batch of event_state rows where parsed=false.
3. Set claim metadata:
      claimed=true
      claimed_by=<container hostname>
      claimed_at=<current UTC time>
      lease_expires_at=<current UTC time + CLAIM_LEASE_SECONDS>
4. Fetch matching events from events where events._id matches event_state.event_id.
5. Load parse cards for the context from parse_cards.
6. Match card selectors against each event.
7. For each matching card:
      run Enrichment fast regex path first
      if no fast-path result and fallback is enabled, call Extractor
8. Insert success/error documents into parse_results.
9. Mark claimed event_state rows parsed=true.
10. Clear claim metadata.
11. Immediately claim the next batch if work was found.
```

## Event Lookup Model

The live schema expects:

```text
event_state.event_id -> events._id
```

Enrichment supports ObjectId values and string ObjectId values when looking up events.

If an `event_state` row points to an event that cannot be found, Enrichment marks that state parsed and sets:

```json
{
  "parse_error": "event_not_found"
}
```

## Parse Result Documents

Successful parse result:

```json
{
  "event_id": "65f000000000000000000001",
  "event_object_id": "65f000000000000000000001",
  "context_id": "default",
  "card": "Linux SSH authentication",
  "results": {
    "auth_result": ["Failed"],
    "source_ip": ["203.0.113.45"]
  },
  "created_at": "2026-05-22T00:00:00Z"
}
```

Error parse result:

```json
{
  "event_id": "65f000000000000000000001",
  "event_object_id": "65f000000000000000000001",
  "context_id": "default",
  "card": "Linux SSH authentication",
  "error": "Extractor returned invalid result shape",
  "created_at": "2026-05-22T00:00:00Z"
}
```

## State Update After Parsing

After processing a claimed state row, Enrichment updates `event_state` with:

```json
{
  "parsed": true,
  "claimed": false,
  "claimed_by": "",
  "lease_expires_at": null,
  "parsed_by": "<container hostname>",
  "parsed_at": "<current UTC time>"
}
```

If the worker fails before completing the batch, it releases the claim and records:

```json
{
  "claimed": false,
  "claimed_by": "",
  "lease_expires_at": null,
  "last_error": "<error>",
  "last_error_at": "<current UTC time>"
}
```

## Multi-Tenancy Behavior

Enrichment is context-aware.

| Mode | Behavior |
|---|---|
| Core/default | Uses `CONTEXT_ID`, defaulting to `default`. |
| Enterprise with `AUTO_DISCOVER_CONTEXTS=false` | Uses `CONTEXT_ID`. |
| Enterprise with `AUTO_DISCOVER_CONTEXTS=true` | Finds the next context with pending `parsed=false` work. |
| Missing context in enterprise mode | Refuses to process the event unless running in test mode. |
| Missing context in core/default mode | Falls back to `CONTEXT_ID`. |

When Enrichment calls Extractor, it sends:

```text
Authorization: Bearer <service token>
X-Herringbone-Context: <context_id>
```

The service token is read from:

```text
/run/secrets/service_token
```

## Enrichment Environment

| Setting | Default | Purpose |
|---|---|---|
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_PORT` | `27017` | MongoDB port. |
| `MONGO_USER` | empty | MongoDB username. |
| `MONGO_PASS` | empty | MongoDB password. |
| `DB_NAME` | `herringbone` | MongoDB database. |
| `AUTH_DB` | `herringbone` | Mongo auth source. |
| `MONGO_BULK_MAX_POOL_SIZE` | `100` | Bulk MongoDB connection pool size. |
| `ENRICHMENT_POLL_INTERVAL` | `0.001` | Sleep interval when idle or after errors. |
| `CARD_CACHE_SECONDS` | `300.0` | How long cards remain cached per context. |
| `ENRICHMENT_BATCH_SIZE` | `500` | Number of `event_state` rows claimed per batch. |
| `EXTRACTOR_BATCH_SIZE` | `250` | Number of extractor jobs sent per batch request. |
| `CLAIM_LEASE_SECONDS` | `300` | Claim lease duration before work can be reclaimed. |
| `EXTRACTOR_SVC` | unset | Single Extractor endpoint, usually `/parser/extractor/parse`. |
| `EXTRACTOR_BATCH_SVC` | unset | Batch Extractor endpoint, usually `/parser/extractor/parse/batch`. |
| `EXTRACTOR_FALLBACK_ENABLED` | `true` | Calls Extractor when the Enrichment fast path does not produce results. |
| `CONTEXT_ID` | `default` | Default context id. |
| `HB_ENTERPRISE` | `false` | Enables enterprise context behavior. |
| `AUTO_DISCOVER_CONTEXTS` | `false` | Enterprise mode option to process the next context with pending work. |
| `INCLUDE_MISSING_DEFAULT_CONTEXT` | `false` | Allows claiming/updating missing-context rows in the default context. |
| `DEBUG_BATCH_CLAIMS` | `false` | Logs batch claim debug details. |
| `DEBUG_BATCH_COUNTS` | `false` | Logs batch processing counts. |

## Enrichment Probe Script

The Enrichment archive includes a `container_probes.py` script with manual `readyz` and `livez` commands.

```bash
python container_probes.py readyz
python container_probes.py livez
```

The readiness probe checks MongoDB connectivity. It expects these environment variables:

- `MONGO_HOST`
- `DB_NAME`
- `COLLECTION_NAME`

Optional probe-related Mongo settings:

- `MONGO_USER`
- `MONGO_PASS`
- `MONGO_PORT`
- `MONGO_AUTH_SOURCE`
- `MONGO_REPLICA_SET`

# Operational Notes

## `parsed=true` Does Not Mean a Card Matched

`event_state.parsed=true` means the Parser stage is done for that event. It can be true when:

- no cards matched
- cards matched and fields were extracted
- cards matched but produced parser errors
- the referenced event was missing

Use `parse_results` to see whether fields were actually extracted.

## Keep CardSet and Enrichment on the Same Card Collection

For normal operation, CardSet should write to the collection Enrichment reads:

```text
COLLECTION_NAME=parse_cards
```

If CardSet writes to `cards` while Enrichment reads `parse_cards`, newly created cards will not affect parsing.

## Do Not Disable Extractor Fallback Casually

Most user-facing card examples use field-to-pattern regex rules and JSONPath rules. Those are executed by the Extractor service.

If `EXTRACTOR_FALLBACK_ENABLED=false`, Enrichment will only use its in-process fast regex path and will skip Extractor calls when the fast path does not produce results.

## Use the Correct Lease Setting Name

The Enrichment worker reads this setting:

```text
CLAIM_LEASE_SECONDS
```

It does not currently read `ENRICHMENT_CLAIM_LEASE_SECONDS`.

## Extractor Success Auditing Is Off by Default

`AUDIT_EXTRACTOR_SUCCESS=false` is the default because Extractor is a hot internal path. Error auditing and heartbeat metrics remain enabled by default.