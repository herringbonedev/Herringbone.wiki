# Detection Engine

Herringbone’s Detection Engine evaluates parsed events against declarative detection rules to identify security-relevant behavior in a deterministic and explainable way.

It separates rule storage, rule evaluation, and matching logic into independent components so detection remains:

- deterministic
- stateless at evaluation time  
- horizontally scalable  
- explainable
- safe to operate continuously  

The unit is composed of three parts:

- **Ruleset** – CRUD API for detection rules  
- **Matcher** – stateless rule evaluator  
- **Detector** – worker that orchestrates detection at scale  

## Rules

A Detection Rule defines what constitutes suspicious or malicious behavior over structured event data.

Rules operate only on parsed fields (for example `parsed.auth_user`, `parsed.source_ip`) and never on raw logs directly. This ensures detection logic remains consistent regardless of log source format.

## Anatomy of a Rule

| Field | Type | Purpose | Example |
|-------|------|---------|---------|
| `_id` | string | Unique rule identifier (MongoDB) | `6962a8f504ab73974cafd79f` |
| `name` | string | Human-readable name | `Suspicious sudo command` |
| `severity` | number | Risk score (0–100) | `85` |
| `description` | string | Description of the behavior | `Sudo used for dangerous command` |
| `rule.key` | string | Parsed field to evaluate | `parsed.command` |
| `rule.regex` | string | Pattern to match | `(?i)\b(curl|wget|nc)\b` |
| `correlate_on` | array | Optional fields used for incident correlation | `["parsed.source_ip"]` |

## Ruleset Service

The Ruleset service is a lightweight API responsible only for creating, reading, updating, and deleting detection rules. It performs schema validation and stores rules in MongoDB but does not perform detection.

Rules are later loaded directly from the database by the Detector worker.

MongoDB Configuration
```
MONGO_HOST=
MONGO_PORT=
MONGO_USER=
MONGO_PASS=
DB_NAME=
AUTH_DB=
```

Create a new rule `/detectionengine/ruleset/insert_rule`

```json
{
  "name": "Suspicious SSH brute force",
  "severity": 90,
  "description": "Multiple failed SSH logins",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "correlate_on": ["parsed.source_ip"]
}
```

Update an existing rule `/detectionengine/ruleset/update_rule`

```json
{
  "_id": "6962a8f504ab73974cafd79f",
  "name": "Suspicious SSH brute force (v2)",
  "severity": 92,
  "description": "Multiple failed SSH logins from same IP",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "correlate_on": ["parsed.source_ip"]
}
```

Get all saved rules `/detectionengine/ruleset/get_rules`

Delete a rule by object ID `/detectionengine/ruleset/delete_rule?id=<objectid>`

# Matcher

The Matcher microservice evaluates one detection rule against one structured log document and returns a deterministic match decision.

It does not:

- access MongoDB
- manage state
- perform correlation
- emit incidents

It is a pure evaluation service.

## Matcher API

The Matcher service exposes both single-rule and batch matching endpoints.

### Single Match

`POST /detectionengine/matcher/find_match`

Evaluates one rule against one structured event document.

**Request**

```json
{
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "log_data": {
    "parsed": {
      "auth_result": "Failed",
      "source_ip": "203.0.113.45"
    }
  }
}
```

**Response**

```json
{
  "matched": true,
  "details": "regex matched parsed.auth_result",
  "rule": {
    "key": "parsed.auth_result",
    "regex": "Failed"
  },
  "log_data": {
    "parsed": {
      "auth_result": "Failed",
      "source_ip": "203.0.113.45"
    }
  }
}
```

### Batch Match

`POST /detectionengine/matcher/find_matches_batch`

Evaluates multiple rules against one event in a single request. This is the preferred path for the Detector because it reduces HTTP overhead between the Detector and Matcher services.

If batch matching fails and fallback is enabled, the Detector can fall back to the single-match endpoint.
# Detector

The Detector service orchestrates detection at scale. It runs as a continuous worker process and evaluates parsed events against all configured detection rules.

It is responsible for coordinating rule evaluation, persisting detection results, extracting correlation fields, and notifying the incident orchestration pipeline.

**Responsibilities**

The detector performs the following actions:

- polls MongoDB for unprocessed parsed events
- loads all detection rules from the rules collection
- evaluates each rule using the Matcher API
- aggregates results into a structured analysis document
- extracts correlation fields from matched rules
- persists detection results to `event_state`
- optionally writes to the `detections` collection
- notifies the orchestrator service when a detection occurs

**Processing Model**

- Batch-oriented event processing
- Continuous polling worker
- Event claim / lease model to avoid duplicate processing
- Multiple event workers
- Optional batch Matcher API usage
- Optional fallback to single Matcher calls
- Stateless between claimed batches
- Short sleep backoff when idle or on error

**Event Selection Criteria**

Events are selected from the `event_state` collection when they have been parsed but not yet detected.

Typical selection criteria:

```json
{
  "parsed": true,
  "detected": false
}
```

In multi-tenant deployments, the Detector also scopes work by `context_id`.

The Detector claims work using a lease so multiple Detector replicas can run at the same time without intentionally processing the same event. The corresponding event document is then loaded from the `events` collection.

In the current data model:

- `event_state.event_id` points to the matching event document
- the event document is loaded from the `events` collection
- detection output is written back to `event_state`
- optional detection summaries may also be written to the `detections` collection

Detection rules are loaded from the configured rules collection and evaluated against the structured event document.

**Detector Workflow**

```
1. Poll event_state for parsed, undetected events
2. Claim a batch of events using a processing lease
3. Load the corresponding event documents from events
4. Load detection rules from MongoDB
5. For each event:
       evaluate rules using the Matcher API
       prefer batch matching when enabled
       fall back to single matching if configured
6. Build the detection analysis result
7. Extract correlate_on values from matched rules
8. Update event_state with the detection outcome
9. If detection=true:
       optionally write to detections
       notify the incident orchestrator
10. Release/complete the claimed work
```

### Runtime Settings

The Detector can be tuned through environment variables.

| Setting | Purpose |
|---|---|
| `DETECTOR_BATCH_SIZE` | Number of events claimed and processed per batch. |
| `DETECTOR_EVENT_WORKERS` | Number of event-processing workers. |
| `DETECTOR_MATCH_WORKERS` | Number of matcher worker threads. |
| `DETECTOR_POLL_INTERVAL` | Sleep interval between polling loops. |
| `DETECTOR_CLAIM_LEASE_SECONDS` | How long a claimed event remains leased before it can be retried. |
| `DETECTOR_USE_MATCHER_BATCH` | Enables the Matcher batch endpoint. |
| `DETECTOR_MATCHER_BATCH_FALLBACK` | Falls back to single matcher calls if batch matching fails. |
| `MATCHER_HTTP_POOL_SIZE` | HTTP connection pool size used for Matcher calls. |
| `MATCHER_BATCH_TIMEOUT` | Timeout for batch Matcher requests. |
| `DETECTOR_NOTIFY_ORCHESTRATOR` | Enables notification to the incident orchestrator. |
| `DETECTOR_WRITE_DETECTIONS` | Enables writing summary documents to the `detections` collection. |
| `CONTEXT_ID` | Default context used by the Detector. |
| `INCLUDE_MISSING_DEFAULT_CONTEXT` | Allows fallback processing of older records that do not have a `context_id`. |

The detector produces an analysis document for each processed event:
```json
{
  "detection": true,
  "details": [
    {
      "rule_name": "Suspicious SSH brute force",
      "severity": 90,
      "description": "Multiple failed SSH logins",
      "matched": true,
      "matcher_details": "...",
      "matcher_rule": { },
      "correlate_on": ["parsed.source_ip"]
    }
  ]
}
```

Detection is set to `true` if any rule matches.

Only the first matched rule is used as the primary rule identifier for orchestration.

### Correlation Handling

Correlation values are extracted from the `correlate_on` field of matched rules and aggregated into a single list.

These values are stored in the `event_state` document and forwarded to the orchestrator service.

After evaluation, the detector updates the `event_state` collection with:

- detection outcome
- full analysis document
- extracted correlation values
- maximum severity of matched rules
- last processing stage
- last update timestamp

If configured, the detector also writes a summary document to the `detections` collection.

### Orchestrator Notification

When detection is true, the detector sends a payload to the orchestrator service:

```json
{
  "detection_id": "<event_id>",
  "rule_id": "<rule name or id>",
  "event_ids": ["<event_id>"],
  "severity": 92,
  "correlate_on": ["parsed.source_ip"],
  "priority": "high",
  "timestamp": "2026-01-11T21:14:00Z"
}
```

# Detection Engine Architecture

```mermaid
flowchart LR

subgraph DB[MongoDB]
  EV[(events)]
  ES[(event_state)]
  RL[(rules)]
  DT[(detections optional)]
end

subgraph RS[Ruleset API]
  RSCRUD[CRUD rules]
end

subgraph DET[Detector Service]
  DLOOP[worker loop]
  DFETCH[claim batch of parsed events]
  DRULES[load rules]
  DANALYZE[batch analyze events]
  DWRITE[persist result]
  DNOTIFY[notify orchestrator]
  DSTORE[store detection]
end

subgraph MT[Matcher API]
  MIN[input rule and log]
  MOUT[matched and details]
end

ORCH[Orchestrator]

RSCRUD --> RL
RL --> DRULES

ES --> DFETCH
EV --> DFETCH

DFETCH --> DLOOP
DLOOP --> DRULES
DRULES --> DANALYZE

DANALYZE --> MIN
MIN --> MOUT
MOUT --> DANALYZE

DANALYZE --> DWRITE
DWRITE --> ES
DWRITE --> DNOTIFY
DNOTIFY --> ORCH

DWRITE --> DSTORE
DSTORE --> DT