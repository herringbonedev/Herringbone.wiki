# Incidents

Herringbone’s Incidents unit turns detections into incident records and decides whether a new detection should create a new incident or attach to an existing one.

The unit is request-driven. It does not poll MongoDB. The Detection Engine calls the Orchestrator when a detection occurs, and the Incidents unit decides what to do from there.

The unit is composed of three parts:

- **Orchestrator** – receives detection notifications and coordinates incident creation or attachment
- **Correlator** – decides whether a detection belongs to an existing incident or should create a new one
- **IncidentSet** – API for creating, updating, and reading incident documents

## High-Level Flow

```text
Detection Engine
  -> Incidents Orchestrator
      -> Incidents Correlator
          -> returns create or attach
      -> IncidentSet creates or updates the incident
```

The Orchestrator is the main integration point for detections. It calls the Correlator first. The Correlator returns one of two decisions:

| Decision | Meaning |
|---|---|
| `create` | No matching open/investigating incident was found. Create a new incident. |
| `attach` | A matching open/investigating incident was found. Attach the detection/event to it. |

## Components

## Orchestrator

The Orchestrator receives detection notifications from internal services and coordinates the incident workflow.

It does not write directly to MongoDB. It calls:

- the Correlator to decide `create` or `attach`
- the IncidentSet internal API to create or update the incident

### Endpoint

```http
POST /incidents/orchestrator/process_detection
```

### Required Scope

```text
incidents:orchestrate
```

This is an internal service scope.

### Context Handling

The Orchestrator requires a context from either:

- `context_id` in the request body
- `X-Herringbone-Context` header
- `X-Herringbone-Org` header

If both a payload context and header context are provided, they must match.

| Case | Result |
|---|---|
| No context provided | `400 Missing context_id` |
| Payload/header context mismatch | `403 Context mismatch` |
| Valid context | Request continues |

### Example Request

```json
{
  "detection_id": "6a07f7d995ad2361077bd241",
  "rule_id": "6962a8f504ab73974cafd79f",
  "rule_name": "Suspicious SSH brute force",
  "event_ids": ["6a07f7d98cc11b693d0be579"],
  "correlate_on": ["parsed.source_ip"],
  "priority": "high",
  "context_id": "default"
}
```

### Orchestrator Behavior

1. Validate context.
2. Require `rule_id`.
3. Send the payload to the Correlator.
4. If the Correlator returns `attach`, call IncidentSet internal update.
5. If the Correlator returns `create`, call IncidentSet internal insert.
6. Return the final result.

### Attach Behavior

If the Correlator returns:

```json
{
  "action": "attach",
  "incident_id": "<incident_id>"
}
```

The Orchestrator calls:

```http
POST /incidents/incidentset/internal/update_incident
```

With a payload like:

```json
{
  "_id": "<incident_id>",
  "events": ["<event_id>"],
  "detections": ["<detection_id>"],
  "context_id": "default"
}
```

IncidentSet appends the event and detection IDs to the existing incident.

### Create Behavior

If the Correlator returns:

```json
{
  "action": "create",
  "correlation_identity": {
    "parsed": {
      "source_ip": "203.0.113.45"
    }
  }
}
```

The Orchestrator calls:

```http
POST /incidents/incidentset/internal/insert_incident
```

With a payload like:

```json
{
  "title": "Incident from Suspicious SSH brute force",
  "description": "Incident created automatically from detection Suspicious SSH brute force",
  "status": "open",
  "priority": "high",
  "owner": null,
  "events": ["<event_id>"],
  "detections": ["<detection_id>"],
  "rule_id": "6962a8f504ab73974cafd79f",
  "rule_name": "Suspicious SSH brute force",
  "correlation_identity": {
    "parsed": {
      "source_ip": "203.0.113.45"
    }
  },
  "context_id": "default"
}
```

If no title, description, or priority is provided by the detection payload, the Orchestrator generates defaults:

| Field | Default |
|---|---|
| `title` | `Incident from <rule_name>` |
| `description` | `Incident created automatically from detection <rule_name>` |
| `priority` | `medium` |
| `status` | `open` |
| `owner` | `null` |

## Correlator

The Correlator decides whether a detection should attach to an existing incident or create a new one.

It reads from:

- the `incidents` collection
- the `events` collection when correlation fields are provided

It does not create or update incidents directly. It only returns a decision to the Orchestrator.

### Endpoint

```http
POST /incidents/correlator/correlate
```

### Required Scope

```text
incidents:correlate
```

This is an internal service scope.

### Required Input

| Field | Required | Purpose |
|---|---:|---|
| `rule_id` | Yes | Primary rule identity used for correlation. |
| `context_id` | Yes, unless provided by header | Tenant/context scope. |
| `event_ids` | Required only for field correlation | The first event ID is used to load the event document. |
| `correlate_on` | No | List of event field paths used for correlation. |

### Correlation Window

The Correlator looks for matching incidents updated within the last **30 minutes**.

This value is currently hardcoded in the Correlator.

Only incidents with one of these statuses are considered:

```json
["open", "investigating"]
```

Resolved incidents are not candidates for attachment.

### Rule-Based Correlation

Every correlation query includes `rule_id`.

If the `rule_id` is a valid MongoDB ObjectId string, the Correlator checks both forms:

```json
{
  "$or": [
    { "rule_id": "6962a8f504ab73974cafd79f" },
    { "rule_id": ObjectId("6962a8f504ab73974cafd79f") }
  ]
}
```

This allows incidents to match whether the rule ID was stored as a string or an ObjectId.

### Field-Based Correlation

If `correlate_on` is provided, the Correlator loads the first event from `event_ids` using:

```json
{
  "_id": ObjectId("<event_id>")
}
```

The lookup is context-scoped.

Each `correlate_on` entry is treated as a dot-path into the event document.

Example:

```json
{
  "correlate_on": ["parsed.source_ip"]
}
```

Given an event like:

```json
{
  "parsed": {
    "source_ip": "203.0.113.45"
  }
}
```

The Correlator builds this `correlation_identity`:

```json
{
  "parsed": {
    "source_ip": "203.0.113.45"
  }
}
```

It then looks for an existing incident with:

```json
{
  "correlation_identity.parsed.source_ip": "203.0.113.45"
}
```

If the extracted value is a list, the Correlator uses `$all` with the unique sorted values.

### Field Correlation Failure Cases

If `correlate_on` is provided but correlation cannot be completed, the Correlator returns `create`.

This happens when:

- no event ID is provided
- the event ID is not a valid ObjectId
- the event cannot be found in the current context
- none of the requested `correlate_on` paths exist in the event

Example response:

```json
{
  "action": "create",
  "correlation_identity": {}
}
```

### Correlation Without `correlate_on`

If `correlate_on` is empty or missing, the Correlator only uses:

- `rule_id`
- incident status
- 30-minute update window
- context

This means detections for the same rule can attach to the same open/investigating incident within the 30-minute window even without field-based correlation.

## IncidentSet

IncidentSet is the incident document API. It handles user-facing incident CRUD operations and internal create/update calls from the Orchestrator.

It stores incident documents in the configured incidents collection.

By default, the collection is:

```text
incidents
```

This can be changed with:

```text
COLLECTION_NAME
```

## Incident Document Shape

IncidentSet validates incidents with a permissive schema. Additional fields are allowed, but the following fields are required when inserting an incident:

| Field | Required | Purpose |
|---|---:|---|
| `title` | Yes | Human-readable incident title. |
| `status` | Yes | Incident lifecycle status. |
| `priority` | Yes | Incident priority. |

### Valid Status Values

```json
["open", "investigating", "resolved"]
```

### Valid Priority Values

```json
["low", "medium", "high", "critical"]
```

### Common Fields

| Field | Purpose |
|---|---|
| `_id` | MongoDB incident object ID. |
| `context_id` | Tenant/context scope, injected by the database layer when writing with context. |
| `title` | Incident title. |
| `description` | Incident description. |
| `status` | `open`, `investigating`, or `resolved`. |
| `priority` | `low`, `medium`, `high`, or `critical`. |
| `rule_id` | Detection rule ID associated with the incident. |
| `rule_name` | Detection rule name associated with the incident. |
| `events` | Event IDs attached to the incident. |
| `detections` | Detection IDs attached to the incident. |
| `correlation_identity` | Field values used to correlate future detections. |
| `owner` | Assigned owner or `null`. |
| `notes` | Optional notes. |
| `created_at` | Set automatically on insert. |
| `last_updated` | Set automatically on insert and update. |
| `state.last_updated` | Set automatically on insert and update; used by Correlator. |

### Example Incident

```json
{
  "title": "Incident from Suspicious SSH brute force",
  "description": "Incident created automatically from detection Suspicious SSH brute force",
  "status": "open",
  "priority": "high",
  "owner": null,
  "events": ["6a07f7d98cc11b693d0be579"],
  "detections": ["6a07f7d995ad2361077bd241"],
  "rule_id": "6962a8f504ab73974cafd79f",
  "rule_name": "Suspicious SSH brute force",
  "correlation_identity": {
    "parsed": {
      "source_ip": "203.0.113.45"
    }
  },
  "created_at": "<datetime>",
  "last_updated": "<datetime>",
  "state": {
    "last_updated": "<datetime>"
  }
}
```

## IncidentSet API

### User Endpoints

These endpoints use the user context from auth middleware.

| Method | Route | Scope | Purpose |
|---|---|---|---|
| `POST` | `/incidents/incidentset/insert_incident` | `incidents:write` | Create an incident manually. |
| `POST` | `/incidents/incidentset/update_incident` | `incidents:write` | Update an incident manually. |
| `GET` | `/incidents/incidentset/get_incidents` | `incidents:read` | Return all incidents in the current context. |
| `GET` | `/incidents/incidentset/get_incident/{incident_id}` | `incidents:read` | Return one incident by ID in the current context. |

### Internal Endpoints

These endpoints are used by internal services such as the Orchestrator.

| Method | Route | Scope | Purpose |
|---|---|---|---|
| `POST` | `/incidents/incidentset/internal/insert_incident` | internal `incidents:write` | Create an incident from another service. |
| `POST` | `/incidents/incidentset/internal/update_incident` | internal `incidents:write` | Update an incident from another service. |

### Health Endpoints

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/incidents/incidentset/livez` | Basic liveness check. |
| `GET` | `/incidents/incidentset/readyz` | Checks MongoDB readiness by querying the incidents collection. |

## Creating an Incident Manually

```http
POST /incidents/incidentset/insert_incident
```

```json
{
  "title": "Manual investigation",
  "description": "Suspicious activity reported by analyst",
  "status": "open",
  "priority": "medium",
  "owner": null,
  "events": [],
  "detections": []
}
```

IncidentSet automatically adds:

- `created_at`
- `last_updated`
- `state.last_updated`
- default `status: open` if status is missing

However, `priority` is required by the schema. Manual inserts should include it.

## Updating an Incident

```http
POST /incidents/incidentset/update_incident
```

```json
{
  "_id": "<incident_id>",
  "status": "investigating",
  "owner": "andrew",
  "notes": [
    {
      "author": "andrew",
      "timestamp": "2026-05-22T18:00:00Z",
      "message": "Started triage."
    }
  ]
}
```

IncidentSet updates these timestamps automatically:

- `last_updated`
- `state.last_updated`

For these array fields, IncidentSet uses `$push` with `$each`:

- `events`
- `detections`
- `notes`

This appends values to the existing arrays. It does not currently de-duplicate them.

All other fields are set with `$set`.

## Context and Multi-Tenancy

The Incidents unit is context-scoped.

User-facing IncidentSet routes use auth context middleware. Internal service routes resolve context from either the payload or headers.

Internal routes accept context from:

- payload field `context_id`
- `X-Herringbone-Context`
- `X-Herringbone-Org`

If both payload and header contexts exist, they must match.

All MongoDB reads and writes that access tenant data use context-aware database methods.

## Environment Settings

### IncidentSet

| Setting | Default | Purpose |
|---|---|---|
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_USER` | empty | MongoDB username. |
| `MONGO_PASS` | empty | MongoDB password. |
| `DB_NAME` | `herringbone` | MongoDB database name. |
| `COLLECTION_NAME` | `incidents` | Collection used for incident documents. |

### Correlator

| Setting | Default | Purpose |
|---|---|---|
| `MONGO_HOST` | `localhost` | MongoDB host. |
| `MONGO_USER` | empty | MongoDB username. |
| `MONGO_PASS` | empty | MongoDB password. |
| `DB_NAME` | `herringbone` | MongoDB database name. |
| `COLLECTION_NAME` | `incidents` | Collection searched for correlation candidates. |

### Orchestrator

| Setting | Default | Purpose |
|---|---|---|
| `CORRELATOR_URL` | `http://127.0.0.1:7012/incidents/correlator/correlate` | Correlator endpoint. |
| `INCIDENTSET_API` | `http://127.0.0.1:7011/incidents/incidentset` | Base URL for IncidentSet API. |

## End-to-End Example

A detection is produced by the Detection Engine and sent to the Orchestrator:

```json
{
  "detection_id": "det-001",
  "rule_id": "rule-ssh-bruteforce",
  "rule_name": "SSH brute force",
  "event_ids": ["6a07f7d98cc11b693d0be579"],
  "correlate_on": ["parsed.source_ip"],
  "priority": "high",
  "context_id": "default"
}
```

The Orchestrator asks the Correlator what to do.

The Correlator loads the event and extracts:

```json
{
  "parsed": {
    "source_ip": "203.0.113.45"
  }
}
```

The Correlator searches for an open or investigating incident with:

- the same `rule_id`
- `state.last_updated` within the last 30 minutes
- matching `correlation_identity.parsed.source_ip`
- the same `context_id`

If a match exists, the detection is attached.

If no match exists, the Orchestrator creates a new incident with that `correlation_identity` so future detections can attach to it.

# Incidents Architecture Diagram

```mermaid
flowchart LR

subgraph DET[Detection Engine]
  D[Detection result]
end

subgraph ORCH[Orchestrator]
  OIN[process_detection]
  OCALL[call correlator]
  OWRITE[create or attach incident]
end

subgraph CORR[Correlator]
  CDECIDE[decide create or attach]
  CLOAD[load event for correlate_on]
  CQUERY[query candidate incidents]
end

subgraph SET[IncidentSet]
  IINSERT[internal insert_incident]
  IUPDATE[internal update_incident]
  IREAD[user read APIs]
end

subgraph DB[MongoDB]
  EV[(events)]
  IN[(incidents)]
end

D --> OIN
OIN --> OCALL
OCALL --> CDECIDE
CDECIDE --> CLOAD
CLOAD --> EV
CDECIDE --> CQUERY
CQUERY --> IN
CDECIDE --> OCALL
OCALL --> OWRITE
OWRITE --> IINSERT
OWRITE --> IUPDATE
IINSERT --> IN
IUPDATE --> IN
IREAD --> IN
```

## Important Current Behavior

- The Incidents unit is request-driven, not polling-based.
- Correlation only considers incidents with `status` of `open` or `investigating`.
- The correlation window is currently fixed at 30 minutes.
- If `correlate_on` is empty, correlation falls back to rule-only matching within the 30-minute window.
- If `correlate_on` is provided, only the first event ID in `event_ids` is used to extract correlation values.
- Incident updates append to `events`, `detections`, and `notes`; they do not de-duplicate array values.
- `state.last_updated` is important because the Correlator uses it for the 30-minute window.
- The Orchestrator requires `rule_id`; without it, the request is rejected.