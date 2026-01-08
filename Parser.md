# Parser

Herringbone’s Parser unit takes raw ingested logs and deterministically extracts structured fields using configurable selectors (regex, JSON paths, substrings) without making assumptions about the source.
It produces consistent, typed field maps that downstream units (enrichment, detection, correlation) can rely on for accurate analysis and automation.

## Cards

A Parse Card defines how to extract structured fields from a raw log.
It is a small, declarative rule set that tells the Parser what to look for (selectors) and what to produce (fields), without embedding source-specific logic in code.

### CardSet Service



