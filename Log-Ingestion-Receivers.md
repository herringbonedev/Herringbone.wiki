# Log Ingestion Receiver

Herringbone’s Log Ingestion Receiver is the entry point for raw events entering the platform.

It accepts logs over UDP, TCP, HTTP, or REMOTE mode, resolves the correct `context_id` from an ingestion key, and writes paired documents into MongoDB so downstream services can parse, enrich, detect, and correlate the event.

The receiver is designed to be fast and simple:

- receive raw logs
- resolve tenant context from ingestion keys
- queue events in memory
- batch writes to MongoDB
- create matching `event_state` records
- optionally forward logs to another receiver endpoint
- expose lightweight readiness and health endpoints for HTTP/REMOTE modes

## Components

The receiver code is split into a few small modules:

| Module | Purpose |
|---|---|
| `receiver.py` | Entrypoint. Selects UDP, TCP, HTTP, or REMOTE mode from `RECEIVER_TYPE`. |
| `inet.py` | UDP and TCP socket receivers. |
| `web.py` | HTTP receiver API. |
| `remote.py` | REMOTE receiver API used for forwarded ingestion. |
| `batcher.py` | In-memory queue and MongoDB batch writer. |
| `forwarder.py` | Optional batched forwarding to another receiver endpoint. |
| `keys.py` | Ingestion key lookup and `context_id` resolution. |

## Receiver Types

The receiver starts in one of four modes based on `RECEIVER_TYPE`.

| `RECEIVER_TYPE` | Behavior |
|---|---|
| `UDP` | Listens for UDP datagrams and queues each datagram as one event. |
| `TCP` | Listens for TCP connections and treats newline-delimited messages as individual events. |
| `HTTP` | Exposes `/logingestion/receiver` for JSON ingestion. |
| `REMOTE` | Exposes `/logingestion/remote` for forwarded receiver traffic. |

If `RECEIVER_TYPE` is missing or unknown, the process exits.

## Context Resolution

The receiver uses ingestion keys to resolve the tenant/context that owns the event.

Ingestion keys are sent as:

```http
X-Herringbone-Key: <ingestion key>
```

The receiver hashes the raw key with SHA-256 and looks for an enabled record in MongoDB:

```json
{
  "key_hash": "<sha256 hash>",
  "enabled": true
}
```

If a matching record is found, the record’s `context_id` is used for the ingested event.

```json
{
  "key_hash": "...",
  "enabled": true,
  "context_id": "default"
}
```

### UDP/TCP context behavior

In UDP and TCP mode, the receiver resolves the ingestion key once at startup and caches the resulting `context_id` in memory.

That means all events received by that UDP/TCP process are written under the same resolved context.

Current behavior:

- `INGESTION_KEY` is read from the environment
- the key is resolved during startup
- if the key is invalid, the process exits
- the resolved `context_id` is reused for every UDP/TCP event

### HTTP/REMOTE context behavior

In HTTP and REMOTE mode, the receiver resolves `X-Herringbone-Key` per request.

If the key is missing or invalid, the request is rejected with `403`.

## MongoDB Write Model

The receiver writes to two collections:

| Collection | Purpose |
|---|---|
| `events` | Stores the raw event payload and source metadata. |
| `event_state` | Tracks processing state for parser, enrichment, detection, and later stages. |

By default, the receiver uses direct MongoDB batch inserts.

```bash
BATCH_DIRECT_MONGO=true
```

When direct batch mode is enabled, each accepted event creates:

1. one document in `events`
2. one matching document in `event_state`

The `event_state.event_id` value matches the generated event id for the event document.

## Event Document Shape

A direct MongoDB batch write creates an event document like this:

```json
{
  "_id": "ObjectId(...)" ,
  "event_id": "<string version of _id>",
  "context_id": "default",
  "raw": "<raw event data>",
  "source": {
    "address": "203.0.113.45",
    "kind": "udp"
  },
  "event_time": "2026-01-01T00:00:00Z",
  "ingested_at": "2026-01-01T00:00:00Z",
  "created_at": "2026-01-01T00:00:00Z",
  "receiver": {
    "hostname": "<container hostname>",
    "batch": true
  }
}
```

The `source.kind` value depends on the receiver path:

| Path | Source kind |
|---|---|
| UDP socket | `udp` |
| TCP socket | `tcp` |
| HTTP receiver | `http` unless provided in the request |
| REMOTE receiver | `remote` unless provided in the request |
| Forwarded events | forwarded event kind, or `forwarded` fallback |

## Event State Document Shape

A direct MongoDB batch write creates a matching `event_state` document like this:

```json
{
  "event_id": "<event_id>",
  "context_id": "default",
  "parsed": false,
  "enriched": false,
  "detected": false,
  "claimed": false,
  "claimed_by": "",
  "lease_expires_at": null,
  "severity": null,
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z",
  "last_stage": "receiver"
}
```

This is what allows downstream workers to find new events.

For example, Parser/Enrichment later looks for events where parsing has not completed yet.

## Batch Writer

The receiver does not write every event immediately from the socket/request thread.

Instead, it queues events into an in-memory queue and background workers flush batches to MongoDB.

A batch flush happens when either condition is met:

- the batch reaches `RECEIVER_BATCH_SIZE`
- the flush timer reaches `RECEIVER_BATCH_FLUSH_MS`

Important batch settings:

| Setting | Default | Purpose |
|---|---:|---|
| `RECEIVER_QUEUE` | `250000` | Max in-memory queue size. |
| `RECEIVER_WORKERS` | `8` | Number of Mongo batch writer workers. |
| `RECEIVER_BATCH_SIZE` | `1000` | Max events per Mongo insert batch. |
| `RECEIVER_BATCH_FLUSH_MS` | `100` | Max wait time before flushing a partial batch. |
| `BATCH_DIRECT_MONGO` | `true` | Uses direct `insert_many` into MongoDB. |
| `MONGO_MAX_POOL_SIZE` | `max(100, RECEIVER_WORKERS * 20)` | MongoDB connection pool size. |
| `MONGO_SERVER_SELECTION_TIMEOUT_MS` | `5000` | MongoDB server selection timeout. |
| `MONGO_RETRY_WRITES` | `true` | Enables MongoDB retry writes. |

If the queue is full, the receiver drops the event and increments drop counters.

## Receiver Heartbeat

The batch writer can emit periodic heartbeat logs.

```bash
RECEIVER_HEARTBEAT_ENABLED=true
RECEIVER_HEARTBEAT_INTERVAL=5.0
```

Heartbeat output includes:

- received per second
- queued per second
- inserted per second
- dropped per second
- failed per second
- queue depth
- flush count
- average batch size
- total received/queued/inserted/dropped/failed

This is useful for measuring ingestion pressure and identifying whether MongoDB writes are keeping up.

## UDP Receiver

UDP mode listens on `0.0.0.0:<PORT>`.

```bash
RECEIVER_TYPE=UDP
PORT=7004
INGESTION_KEY=<key>
```

Each UDP datagram becomes one event.

UDP settings:

| Setting | Default | Purpose |
|---|---:|---|
| `PORT` | `CONTAINER_PORT` or `7004` | UDP listen port. |
| `UDP_BUFFER` | `65535` | Max datagram read size. |
| `UDP_SOCKET_RCVBUF` | `33554432` | Requested OS socket receive buffer. |
| `RECEIVER_DROP_LOG_INTERVAL` | `5.0` | Drop log throttling interval. |

UDP local workflow:

```text
UDP datagram
  -> decode as UTF-8 with errors ignored
  -> enqueue event with source.kind = udp
  -> batch writer inserts into events and event_state
```

## TCP Receiver

TCP mode listens on `0.0.0.0:<PORT>`.

```bash
RECEIVER_TYPE=TCP
PORT=7004
INGESTION_KEY=<key>
```

TCP treats newline-delimited messages as individual events.

This prevents long-lived TCP clients from holding data until the connection closes.

TCP settings:

| Setting | Default | Purpose |
|---|---:|---|
| `PORT` | `CONTAINER_PORT` or `7004` | TCP listen port. |
| `TCP_BACKLOG` | `1024` | TCP listen backlog. |
| `TCP_RECV_BUFFER` | `UDP_BUFFER` or `65535` | TCP receive buffer size. |

TCP workflow:

```text
TCP connection
  -> read bytes
  -> split on newline
  -> each non-empty line becomes one event
  -> leftover bytes at connection close become one final event
  -> enqueue event with source.kind = tcp
```

## HTTP Receiver

HTTP mode exposes a Flask API on port `7004`.

```bash
RECEIVER_TYPE=HTTP
PORT=7004
```

Routes:

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | Basic health check. |
| `GET` | `/ready` | Checks Mongo or forwarder readiness and returns stats. |
| `POST` | `/logingestion/receiver` | Ingest one or more HTTP events. |
| `POST` | `/logingestion/receiver/bulk` | Alias for bulk ingestion. |
| `POST` | `/logingestion/receiver/batch` | Alias for bulk ingestion. |

HTTP requests require:

```http
X-Herringbone-Key: <ingestion key>
Content-Type: application/json
```

### HTTP single event

If the request body is a normal JSON object without an `events` array, the whole object is stored as the event data.

```http
POST /logingestion/receiver
X-Herringbone-Key: <ingestion key>
Content-Type: application/json
```

```json
{
  "message": "user login failed",
  "user": "andrew",
  "source_ip": "203.0.113.45"
}
```

The event is queued with:

```json
{
  "data": {
    "message": "user login failed",
    "user": "andrew",
    "source_ip": "203.0.113.45"
  },
  "source_addr": "<client ip>",
  "kind": "http"
}
```

### HTTP bulk events

The preferred bulk format is:

```json
{
  "events": [
    {
      "data": "first raw log",
      "source_addr": "203.0.113.10",
      "kind": "syslog"
    },
    {
      "raw": "second raw log",
      "source_addr": "203.0.113.11",
      "kind": "app"
    }
  ]
}
```

For each event inside `events`:

- `data` is preferred
- if `data` is missing, `raw` is used
- if both are missing, the event object itself is used as data
- `source_addr` defaults to the payload source address, client IP, or `http`
- `kind` defaults to `http`

HTTP bulk limits are controlled by:

```bash
HTTP_MAX_BATCH_SIZE=5000
```

### HTTP responses

| Result | Response |
|---|---|
| Missing/invalid ingestion key | `403 Invalid ingestion key` |
| No JSON payload | `400 No data received` |
| Empty/invalid events | `400 Missing data or non-empty "events" array` |
| One accepted event | `200 Data received` |
| Batch fully accepted | `200 {"accepted": n, "dropped": 0}` |
| Batch partially accepted | `207 {"accepted": n, "dropped": n}` |
| Forwarding enabled, accepted | `202 Forward accepted` or `202 {"accepted": n, "dropped": 0}` |

## REMOTE Receiver

REMOTE mode exposes a Flask API on port `7004` and is intended for receiver-to-receiver forwarding.

```bash
RECEIVER_TYPE=REMOTE
PORT=7004
```

Routes:

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | Basic health check. |
| `GET` | `/ready` | Checks Mongo readiness and returns batch writer stats. |
| `POST` | `/logingestion/remote` | Accepts forwarded events. |
| `POST` | `/logingestion/remote/bulk` | Alias for bulk forwarded events. |
| `POST` | `/logingestion/remote/batch` | Alias for bulk forwarded events. |

REMOTE requests require:

```http
X-Herringbone-Key: <ingestion key>
Content-Type: application/json
```

### REMOTE single event

```json
{
  "remote_from": {
    "source_addr": "203.0.113.45"
  },
  "data": "<raw forwarded log>"
}
```

If `remote_from.source_addr` is missing, the receiver falls back to:

1. payload `source_addr`
2. request remote address
3. `remote`

### REMOTE bulk events

```json
{
  "events": [
    {
      "data": "first forwarded log",
      "source_addr": "203.0.113.10",
      "kind": "udp"
    },
    {
      "data": "second forwarded log",
      "source_addr": "203.0.113.11",
      "kind": "tcp"
    }
  ]
}
```

REMOTE bulk limits are controlled by:

```bash
REMOTE_MAX_BATCH_SIZE=5000
```

REMOTE responses:

| Result | Response |
|---|---|
| Missing/invalid ingestion key | `403 Invalid ingestion key` |
| No JSON payload | `400 No data received` |
| Missing data/events | `400 Missing "data" or non-empty "events" array` |
| One accepted event | `200 Data received` |
| Batch fully accepted | `200 {"accepted": n, "dropped": 0}` |
| Batch partially accepted | `207 {"accepted": n, "dropped": n}` |

## Forwarding Mode

The receiver can forward incoming logs to another receiver instead of writing them locally.

Forwarding is enabled by setting:

```bash
FORWARD_ROUTE=http://remote-receiver:7004/logingestion/remote
```

When `FORWARD_ROUTE` is set:

- UDP/TCP events are queued into the forwarder instead of the Mongo batch writer
- HTTP events are queued into the forwarder instead of the Mongo batch writer
- the forwarder sends batches to the remote receiver
- forwarded requests include `X-Herringbone-Key` when `INGESTION_KEY` is configured

Forwarding is useful when edge receivers should collect logs locally but send them to a central Herringbone receiver for storage.

### Forward bulk route selection

The forwarder chooses the bulk endpoint automatically.

| `FORWARD_ROUTE` value | Bulk route used |
|---|---|
| ends with `/bulk` | same route |
| ends with `/batch` | same route |
| ends with `/logingestion/remote` | appends `/bulk` |
| ends with `/logingestion/receiver` | appends `/bulk` |
| anything else | appends `/bulk` |

You can override the derived bulk route with:

```bash
FORWARD_BULK_ROUTE=http://remote-receiver:7004/logingestion/remote/bulk
```

### Forwarded batch payload

The forwarder sends batches in this shape:

```json
{
  "events": [
    {
      "data": "<raw event>",
      "source_addr": "203.0.113.45",
      "kind": "udp"
    }
  ]
}
```

### Forward single fallback

If the bulk endpoint returns `404` or `405`, and fallback is enabled, the forwarder retries each event against the original route one at a time.

```bash
FORWARD_FALLBACK_SINGLE=true
```

Single fallback payload shape:

```json
{
  "remote_from": {
    "source_addr": "203.0.113.45"
  },
  "data": "<raw event>"
}
```

### Forwarder settings

| Setting | Default | Purpose |
|---|---:|---|
| `FORWARD_ROUTE` | unset | Enables forwarding when set. |
| `FORWARD_BULK_ROUTE` | derived | Optional explicit bulk forwarding route. |
| `INGESTION_KEY` | unset | Sent to the remote receiver as `X-Herringbone-Key`. |
| `FORWARD_TIMEOUT` | `5` | HTTP timeout for forwarding requests. |
| `FORWARD_QUEUE` | `RECEIVER_QUEUE` or `250000` | Forwarder queue size. |
| `FORWARD_WORKERS` | `RECEIVER_WORKERS` or `8` | Number of forwarder workers. |
| `FORWARD_BATCH_SIZE` | `RECEIVER_BATCH_SIZE` or `1000` | Max events per forwarded batch. |
| `FORWARD_BATCH_FLUSH_MS` | `RECEIVER_BATCH_FLUSH_MS` or `100` | Max wait time before flushing a forwarded batch. |
| `FORWARD_HEARTBEAT_ENABLED` | `true` | Enables forwarder heartbeat logs. |
| `FORWARD_HEARTBEAT_INTERVAL` | `5.0` | Forwarder heartbeat interval. |
| `FORWARD_DROP_LOG_INTERVAL` | `5.0` | Forward drop log throttling interval. |
| `FORWARD_FALLBACK_SINGLE` | `true` | Enables single-event fallback if bulk route is missing. |

## Environment Settings

Core receiver settings:

| Setting | Default | Purpose |
|---|---:|---|
| `RECEIVER_TYPE` | required | Selects `UDP`, `TCP`, `HTTP`, or `REMOTE`. |
| `PORT` | `CONTAINER_PORT` or `7004` | Listener port. |
| `INGESTION_KEY` | unset | Ingestion key used by UDP/TCP startup context resolution and forwarding headers. |
| `FORWARD_ROUTE` | unset | Enables forwarding mode. |
| `MONGO_HOST` | `localhost` or `mongodb` depending path | MongoDB host. |
| `MONGO_PORT` | `27017` | MongoDB port. |
| `MONGO_USER` | `admin` | MongoDB username. |
| `MONGO_PASS` | `secret` | MongoDB password fallback. |
| `DB_NAME` | `herringbone` | MongoDB database. |
| `AUTH_DB` | `admin` | MongoDB auth database. |
| `MONGO_REPLICA_SET` | unset | Optional Mongo replica set. |
| `EVENTS_COLLECTION` | `events` | Events collection name. |
| `EVENT_STATE_COLLECTION` | `event_state` | Event state collection name. |

UDP/TCP settings:

| Setting | Default | Purpose |
|---|---:|---|
| `UDP_BUFFER` | `65535` | UDP datagram read size. |
| `UDP_SOCKET_RCVBUF` | `33554432` | Requested UDP socket receive buffer. |
| `TCP_BACKLOG` | `1024` | TCP listen backlog. |
| `TCP_RECV_BUFFER` | `UDP_BUFFER` or `65535` | TCP receive buffer size. |
| `RECEIVER_DROP_LOG_INTERVAL` | `5.0` | Local drop log throttle interval. |

HTTP/REMOTE settings:

| Setting | Default | Purpose |
|---|---:|---|
| `HTTP_MAX_BATCH_SIZE` | `5000` | Max events accepted per HTTP request. |
| `REMOTE_MAX_BATCH_SIZE` | `5000` | Max events accepted per REMOTE request. |

Batch writer settings:

| Setting | Default | Purpose |
|---|---:|---|
| `RECEIVER_QUEUE` | `250000` | Local Mongo writer queue size. |
| `RECEIVER_WORKERS` | `8` | Mongo writer worker count. |
| `RECEIVER_BATCH_SIZE` | `1000` | Mongo insert batch size. |
| `RECEIVER_BATCH_FLUSH_MS` | `100` | Mongo batch flush interval. |
| `BATCH_DIRECT_MONGO` | `true` | Uses direct MongoDB `insert_many`. |
| `RECEIVER_HEARTBEAT_ENABLED` | `true` | Emits receiver heartbeat logs. |
| `RECEIVER_HEARTBEAT_INTERVAL` | `5.0` | Receiver heartbeat interval. |
| `MONGO_MAX_POOL_SIZE` | `max(100, RECEIVER_WORKERS * 20)` | Mongo connection pool size. |
| `MONGO_SERVER_SELECTION_TIMEOUT_MS` | `5000` | Mongo server selection timeout. |
| `MONGO_RETRY_WRITES` | `true` | Enables Mongo retry writes. |

## Operational Notes

### `parsed`, `enriched`, and `detected` start as false

The receiver does not parse, enrich, or detect events.

It only creates the event and initializes state flags:

```json
{
  "parsed": false,
  "enriched": false,
  "detected": false
}
```

Downstream services update those flags later.

### UDP/TCP receivers use one context per process

UDP and TCP do not carry per-message headers.

Because of that, the current implementation resolves `INGESTION_KEY` once at startup and applies the resulting `context_id` to every message handled by that receiver process.

For multiple organizations or contexts, run separate UDP/TCP receiver processes with different ingestion keys and ports.

### HTTP and REMOTE support per-request context

HTTP and REMOTE requests include `X-Herringbone-Key`, so each request can resolve its own context.

This makes HTTP/REMOTE better suited for multi-tenant shared receiver endpoints.

### Forwarded receivers should target REMOTE

The clean forwarding target is:

```text
/logingestion/remote
```

or:

```text
/logingestion/remote/bulk
```

The REMOTE receiver is designed to preserve upstream source information through `remote_from` or event-level `source_addr` fields.

### Direct Mongo batch mode is the fast path

`BATCH_DIRECT_MONGO=true` is the high-throughput path.

It writes directly with `insert_many` into `events` and `event_state`.

`BATCH_DIRECT_MONGO=false` uses the shared Mongo wrapper path instead.

## Architecture Diagram

```mermaid
flowchart LR

subgraph Inputs[Inputs]
  UDP[UDP datagrams]
  TCP[TCP newline messages]
  HTTP[HTTP /logingestion/receiver]
  REMOTE[REMOTE /logingestion/remote]
end

subgraph Receiver[Log Ingestion Receiver]
  ENTRY[receiver.py selects mode]
  INET[inet.py UDP/TCP]
  WEB[web.py HTTP]
  REM[remote.py REMOTE]
  KEY[keys.py resolve ingestion key]
  QUEUE[in-memory queue]
  BATCH[batcher.py batch writer]
  FWD[forwarder.py optional forwarding]
end

subgraph DB[MongoDB]
  EV[(events)]
  ES[(event_state)]
  IK[(ingestion_keys)]
end

UDP --> ENTRY
TCP --> ENTRY
HTTP --> ENTRY
REMOTE --> ENTRY

ENTRY --> INET
ENTRY --> WEB
ENTRY --> REM

INET --> KEY
WEB --> KEY
REM --> KEY
KEY --> IK

INET --> QUEUE
WEB --> QUEUE
REM --> QUEUE
QUEUE --> BATCH
BATCH --> EV
BATCH --> ES

INET --> FWD
WEB --> FWD
FWD --> REMOTE
```