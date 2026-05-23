# Herringbone Logs (Events)

The Herringbone Logs service is the read-side API for viewing ingested events and dashboard data.

It does not ingest logs, parse events, run detection rules, or create incidents. Instead, it reads from the collections produced by the other Herringbone units and returns an enriched event view for the UI and API consumers.

The service joins data from:

- `events`
- `event_state`
- `parse_results`
- `detections`
- `incidents`

All normal reads are scoped to the active `context_id` from the authenticated request context.

## Service Role

The Logs service provides:

- recent event listing
- single event lookup
- parser result merging
- event state merging
- detection result merging
- dashboard summary metrics
- recent event, detection, and incident widgets
- incident throughput data

The main API prefix is:

```text
/herringbone/logs
```

## Authentication and Scopes

The router requires an authenticated request context.

Event endpoints require:

```text
logs:read
```

Dashboard endpoints require:

```text
dashboard:read
```

The service uses `get_context` to determine the active identity and `context_id`, then uses context-aware MongoDB helper methods such as `find_with_context`, `find_one_with_context`, and `find_sorted_with_context`.

## MongoDB Configuration

The service reads MongoDB connection settings from environment variables.

| Setting | Default | Purpose |
|---|---:|---|
| `MONGO_USER` | `admin` | MongoDB username. |
| `MONGO_PASS` | `secret` | MongoDB password. |
| `DB_NAME` | `herringbone` | Herringbone database name. |
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_PORT` | `27017` | MongoDB port. |
| `AUTH_DB` | `herringbone` | MongoDB authentication source. |

## Collections Used

| Collection | Purpose |
|---|---|
| `events` | Raw ingested event documents. |
| `event_state` | Processing state for each event. |
| `parse_results` | Parser output keyed by `event_id`. |
| `detections` | Detection summary documents keyed by `event_id`. |
| `incidents` | Incident records used by dashboard views. |

## Event Join Model

The Logs service builds an enriched event view by loading event documents from `events`, then joining related records by event id.

The event document uses:

```text
events._id
```

Related collections use:

```text
event_state.event_id
parse_results.event_id
detections.event_id
```

The service accepts several id forms when joining related data:

- raw value
- string value
- MongoDB `ObjectId` value, when valid

This makes the API more tolerant of older records where `event_id` may have been stored as either a string or an `ObjectId`.

## Enriched Event Response

When events are returned, the service adds convenience fields to each event response.

| Field | Source | Meaning |
|---|---|---|
| `state` | `event_state` | Processing state for the event. |
| `parsed` | `parse_results.results` | Parsed field map. |
| `detections` | `detections` | Detection summaries for the event. |
| `detected` | computed | `true` only when a rule actually matched. |
| `detection` | computed | Compatibility alias for `detected`. |
| `severity` | computed | Highest severity from event state or detection docs. |

## Important Detection Semantics

The Logs service intentionally distinguishes between detector completion and an actual detection.

In `event_state`:

```text
detected = detector processed this event
detection = a rule actually matched
```

For UI/dashboard purposes, this service treats an event as detected only when:

```text
event_state.detection == true
```

or when at least one matching document exists in the `detections` collection.

This prevents processed-but-clean events from being counted as detections.

## Parsed Field Merging

Parse results are loaded from `parse_results` and merged into the returned event under:

```json
{
  "parsed": {
    "field_name": ["value1", "value2"]
  }
}
```

If a parse result field is already a list, the values are extended into the response. If the value is a scalar, it is wrapped in a list.

## Severity Calculation

Severity is computed from both event state and detection documents.

The service starts with:

```text
event_state.severity
```

Then it checks every detection document for the same event and uses the highest numeric severity value.

Dashboard high-severity counts use:

```text
severity >= 75
```

## API Routes

### List Recent Events

```http
GET /herringbone/logs/events?n=25
```

Requires:

```text
logs:read
```

Returns recent events sorted by newest `_id` first.

Query parameters:

| Parameter | Default | Limits | Purpose |
|---|---:|---|---|
| `n` | `25` | `1` to `500` | Number of events to return. |

Each event is enriched with state, parsed fields, detection data, detection status, and severity.

### Get Event by ID

```http
GET /herringbone/logs/events/{event_id}
```

Requires:

```text
logs:read
```

Behavior:

- validates `event_id` as a MongoDB `ObjectId`
- searches `events` in the active context
- returns `400` for an invalid id
- returns `404` if the event is not found in the active context
- enriches the event with state, parsed fields, and detections

### Dashboard Summary

```http
GET /herringbone/logs/dashboard/summary
```

Requires:

```text
dashboard:read
```

Returns summary counters for the active context.

Response fields:

| Field | Meaning |
|---|---|
| `events_24h` | Count of events with `ingested_at` in the last 24 hours. |
| `detected` | Count of events where a rule actually matched. |
| `undetected` | Count of processed/non-error events without a detection. |
| `high_severity` | Count of detected events with severity `>= 75`. |
| `failed` | Count of event states with an error. |
| `detections` | Compatibility alias for `detected`. |
| `errors` | Compatibility alias for `failed`. |

Important: `detected` is not based on `event_state.detected` alone. It is based on `event_state.detection` or matching records in the `detections` collection.

### Recent Events Widget

```http
GET /herringbone/logs/dashboard/recent-events?n=10
```

Requires:

```text
dashboard:read
```

Query parameters:

| Parameter | Default | Limits | Purpose |
|---|---:|---|---|
| `n` | `10` | `1` to `50` | Number of recent events to return. |

Returns a dashboard-friendly event list.

Response fields include:

| Field | Meaning |
|---|---|
| `event_id` | Event `_id` as a string. |
| `ingested_at` | Best available event timestamp. |
| `source` | Event source value. |
| `detected` | Whether a rule actually matched. |
| `detection` | Compatibility alias for `detected`. |
| `severity` | Highest known severity. |
| `error` | Processing error from `event_state`, if any. |
| `raw` | Short raw-event preview. |
| `card` | Card value from the event document, if present. |
| `state` | Full event state object. |
| `detections` | Detection documents for the event. |

Timestamp selection order:

```text
ingested_at -> timestamp -> created_at -> @timestamp
```

Raw preview selection order:

```text
raw -> message -> event
```

Raw previews are truncated to 240 characters.

### Recent Detections Widget

```http
GET /herringbone/logs/dashboard/recent-detections?n=10
```

Requires:

```text
dashboard:read
```

Query parameters:

| Parameter | Default | Limits | Purpose |
|---|---:|---|---|
| `n` | `10` | `1` to `50` | Number of recent detections to return. |

The endpoint reads detection documents from `detections` where:

```json
{
  "detection": true
}
```

Results are sorted by:

```text
inserted_at descending
```

The service then makes a best-effort join back to `events` using `event_id` so the dashboard can show source and raw preview data.

Response fields include:

| Field | Meaning |
|---|---|
| `event_id` | Event id referenced by the detection. |
| `severity` | Detection severity. |
| `inserted_at` | Detection insert timestamp. |
| `rule_id` | Best available rule identifier. |
| `title` | Best available detection title. |
| `detected` | Detection status. |
| `detection` | Compatibility alias. |
| `timestamp` | Compatibility alias for `inserted_at`. |
| `source` | Source value from joined event, if found. |
| `raw` | Raw event preview from joined event, if found. |
| `analysis` | Detection analysis document, if present. |

Rule id selection order:

```text
rule_id -> rule -> rule_name -> name
```

Title selection order:

```text
title -> name -> rule_name -> rule_id -> Detection
```

### Recent Incidents Widget

```http
GET /herringbone/logs/dashboard/recent-incidents?n=10
```

Requires:

```text
dashboard:read
```

Query parameters:

| Parameter | Default | Limits | Purpose |
|---|---:|---|---|
| `n` | `10` | `1` to `50` | Number of recent incidents to return. |

Reads recent incidents sorted by:

```text
created_at descending
```

Response fields:

| Field | Meaning |
|---|---|
| `incident_id` | Incident `_id` as a string. |
| `title` | Incident title. |
| `status` | Incident status. |
| `priority` | Incident priority. |
| `owner` | Incident owner. |
| `created_at` | Incident creation timestamp. |

### Incidents Throughput

```http
GET /herringbone/logs/dashboard/incidents-throughput?days=7
```

Requires:

```text
dashboard:read
```

Query parameters:

| Parameter | Default | Limits | Purpose |
|---|---:|---|---|
| `days` | `7` | `1` to `30` | Number of days to include. |

The endpoint reads incidents with:

```json
{
  "created_at": {
    "$gte": "now minus selected days"
  }
}
```

It groups incidents by calendar day and returns counts in two buckets:

| Bucket | Rule |
|---|---|
| `resolved` | `status == "resolved"` |
| `open` | any status other than `resolved` |

Example response shape:

```json
[
  {
    "ts": "2026-05-23",
    "open": 4,
    "resolved": 2
  }
]
```

### Liveness

```http
GET /herringbone/logs/livez
```

Returns:

```json
{
  "status": "ok"
}
```

Note: this route is registered under the same router as the other Logs endpoints, so it still passes through the router-level context dependency.

### Readiness

```http
GET /herringbone/logs/readyz
```

The readiness check attempts a MongoDB read against the `events` collection.

Returns:

```json
{
  "ready": true
}
```

or:

```json
{
  "ready": false
}
```

Note: this route is also registered under the router-level context dependency.

## Audit Events

The service writes audit events when users access major read endpoints.

Examples include:

| Audit event | Trigger |
|---|---|
| `events_list_accessed` | Recent events list was accessed. |
| `event_lookup` | A specific event was found and returned. |
| `event_lookup_failed` | A specific event id was not found in the active context. |
| `dashboard_summary_accessed` | Dashboard summary was accessed. |
| `dashboard_recent_events` | Recent events widget was accessed. |
| `dashboard_recent_detections` | Recent detections widget was accessed. |
| `dashboard_recent_incidents` | Recent incidents widget was accessed. |
| `dashboard_incidents_throughput` | Incidents throughput data was accessed. |

## Architecture

```mermaid
flowchart LR

subgraph API[Herringbone Logs API]
  EVENTS[List events]
  EVENT[Get event by id]
  SUMMARY[Dashboard summary]
  RECENT[Recent widgets]
  THROUGHPUT[Incident throughput]
end

subgraph AUTH[Auth Context]
  CTX[get_context]
  LOGS[logs:read]
  DASH[dashboard:read]
end

subgraph DB[MongoDB]
  EV[(events)]
  ES[(event_state)]
  PR[(parse_results)]
  DT[(detections)]
  INC[(incidents)]
end

CTX --> EVENTS
CTX --> EVENT
CTX --> SUMMARY
CTX --> RECENT
CTX --> THROUGHPUT

LOGS --> EVENTS
LOGS --> EVENT
DASH --> SUMMARY
DASH --> RECENT
DASH --> THROUGHPUT

EVENTS --> EV
EVENTS --> ES
EVENTS --> PR
EVENTS --> DT

EVENT --> EV
EVENT --> ES
EVENT --> PR
EVENT --> DT

SUMMARY --> EV
SUMMARY --> ES
SUMMARY --> DT

RECENT --> EV
RECENT --> ES
RECENT --> DT
RECENT --> INC

THROUGHPUT --> INC
```

## Operational Notes

- This service is read-heavy and safe to scale horizontally.
- It relies on correct `context_id` scoping in MongoDB helper methods.
- Dashboard counts are computed at request time from MongoDB.
- `events_24h` depends specifically on the `ingested_at` field.
- Detection counts intentionally use `detection`, not just `detected`.
- Related documents are joined by `event_id`, with compatibility handling for string and `ObjectId` values.
- The API returns JSON-safe versions of MongoDB objects, including conversion of `ObjectId` values to strings.