# Detection Engine

Herringbone’s Detection Engine evaluates parsed events against declarative detection rules to identify security-relevant behavior in a deterministic and explainable way.

The Detection Engine is composed of three services:

- **Ruleset** – authenticated CRUD API for detection rules
- **Matcher** – stateless rule evaluation API
- **Detector** – background worker that claims parsed events, evaluates them, and writes detection results

The services are intentionally separated so rule storage, matching, and background processing can scale independently.

## High-Level Flow

```mermaid
flowchart LR

subgraph DB[MongoDB]
  EV[(events)]
  ES[(event_state)]
  PR[(parse_results)]
  RL[(rules)]
  DT[(detections optional)]
end

subgraph RS[Ruleset API]
  RSCRUD[create/read/update/delete rules]
end

subgraph DET[Detector Worker]
  CLAIM[claim parsed undetected event_state batch]
  LOAD[load events, parse_results, and rules]
  ANALYZE[analyze events]
  WRITE[update event_state]
  STORE[write detections optional]
  NOTIFY[notify orchestrator optional]
end

subgraph MT[Matcher API]
  SINGLE[find_match]
  BATCH[find_matches_batch]
end

ORCH[Incident Orchestrator]

RSCRUD --> RL
ES --> CLAIM
CLAIM --> LOAD
EV --> LOAD
PR --> LOAD
RL --> LOAD
LOAD --> ANALYZE
ANALYZE --> SINGLE
ANALYZE --> BATCH
SINGLE --> ANALYZE
BATCH --> ANALYZE
ANALYZE --> WRITE
WRITE --> ES
ANALYZE --> STORE
STORE --> DT
ANALYZE --> NOTIFY
NOTIFY --> ORCH
```

## Detection Rules

A Detection Rule defines what suspicious or security-relevant behavior looks like over structured event data.

Rules are stored in the `rules` collection and are scoped by `context_id` through the Ruleset API.

### Rule Schema

| Field | Type | Required | Purpose |
|---|---:|---:|---|
| `name` | string | Yes | Human-readable rule name. |
| `severity` | integer | Yes | Risk score from `0` to `100`. |
| `description` | string | Yes | Description of the behavior. |
| `rule` | object | Yes | Rule logic. |
| `rule.key` | string | Yes | Dotted field path to evaluate, such as `parsed.command`. |
| `rule.regex` | string | Either `regex` or `standard` | Regex pattern evaluated by the current Matcher. |
| `rule.standard` | any | Either `regex` or `standard` | Schema-accepted rule type. The current Matcher does not implement `standard` matching yet. |
| `correlate_on` | array of strings | No | Field names/paths passed forward for incident correlation. |

The schema does not allow additional top-level properties beyond the supported rule fields.

### Example Rule

```json
{
  "name": "Suspicious sudo command",
  "severity": 85,
  "description": "Sudo used with a suspicious command",
  "rule": {
    "key": "parsed.command",
    "regex": "(?i)\\b(curl|wget|nc)\\b"
  },
  "correlate_on": ["parsed.source_ip", "parsed.auth_user"]
}
```

## Ruleset Service

The Ruleset service is a FastAPI API responsible for managing detection rules. It validates rule shape, applies Herringbone context handling, and stores rules in MongoDB.

It does not perform detection and does not call the Matcher.

### Authentication and Context

Ruleset routes depend on Herringbone context resolution. The current request context is read from `request.state.context_id`.

| Action | Required scope |
|---|---|
| Create rule | `detections:rules:write` |
| Read rules | `detections:rules:read` |
| Update rule | `detections:rules:write` |
| Delete rule | `detections:rules:write` |

### Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/detectionengine/ruleset/insert_rule` | Create a new rule. |
| `GET` | `/detectionengine/ruleset/get_rules` | List rules for the current context. |
| `POST` | `/detectionengine/ruleset/update_rule` | Update an existing rule by `_id`. |
| `GET` | `/detectionengine/ruleset/delete_rule?id=<objectid>` | Delete a rule by ObjectId. |
| `GET` | `/detectionengine/ruleset/livez` | Liveness check. |
| `GET` | `/detectionengine/ruleset/readyz` | MongoDB readiness check. |

### Create Rule

`POST /detectionengine/ruleset/insert_rule`

```json
{
  "name": "Suspicious SSH brute force",
  "severity": 90,
  "description": "Failed SSH login activity",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "correlate_on": ["parsed.source_ip"]
}
```

### Update Rule

`POST /detectionengine/ruleset/update_rule`

```json
{
  "_id": "6962a8f504ab73974cafd79f",
  "name": "Suspicious SSH brute force",
  "severity": 92,
  "description": "Failed SSH login activity from the same source",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "correlate_on": ["parsed.source_ip"]
}
```

## Matcher Service

The Matcher service is a stateless FastAPI API that evaluates rule logic against a single structured log document.

It does not:

- access MongoDB
- manage detection state
- perform incident correlation
- write detections
- notify the orchestrator

The current Matcher implementation supports regex rules.

## Matcher Behavior

For regex rules, the Matcher:

1. Reads `rule.key` as a dotted path such as `parsed.auth_result`.
2. Resolves that path against the submitted `log_data` document.
3. If the key cannot be resolved, falls back to `log_data.raw`.
4. Accepts either a string value or a list of string values.
5. Compiles and evaluates the regex.
6. Returns whether any value matched.

If the resolved value is not a string or list of strings, the Matcher returns a non-match with a `400` status.

If the regex is invalid, the Matcher returns a non-match with a `500` status and the regex error in `details`.

Regex patterns are compiled through an LRU cache controlled by `MATCHER_REGEX_CACHE_SIZE`.

### Matcher Authentication

Matcher routes require the internal service scope:

```text
detectionengine:run
```

The Detector calls the Matcher with the service token from:

```text
/run/secrets/service_token
```

### Single Match Endpoint

`POST /detectionengine/matcher/find_match`

**Request**

```json
{
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "log_data": {
    "parsed": {
      "auth_result": ["Failed"],
      "source_ip": ["203.0.113.45"]
    },
    "raw": "sshd: Failed password for root from 203.0.113.45"
  }
}
```

**Response**

```json
{
  "matched": true,
  "details": "Regex evaluated successfully",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "log_data": {
    "parsed": {
      "auth_result": ["Failed"],
      "source_ip": ["203.0.113.45"]
    },
    "raw": "sshd: Failed password for root from 203.0.113.45"
  }
}
```

### Batch Match Endpoint

`POST /detectionengine/matcher/find_matches_batch`

The batch endpoint evaluates multiple rule/log pairs in one request. The Detector uses this path when `DETECTOR_USE_MATCHER_BATCH=true`.

**Request**

```json
{
  "items": [
    {
      "item_id": "0",
      "rule": {
        "key": "parsed.auth_result",
        "regex": "Failed"
      },
      "log_data": {
        "parsed": {
          "auth_result": ["Failed"]
        }
      }
    }
  ]
}
```

**Response**

```json
{
  "count": 1,
  "matched_count": 1,
  "results": [
    {
      "item_id": "0",
      "matched": true,
      "details": "Regex evaluated successfully",
      "status": 200,
      "rule": {
        "key": "parsed.auth_result",
        "regex": "Failed"
      },
      "log_data": {
        "parsed": {
          "auth_result": ["Failed"]
        }
      }
    }
  ]
}
```

## Detector Service

The Detector is a continuous background worker. It does not expose an HTTP API in this service package.

The Detector claims parsed, undetected work from `event_state`, loads the matching event documents and parser results, evaluates the events against detection rules, and writes results back to MongoDB.

## Detector Processing Model

The Detector uses batch-oriented processing:

1. Claim a batch of eligible `event_state` documents.
2. Load matching documents from `events`.
3. Load matching parser output from `parse_results`.
4. Load detection rules for the current context.
5. Analyze events concurrently with worker threads.
6. Prefer the Matcher batch endpoint for rule evaluation.
7. Fall back to single Matcher calls if batch matching fails and fallback is enabled.
8. Update `event_state` with detection results.
9. Optionally write summary documents to `detections`.
10. Optionally notify the incident orchestrator.

## Event Selection and Claiming

The Detector selects work from `event_state` where events have been parsed but not yet processed by detection:

```json
{
  "parsed": true,
  "detected": false
}
```

The Detector also applies a claim filter so multiple Detector replicas can safely run at the same time. A document is claimable when one of the following is true:

- `detection_claimed` is `false`
- `detection_claimed` does not exist
- `detection_lease_expires_at` is older than the current time

When claimed, the Detector writes fields similar to:

```json
{
  "detection_claimed": true,
  "detection_claimed_by": "<detector-instance>",
  "detection_claimed_at": "<timestamp>",
  "detection_lease_expires_at": "<timestamp>"
}
```

The lease duration is controlled by `DETECTOR_CLAIM_LEASE_SECONDS`.

## Context Handling

The Detector processes one context per batch.

By default, it uses:

```text
CONTEXT_ID=default
```

If `AUTO_DISCOVER_CONTEXTS=true`, the Detector can ask MongoDB for the next context that has eligible work.

If `INCLUDE_MISSING_DEFAULT_CONTEXT=true`, the Detector can include older default-context documents that are missing a `context_id`. This is mainly a compatibility option for older data.

## Event and Parser Data Loading

The Detector uses `event_state.event_id` to find the corresponding document in the `events` collection.

Because older records may store IDs in different forms, the Detector normalizes lookup IDs and tries ObjectId and string forms.

The Detector also loads parser output from the `parse_results` collection. It searches by both:

- `event_id`
- `event_object_id`

Parser output is merged into the event sent to the Matcher under the `parsed` namespace.

For example, a parse result like this:

```json
{
  "event_id": "<event-id>",
  "results": {
    "auth_result": ["Failed"],
    "source_ip": ["203.0.113.45"]
  }
}
```

is sent to the Matcher as:

```json
{
  "parsed": {
    "auth_result": ["Failed"],
    "source_ip": ["203.0.113.45"]
  }
}
```

That allows detection rules to target fields like:

```json
{
  "key": "parsed.auth_result",
  "regex": "Failed"
}
```

## Rule Loading

The Detector loads rules from the configured rules collection for the current context.

The MongoDB `_id` field is removed before rules are sent to the Matcher.

Rules are cached per context. The cache refresh interval is controlled by:

```text
RULE_RELOAD_INTERVAL=30
```

## Detection Analysis Output

The Detector produces an analysis object for each processed event.

Example:

```json
{
  "detection": true,
  "details": [
    {
      "rule_id": "Suspicious SSH brute force",
      "rule_name": "Suspicious SSH brute force",
      "severity": 90,
      "description": "Failed SSH login activity",
      "matched": true,
      "matcher_details": "Regex evaluated successfully",
      "matcher_rule": {
        "key": "parsed.auth_result",
        "regex": "Failed"
      },
      "correlate_on": ["parsed.source_ip"]
    }
  ]
}
```

`detection` is `true` when at least one rule matches.

The primary `rule_id` used for orchestrator notification is the first returned matched rule ID, rule name, or rule name fallback.

## Writing Results to `event_state`

After processing, the Detector updates the exact claimed `event_state` document by `_id`.

The Detector writes fields including:

| Field | Meaning |
|---|---|
| `detected` | Detection stage has processed this event. |
| `detection` | Whether a detection was found. |
| `analysis` | Full detection analysis document. |
| `last_stage` | Set to `detector`. |
| `correlate_on` | Correlation field names/paths from matched rules. |
| `severity` | Maximum severity from matched rules, when available. |
| `last_updated` | Detection update timestamp. |
| `detection_claimed` | Reset to `false` after processing. |
| `detection_claimed_by` | Cleared after processing. |
| `detection_lease_expires_at` | Cleared after processing. |

Important distinction:

- `detected=true` means the Detector has completed the detection stage for the event.
- `detection=true` means at least one rule matched.

## Optional `detections` Collection Writes

If detection is true and detection writes are enabled, the Detector can also write a summary document to the configured detections collection.

Example:

```json
{
  "event_id": "<event-id>",
  "event_object_id": "<event-object-id>",
  "rule_id": "Suspicious SSH brute force",
  "detection": true,
  "severity": 90,
  "analysis": {},
  "inserted_at": "<timestamp>",
  "context_id": "default"
}
```

This behavior depends on:

```text
DETECTOR_WRITE_DETECTIONS=true
DETECTIONS_COLLECTION_NAME=detections
```

If `DETECTIONS_COLLECTION_NAME` is unset, no detection summary documents are written.

## Orchestrator Notification

When `detection=true`, the Detector can notify the incident orchestrator.

Notification depends on:

```text
DETECTOR_NOTIFY_ORCHESTRATOR=true
ORCHESTRATOR_URL=<orchestrator endpoint>
```

The request includes the service token and the current context header:

```text
Authorization: Bearer <service_token>
X-Herringbone-Context: <context_id>
```

Example payload:

```json
{
  "detection_id": "<event-id>",
  "rule_id": "Suspicious SSH brute force",
  "event_ids": ["<event-id>"],
  "severity": 90,
  "correlate_on": ["parsed.source_ip"],
  "priority": "high",
  "timestamp": "<timestamp>",
  "context_id": "default"
}
```

Priority is calculated from severity:

| Severity | Priority |
|---:|---|
| `75` or higher | `high` |
| Below `75` | `medium` |

## Failure Handling

If an event cannot be found for a claimed `event_state` record, the Detector marks the item as failed with `event_not_found`.

If analysis fails for an event, the Detector records an analysis object with:

```json
{
  "detection": false,
  "details": [],
  "error": "<reason>"
}
```

If a full batch-level failure occurs, the Detector releases the claimed batch by clearing the claim fields and recording the last error.

## Runtime Settings

### Detector

| Setting | Default | Purpose |
|---|---:|---|
| `DETECTOR_BATCH_SIZE` | `100` | Number of `event_state` records claimed per batch. |
| `DETECTOR_EVENT_WORKERS` | `4` | Number of event analysis workers. |
| `DETECTOR_POLL_INTERVAL` | `0.05` | Sleep interval when no work is found. |
| `DETECTOR_ERROR_SLEEP` | `0.25` | Sleep interval after loop errors. |
| `DETECTOR_CLAIM_LEASE_SECONDS` | `300` | Claim lease duration. |
| `DETECTOR_MATCH_WORKERS` | `8` | Worker count for fallback single-rule Matcher calls. |
| `DETECTOR_USE_MATCHER_BATCH` | `true` | Enables Matcher batch endpoint usage. |
| `DETECTOR_MATCHER_BATCH_FALLBACK` | `true` | Falls back to single-rule Matcher calls if batch matching fails. |
| `MATCHER_API` | Required | Single-rule Matcher endpoint. |
| `MATCHER_BATCH_API` | Derived from `MATCHER_API` | Batch Matcher endpoint. |
| `MATCHER_TIMEOUT` | `10` | Timeout for single Matcher requests. |
| `MATCHER_BATCH_TIMEOUT` | Max of `MATCHER_TIMEOUT` or `30` | Timeout for batch Matcher requests. |
| `MATCHER_HTTP_POOL_SIZE` | Max of `32` or `DETECTOR_MATCH_WORKERS * 4` | HTTP connection pool size for Matcher calls. |
| `RULE_RELOAD_INTERVAL` | `30` | Rule cache refresh interval in seconds. |
| `CONTEXT_ID` | `default` | Default context processed by the Detector. |
| `AUTO_DISCOVER_CONTEXTS` | `false` | Allows Detector to find the next context with work. |
| `INCLUDE_MISSING_DEFAULT_CONTEXT` | `false` | Allows fallback for older default records missing `context_id`. |
| `EVENT_STATUS_COLLECTION_NAME` | `event_state` | Event state collection. |
| `EVENTS_COLLECTION_NAME` | `events` | Event collection. |
| `PARSE_RESULTS_COLLECTION` | `parse_results` | Parser output collection. |
| `RULES_COLLECTION_NAME` | `rules` | Rules collection. |
| `DETECTIONS_COLLECTION_NAME` | unset | Optional detection summary collection. |
| `DETECTOR_WRITE_DETECTIONS` | `true` | Enables optional detection summary writes. |
| `DETECTOR_NOTIFY_ORCHESTRATOR` | `true` | Enables orchestrator notification. |
| `ORCHESTRATOR_URL` | unset | Incident orchestrator endpoint. |

### Matcher

| Setting | Default | Purpose |
|---|---:|---|
| `MATCHER_DEBUG` | `false` | Prints incoming logs/rules for debugging. |
| `MATCHER_REGEX_CACHE_SIZE` | `4096` | Regex compile cache size. |

### MongoDB

The Detector and Ruleset services use these MongoDB settings:

```text
MONGO_HOST
MONGO_PORT
MONGO_USER
MONGO_PASS
DB_NAME
AUTH_DB
```

The current service code constructs the Mongo wrapper from `MONGO_USER`, `MONGO_PASS`, `DB_NAME`, and `MONGO_HOST`.

## Operational Notes

- The Matcher is stateless and horizontally scalable.
- The Ruleset API is context-aware and scope-protected.
- The Detector is a worker process, not an HTTP API.
- `detected` and `detection` are different fields.
- Parser output is read from `parse_results` and exposed to rules under `parsed`.
- `correlate_on` currently forwards configured field names/paths, not extracted field values.
- Regex rules are currently the implemented matching type.
- `standard` rules are accepted by the Ruleset schema but are not implemented in the current Matcher.