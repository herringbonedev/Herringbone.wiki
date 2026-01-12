# Incidents

The Incidents unit is responsible for grouping related detections into long lived investigation records. It provides correlation, state tracking, and lifecycle management for security events detected by the Detection Engine.

An incident represents a security situation that may span multiple events, detections, and time windows.

## Components

The Incidents unit is composed of three services:

- Correlator – decides whether a detection should create a new incident or attach to an existing one
- Orchestrator – coordinates incident creation and updates based on detection payloads
- IncidentSet API – CRUD interface for incident records

## Incident Model

An incident contains:

- rule identifier
- correlation identity (optional)
- severity
- status (open, investigating, closed)
- list of related event ids
- timestamps and state metadata

Incidents are stored in MongoDB and updated incrementally as new detections arrive.

## Correlation

When a detection occurs, the correlator evaluates whether it belongs to an existing incident.

Correlation strategies:

- Rule only correlation – group by rule id within a time window
- Field based correlation – group by rule id and one or more extracted fields such as source IP or username

The correlation window is time based and only considers active incidents.

## Incident Lifecycle

1. Detection occurs
2. Orchestrator sends detection payload to correlator
3. Correlator returns one of:
   - create new incident
   - attach to existing incident
4. IncidentSet API creates or updates the incident
5. Incident status and metadata are updated

## IncidentSet API

The IncidentSet service provides:

- create incident
- attach events to incident
- update incident status
- query incidents
- list incidents

It does not perform correlation logic.

## MongoDB Collections

```
incidents
incident_events
```

## Data Flow Summary

1. Detector emits detection payload
2. Orchestrator receives detection
3. Correlator evaluates existing incidents
4. IncidentSet API creates or updates incident
5. MongoDB persists incident state

## Operational Characteristics

- deterministic correlation
- time window based grouping
- horizontally scalable services
- stateless correlation logic
- durable incident storage
- supports high detection throughput

## Summary

The Incidents unit transforms individual detections into structured investigations. By correlating related activity and maintaining lifecycle state, it enables security teams to reason about attacks over time rather than isolated events.

It is the bridge between low level detections and high level security response.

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
