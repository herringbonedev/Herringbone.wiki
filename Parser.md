# Parser

Herringbone’s Parser unit takes raw ingested logs and deterministically extracts structured fields using configurable selectors (regex, JSON paths, substrings) without making assumptions about the source.
It produces consistent, typed field maps that downstream units (enrichment, detection, correlation) can rely on for accurate analysis and automation.

## Cards

A Parse Card defines how to extract structured fields from a raw log.
It is a small, declarative rule set that tells the Parser what to look for (selectors) and what to produce (fields), without embedding source-specific logic in code.

### Anatomy of a Card

| Field              | Type        | Purpose                                                                 | Example Value                                      |
|--------------------|-------------|-------------------------------------------------------------------------|---------------------------------------------------|
| `name`             | string      | Human-readable name of the parse card                                   | `Linux Mint - SSH Authentication event`           |
| `selector`         | object      | Gate that determines when this card should run                          | `{ "type": "raw", "value": "sshd[" }`             |
| `selector.type`    | string      | Selector strategy                                                       | `raw`, `source_address`                           |
| `selector.value`   | string      | Substring or key used to match incoming logs                            | `sshd[`                                           |
| `regex`            | array       | List of regex-based extraction rules                                    | `[ { "auth_user": "for\\s+user..." } ]`           |
| `regex[*]`         | object      | Single regex extractor                                                  | `{ "source_ip": "from\\s+(\\S+)" }`               |
| `regex key`        | string      | Output field name written to `parsed.<key>`                             | `auth_user`                                      |
| `regex value`      | string      | Regular expression used to extract the value                            | `for\\s+(?:invalid\\s+user\\s+)?(\\S+)`           |
| `jsonp`            | array       | List of JSON-path based extraction rules                                | `[ { "http.method": "$.request.method" } ]`      |
| `jsonp[*]`         | object      | Single JSON-path extractor                                              | `{ "status": "$.response.status" }`               |
| `jsonp key`        | string      | Output field name written to `parsed.<key>`                             | `http_method`                                    |
| `jsonp value`      | string      | JSONPath expression evaluated against structured input                 | `$.request.method`                               

## CardSet

Lightweight API for parse cards. It only handles creating, reading, updating, and deleting card definitions, while the actual parsing logic runs elsewhere. This separation keeps parsing deterministic and fast, and lets cards be safely versioned, tested, and evolved without touching the ingestion pipeline.

The service requires a MongoDB connection for Card storage.
```
MONGO_HOST=
MONGO_PORT=
MONGO_USER=
MONGO_PASS=
DB_NAME=
AUTH_DB=
```

Create a new card using the `/parser/cardset/insert_card` route with the following example data
```json
{
  "name": "Linux Mint - SSH Authentication event",
  "selector": {
    "type": "raw",
    "value": "sshd["
  },
  "regex": [
    {
      "auth_result": "(Failed|Accepted)"
    },
    {
      "auth_user": "for\\s+(?:invalid\\s+user\\s+)?(\\S+)"
    },
    {
      "source_ip": "from\\s+(\\S+)"
    }
  ]
}
```

Grab a list of Cards with a matching selector value using `/parser/cardset/pull_cards`
```json
{
  "selector_type": "raw",
  "selector_value": "sshd[",
  "limit": 10
}
```

You can also pull all Cards `/parser/cardset/pull_all_cards`

For updating cards you must send a full Card to the `/parser/cardset/update_card` route
```json
{
  "name": "Linux Mint - SSH Authentication event (v2)",
  "selector": {
    "type": "raw",
    "value": "sshd["
  },
  "regex": [
    { "auth_result": "(Failed|Accepted)" },
    { "auth_user": "for\\s+(?:invalid\\s+user\\s+)?(\\S+)" },
    { "source_ip": "from\\s+(\\S+)" },
    { "auth_method": "(password|publickey)" }
  ]
}
```

Deleting Cards with a matching selector value `/parser/cardset/delete_cards`
```json
{
  "selector_type": "raw",
  "selector_value": "sshd["
}
```

## Extractor

The Extractor microservice is a stateless utility that applies a single parse card to a single input. Given a card definition and either raw text or JSON, it runs the card’s regex and/or jsonp extractors and returns the structured results.

Use the `/parser/extractor/parse` with a Card and raw data to get the parsed results
```json
{
  "card": {
    "selector": {
      "type": "raw",
      "value": "sshd["
    },
    "regex": [
      { "auth_result": "(Failed|Accepted)" },
      { "auth_user": "for\\s+(?:invalid\\s+user\\s+)?(\\S+)" },
      { "source_ip": "from\\s+(\\S+)" }
    ]
  },
  "input": "<34>Jan 7 sshd[1234]: Failed password for invalid user andrew from 203.0.113.45 port 22"
}
```

Example response:
```json
{
  "results": {
    "auth_result": ["Failed"],
    "auth_user": ["andrew"],
    "source_ip": ["203.0.113.45"]
  }
}
```

## Enrichment

