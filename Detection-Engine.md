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

- The matcher receives the rule and log data directly from the detector.
- Only the `matched` boolean and `details` string are used by downstream services.
- Correlation and incident handling are performed later in the detection pipeline.
- The service is stateless and safe to scale horizontally.