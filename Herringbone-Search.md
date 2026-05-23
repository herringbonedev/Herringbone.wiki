# Herringbone Search

Herringbone Search is the general-purpose, context-scoped search API for querying Herringbone collections from the UI or other authenticated clients.

It provides a safe query layer over selected MongoDB collections while enforcing the active Herringbone `context_id` server-side. Users can search events, parser results, detection state, detections, and incidents without being allowed to override tenant/context isolation in the query itself.

Search is designed to be:

- context-aware
- read-only
- collection-limited
- query-validated
- cursor-pageable
- safe for UI-driven filtering
- usable across the main Herringbone event lifecycle collections

## Service Role

The Search service does not ingest logs, parse events, detect threats, or create incidents.

It is a read-side API for querying existing Herringbone data.

The service exposes endpoints under:

```text
/herringbone/search
```

All collection search and schema endpoints require the `search:query` scope.

## Allowed Collections

Search only allows a fixed set of collections.

| Collection | Purpose |
|---|---|
| `events` | Raw ingested event documents. |
| `event_state` | Processing state for events, including parser/detector status. |
| `parse_results` | Structured parser output. |
| `detections` | Optional detection summary documents. |
| `incidents` | Incident records created by the incident pipeline. |

Requests for any other collection return `404 Unknown collection`.

## Context Enforcement

Search is always scoped to the active request context.

The active context is read from:

```python
request.state.context_id
```

The service calls MongoDB using a context-aware database method:

```python
mongo.find_sorted_with_context(..., context_id=context_id, ...)
```

Users cannot directly query or filter `context_id`.

The following field is blocked in user-supplied queries and field filters:

```text
context_id
```

This prevents a user from bypassing tenant isolation by adding a different `context_id` to the query string.

## Health Endpoints

### Live Check

```http
GET /herringbone/search/livez
```

Returns:

```json
{
  "status": "ok"
}
```

### Readiness Check

```http
GET /herringbone/search/readyz
```

The readiness check attempts a simple MongoDB read from the `events` collection.

If MongoDB is reachable, it returns:

```json
{
  "ready": true
}
```

If MongoDB is unavailable, it returns HTTP `503`:

```json
{
  "ready": false
}
```

## Search Endpoint

```http
GET /herringbone/search/{collection}
```

Searches one allowed collection inside the active context.

Example:

```http
GET /herringbone/search/events?limit=100&order=desc
```

Response shape:

```json
{
  "collection": "events",
  "count": 100,
  "results": [],
  "next_after": "<last_object_id_or_null>"
}
```

`next_after` is returned when the result count equals the requested limit and can be used for cursor pagination.

## Query Parameters

| Parameter | Purpose |
|---|---|
| `q` | JSON object query string. Must be valid JSON. |
| `limit` | Number of results to return. Default `100`, maximum `500`. |
| `sort` | Field to sort by. Must be allowed for the selected collection. |
| `order` | Sort order. `asc` or `desc`. Default `desc`. |
| `after` | Cursor ObjectId for pagination. Only supported when sorting by `_id`. |
| `from_ts` | Lower timestamp bound. Applied across the collection's configured time fields. |
| `to_ts` | Upper timestamp bound. Applied across the collection's configured time fields. |
| `severity_min` | Minimum severity filter. |
| `severity_max` | Maximum severity filter. |
| `filter_field` | Field used by the simple filter helper. Cannot be `context_id`. |
| `filter_kind` | Simple filter type: `range`, `in`, `eq`, `contains`, or `prefix`. |
| `filter_min` | Minimum value for `filter_kind=range`. |
| `filter_max` | Maximum value for `filter_kind=range`. |
| `filter_in` | Comma-separated values for `filter_kind=in`. |
| `filter_value` | Value used by `eq`, `contains`, or `prefix`. |

## JSON Query Parameter

The `q` parameter must be a JSON object encoded into the query string.

Example unencoded query:

```json
{
  "source.kind": "udp"
}
```

Example URL form:

```http
GET /herringbone/search/events?q={"source.kind":"udp"}
```

For production clients, URL-encode the JSON object.

### Supported Query Operators

The query validator allows common Mongo-style operators:

| Operator | Purpose |
|---|---|
| `$eq` | Equals. |
| `$ne` | Not equals. |
| `$gt` | Greater than. |
| `$gte` | Greater than or equal. |
| `$lt` | Less than. |
| `$lte` | Less than or equal. |
| `$in` | Value is in a list. |
| `$nin` | Value is not in a list. |
| `$regex` | Regex match. |
| `$options` | Regex options. Allowed characters: `i`, `m`, `s`, `x`. |
| `$and` | All nested query objects must match. |
| `$or` | At least one nested query object must match. |
| `$nor` | Allowed by the operator allowlist. |

Example:

```json
{
  "$and": [
    { "source.kind": "udp" },
    { "raw": { "$regex": "sudo", "$options": "i" } }
  ]
}
```

## Query Safety Limits

Search applies several guardrails before sending a query to MongoDB.

| Limit | Value |
|---|---|
| Maximum `limit` | `500` |
| Maximum top-level query fields | `50` |
| Maximum query depth | `12` |
| Maximum `$and` / `$or` clauses | `50` |
| Maximum `$in` / `$nin` list length | `250` |
| Maximum regex length | `256` characters |
| Allowed regex options | `i`, `m`, `s`, `x` |
| Blocked user query field | `context_id` |

Search also blocks invalid query keys, keys containing `$`, keys containing null bytes, and operators outside the allowlist.

## Type Casting

Search performs limited field-aware casting before querying MongoDB.

| Field/value type | Behavior |
|---|---|
| `_id` | Valid ObjectId strings are converted to `ObjectId`. |
| Date-like fields | ISO timestamps are converted to datetimes. |
| Other fields in `q` | Preserved as provided unless inside date or `_id` logic. |
| Simple `filter_kind=eq` values | Can cast integers and booleans. |
| Simple `filter_kind=in` values | Can cast integers, booleans, dates, and `_id` values depending on field. |

Important: 24-character event identifiers are not blindly converted to ObjectId. Only the `_id` field is ObjectId-cast automatically.

## Time Filtering

`from_ts` and `to_ts` apply to configured time fields for each collection.

If a collection has multiple time fields, Search builds an `$or` across those fields.

| Collection | Time fields |
|---|---|
| `events` | `ingested_at`, `event_time`, `created_at`, `timestamp` |
| `event_state` | `last_updated`, `updated_at`, `created_at` |
| `detections` | `inserted_at`, `created_at` |
| `incidents` | `created_at`, `updated_at`, `last_updated` |
| `parse_results` | `created_at`, `parsed_at` |

Example:

```http
GET /herringbone/search/events?from_ts=2026-05-01T00:00:00Z&to_ts=2026-05-02T00:00:00Z
```

## Sorting

Sorting is restricted per collection.

| Collection | Sortable fields |
|---|---|
| `events` | `ingested_at`, `event_time`, `created_at`, `timestamp`, `_id` |
| `event_state` | `severity`, `last_updated`, `updated_at`, `_id` |
| `detections` | `severity`, `inserted_at`, `created_at`, `_id` |
| `incidents` | `created_at`, `updated_at`, `last_updated`, `priority`, `_id` |
| `parse_results` | `created_at`, `parsed_at`, `_id` |

If no sort field is provided, Search sorts by `_id`.

`order` may be:

```text
asc
```

or:

```text
desc
```

## Cursor Pagination

Search supports cursor pagination with the `after` parameter.

The cursor must be a valid ObjectId string.

Example first page:

```http
GET /herringbone/search/events?limit=100&sort=_id&order=desc
```

Example next page:

```http
GET /herringbone/search/events?limit=100&sort=_id&order=desc&after=<next_after>
```

Rules:

- `after` only works when sorting by `_id`.
- Do not include `_id` in `q` while also using `after`.
- For descending order, Search adds `_id < after`.
- For ascending order, Search adds `_id > after`.

## Simple Field Filters

In addition to the raw JSON `q` parameter, Search supports simple field filters using `filter_field` and `filter_kind`.

### Equals

```http
GET /herringbone/search/event_state?filter_field=parsed&filter_kind=eq&filter_value=true
```

### Contains

```http
GET /herringbone/search/events?filter_field=raw&filter_kind=contains&filter_value=sudo
```

This uses a case-insensitive escaped regex.

### Prefix

```http
GET /herringbone/search/events?filter_field=source.kind&filter_kind=prefix&filter_value=ud
```

This uses a case-insensitive escaped regex anchored at the start.

### In List

```http
GET /herringbone/search/event_state?filter_field=severity&filter_kind=in&filter_in=70,80,90
```

### Range

```http
GET /herringbone/search/event_state?filter_field=severity&filter_kind=range&filter_min=70&filter_max=100
```

## Severity Filters

Search has first-class severity range helpers:

```http
GET /herringbone/search/event_state?severity_min=70&severity_max=100
```

Internally this adds a range filter on:

```text
severity
```

## Schema Endpoint

```http
GET /herringbone/search/{collection}/schema
```

Returns a sampled schema for the selected collection in the active context.

Example:

```http
GET /herringbone/search/events/schema
```

Response shape:

```json
{
  "collection": "events",
  "fields": [
    {
      "path": "raw",
      "types": ["string"]
    },
    {
      "path": "source.kind",
      "types": ["string"],
      "enum": ["tcp", "udp"]
    }
  ]
}
```

The schema endpoint samples recent documents and infers field paths, basic types, and small enum lists.

Fields excluded from schema output:

```text
_id
context_id
```

## Schema Sampling Behavior

| Setting | Behavior |
|---|---|
| Sample size | `50` recent documents. |
| Enum max | Up to `25` unique scalar values. |
| Array sampling | Up to the first `10` items per array are inspected. |
| Context | Sampling is scoped to the active `context_id`. |

The code defines `MAX_SCHEMA_DEPTH`, but the current schema traversal does not enforce that setting.

## Example Searches

### Find recent UDP events

```http
GET /herringbone/search/events?q={"source.kind":"udp"}&limit=100
```

### Search raw logs for sudo

```http
GET /herringbone/search/events?filter_field=raw&filter_kind=contains&filter_value=sudo
```

### Find parsed but not detector-processed events

```http
GET /herringbone/search/event_state?q={"parsed":true,"detected":false}
```

### Find events with a matching detection outcome

```http
GET /herringbone/search/event_state?q={"detection":true}
```

### Find high-severity event states

```http
GET /herringbone/search/event_state?severity_min=80&sort=severity&order=desc
```

### Find open incidents

```http
GET /herringbone/search/incidents?q={"status":"open"}&sort=created_at&order=desc
```

### Find parsed results by card name

```http
GET /herringbone/search/parse_results?filter_field=card&filter_kind=contains&filter_value=SSH
```

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_PORT` | `27017` | MongoDB port. |
| `MONGO_USER` | `admin` | MongoDB username. |
| `MONGO_PASS` | `secret` | MongoDB password. |
| `DB_NAME` | `herringbone` | MongoDB database name. |
| `AUTH_DB` | `herringbone` | MongoDB authentication database. |

## Audit Events

Search writes audit events for successful and failed operations.

| Event | When it is emitted |
|---|---|
| `search_collection` | A collection search succeeds. |
| `search_collection_failed` | A collection search fails unexpectedly. |
| `search_schema` | A schema request succeeds. |
| `search_schema_failed` | A schema request fails unexpectedly. |

Audit metadata includes the collection, active `context_id`, result count where applicable, and the pagination cursor where applicable.

## Important Notes

- Search is read-only.
- Search does not join collections together.
- Search does not enrich or normalize results beyond serializing ObjectIds and datetimes.
- Search does not let callers choose a `context_id`; the active context is enforced server-side.
- Search is collection-limited and cannot be used to query arbitrary MongoDB collections.
- `event_state.detected` means detector processing completed.
- `event_state.detection` means a detection rule matched.
- Date filtering may match any configured time field for the selected collection.

# Search Architecture Diagram

```mermaid
flowchart LR

REQ[Authenticated request] --> AUTH[require search:query]
AUTH --> CTX[read request.state.context_id]
CTX --> ROUTE[collection route]

ROUTE --> ALLOW{allowed collection?}
ALLOW -- no --> ERR404[404 unknown collection]
ALLOW -- yes --> PARAMS[parse query parameters]

PARAMS --> QPARSE[parse q JSON]
QPARSE --> VALIDATE[validate operators and blocked fields]
VALIDATE --> FILTERS[apply time, severity, and simple filters]
FILTERS --> PAGE[apply cursor pagination]
PAGE --> SORT[validate sort field]
SORT --> MONGO[find_sorted_with_context]

MONGO --> DB[(MongoDB)]
DB --> SERIALIZE[serialize ObjectId and datetime]
SERIALIZE --> RESP[return results and next_after]

ROUTE --> SCHEMA[schema route]
SCHEMA --> SAMPLE[sample recent docs by context]
SAMPLE --> INFER[infer fields, types, enums]
INFER --> SCHEMARESP[return schema]
```