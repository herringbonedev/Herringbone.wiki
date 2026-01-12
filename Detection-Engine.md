# Incidents

The Incidents unit is responsible for grouping related detections into long-lived investigation records. It provides correlation, state tracking, and lifecycle management for security events produced by the Detection Engine.

An incident represents a security situation that may span multiple events, detections, and time windows, allowing analysts to reason about activity over time rather than isolated alerts.

The unit is composed of three parts:

- **Correlator** – decides whether a detection should create a new incident or attach to an existing one  
- **Orchestrator** – coordinates incident creation and updates based on detection payloads  
- **IncidentSet** – CRUD API for incident records  

## Incident Model

An incident record contains:

- rule identifier
- correlation identity (optional structured object)
- severity
- status (`open`, `investigating`, `closed`)
- list of related event IDs
- timestamps and state metadata

Incidents are stored in MongoDB and updated incrementally as new detections arrive.

## Correlation

When a detection occurs, the correlator evaluates whether it belongs to an existing incident.

Two correlation strategies are supported:

### Rule-only correlation

Incidents are grouped by:

- rule identifier
- time window
- active status

This is used when no `correlate_on` fields are defined in the rule.

### Field-based correlation

Incidents are grouped by:

- rule identifier
- one or more extracted fields from the event (for example `parsed.source_ip`, `parsed.auth_user`)
- time window
- active status

The correlation fields are extracted from the event document using JSON path traversal and stored as a structured `correlation_identity` object inside the incident.

Only incidents with status `open` or `investigating` inside the correlation window are considered candidates.

## Incident Lifecycle

1. Detector emits a detection payload  
2. Orchestrator receives the detection  
3. Orchestrator calls the correlator service  
4. Correlator returns one of:
   - `create` – create a new incident  
   - `attach` – attach to an existing incident  
5. Orchestrator calls the IncidentSet API  
6. Incident record is created or updated  
7. Incident state and metadata are persisted  

## IncidentSet Service

The IncidentSet service provides the persistence layer for incidents.

It supports:

- creating incidents
- attaching events to incidents
- updating incident status
- querying incidents
- listing incidents

It does not perform correlation logic and does not evaluate detection rules.

## MongoDB Collections

```
incidents
incident_events
```

## Data Flow Summary

1. Detector emits detection payload  
2. Orchestrator receives payload  
3. Correlator evaluates correlation rules  
4. IncidentSet API creates or updates incident  
5. MongoDB persists incident state and event linkage  

## Operational Characteristics

- deterministic correlation logic
- time-window based grouping
- horizontally scalable services
- stateless correlator
- durable incident storage
- supports high detection throughput
- safe to operate continuously

## Summary

The Incidents unit transforms low-level detections into structured investigations.

By correlating related activity and maintaining lifecycle state, it enables security teams to track attacks over time, prioritize response, and manage security operations in a consistent and explainable way.

It is the bridge between detection and response in the Herringbone platform.

# Incidents Architecture Diagram

```mermaid
flowchart LR

subgraph DET[Detector]
  DOUT[detection payload]
end

subgraph ORCH[Orchestrator]
  OPROC[process detection]
end

subgraph CORR[Correlator]
  CDECIDE[decide attach or create]
end

subgraph API[IncidentSet API]
  ICREATE[create incident]
  IUPDATE[update incident]
end

subgraph DB[MongoDB]
  INC[(incidents)]
  IE[(incident_events)]
end

DOUT --> OPROC
OPROC --> CDECIDE

CDECIDE --> ICREATE
CDECIDE --> IUPDATE

ICREATE --> INC
IUPDATE --> INC
IUPDATE --> IE
```