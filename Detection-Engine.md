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
- Single-event processing (one event at a time)
- Continuous polling worker
- Stateless between events
- Short sleep backoff when idle or on error

**Event Selection Criteria**

Events are selected from the `event_state` collection where:

```json
{
  "parsed": true,
  "detected": false
}
```

The corresponding event document is then loaded from the `events` collection.

All detection rules are loaded directly from MongoDB on each processing cycle from the configured rules collection.

The MongoDB `_id` field is removed before rules are evaluated.

**Detector Workflow**

```
1. Poll event_state where:
       parsed = true
       detected = false
2. Load corresponding event document
3. Load all detection rules from MongoDB
4. For each rule:
       call Matcher service
5. Build analysis result
6. Extract correlate_on fields from matched rules
7. Update event_state with detection outcome
8. If detection=true:
       notify orchestrator
9. Optionally write to detections collection
```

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

## Architecture overview

```mermaid
flowchart LR
  %% =========================
  %% Herringbone Detection Engine
  %% Matches current implementation:
  %% - Ruleset manages rules in MongoDB
  %% - Detector loads rules directly from MongoDB
  %% - Detector polls event_state (parsed=true, detected=false)
  %% - Detector calls Matcher API with {rule, log_data}
  %% - Detector writes back analysis + severity + correlate_on to event_state
  %% - Detector notifies Orchestrator when detection=true
  %% - Optionally writes to detections collection
  %% =========================

  subgraph DB[MongoDB]
    EV[(events)]
    ES[(event_state)]
    RL[(rules)]
    DT[(detections<br/>(optional))]
  end

  subgraph RS[Ruleset API]
    RSCRUD[CRUD detection rules]
  end

  subgraph DET[Detector Service]
    DLOOP[Worker loop<br/>process_one()]
    DFETCH[Fetch one event<br/>parsed=true AND detected=false]
    DRULES[Load all rules<br/>from MongoDB]
    DANALYZE[Analyze event<br/>rule-by-rule]
    DWRITE[Persist result to event_state<br/>detected=true, detection, analysis,<br/>severity(max), correlate_on]
    DNOTIFY[Notify orchestrator<br/>when detection=true]
    DSTORE[Write summary to detections<br/>(if configured)]
  end

  subgraph MT[Matcher API]
    MIN[Input<br/>{ rule, log_data }]
    MOUT[Output<br/>{ matched, details }]
  end

  ORCH[Orchestrator<br/>(Incidents pipeline)]

  %% Rules management path
  RSCRUD -->|write/update/delete| RL
  RL -->|read (direct DB load)| DRULES

  %% Event processing path
  ES -->|poll status| DFETCH
  EV -->|load event by event_id| DFETCH
  DFETCH --> DLOOP
  DLOOP --> DRULES
  DRULES --> DANALYZE

  %% Matcher calls
  DANALYZE -->|HTTP POST /detectionengine/matcher/find_match| MIN
  MIN --> MOUT
  MOUT --> DANALYZE

  %% Persist + notify
  DANALYZE --> DWRITE
  DWRITE -->|update status| ES
  DWRITE --> DNOTIFY
  DNOTIFY -->|HTTP POST ORCHESTRATOR_URL| ORCH

  %% Optional detections collection
  DWRITE --> DSTORE
  DSTORE --> DT

