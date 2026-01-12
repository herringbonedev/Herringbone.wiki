# Detection Engine

Herringbone’s Detection Engine evaluates parsed events against declarative detection rules to identify security-relevant behavior in a deterministic and explainable way.

It separates rule storage, rule evaluation, and matching logic into independent components so detection remains:

- deterministic (same input → same result)  
- stateless at evaluation time  
- horizontally scalable  
- explainable (rule driven, not opaque ML)  
- safe to operate continuously  

The unit is composed of three parts:

- **Ruleset** – CRUD API for detection rules  
- **Matcher** – stateless rule evaluator  
- **Detector** – worker that orchestrates detection at scale  

---

## Rules

A Detection Rule defines what constitutes suspicious or malicious behavior over structured event data.

Rules operate only on parsed fields (for example `parsed.auth_user`, `parsed.source_ip`) and never on raw logs directly. This ensures detection logic remains consistent regardless of log source format.

---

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

---

## Example Rule

```json
{
  "name": "Sudo suspicious command",
  "severity": 85,
  "description": "Sudo used for potentially dangerous command.",
  "rule": {
    "key": "parsed.command",
    "regex": "(?i)\\b(curl|wget|nc|netcat|socat)\\b"
  },
  "correlate_on": ["parsed.source_ip"]
}
