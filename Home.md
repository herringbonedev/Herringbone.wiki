# Herringbone Wiki

Welcome to the **Herringbone** documentation wiki.

Herringbone is a modular, unit/element based security analytics platform designed to ingest, normalize, analyze, and act on high‑volume log data.  
This wiki documents **how the platform is operated**, **how components fit together**, and **how to work on it locally**.

If you are new here, start with the **Quickstart**.

## Getting Started

- **Quickstart (Local Development)**  
  Get a full Herringbone stack running locally using `hbctl` and Docker Compose.  
  → [Quick Start](https://github.com/herringbonedev/Herringbone/wiki/Quick-Start)

- **hbctl Usage Guide**  
  Complete reference for the Herringbone control CLI: commands, flags, and workflows.  
  → [hbctl Usage Guide](https://github.com/herringbonedev/Herringbone/wiki/hbctl)

## Version Compatibility Chart

| hbctl Version | Compatible Herringbone Versions |
|---|---|
| alpha-0.1.0 | alpha-0.1.0 |
| alpha-0.2.0 | alpha-0.2.0 → alpha-0.2.4 | 
| alpha-0.4.0 | alpha-0.4.2 |
| alpha-0.4.2 | alpha-0.4.3 → alpha-0.5.0|

## Core Concepts

Before diving into individual services, it helps to understand the platform model:

- **Units**  
  Logical subsystems (auth, parser, detection, incidents, search, etc.)

- **Elements**  
  Deployable services inside a unit (API, worker, extractor, matcher, UI, etc.)

- **hbctl**  
  The control‑plane CLI that:
  - Discovers units and elements
  - Manages encrypted local secrets
  - Starts, stops, restarts, and inspects services
  - Orchestrates Docker Compose on your behalf

hbctl enforces this model consistently across the platform.

## Platform Areas

High‑level areas of the Herringbone platform:

- **Ingestion**  
  Receivers for syslog, JSON, and application logs

- **Parsing & Enrichment**  
  Cardsets, extractors, and enrichment pipelines

- **Detection Engine**  
  Rulesets, matchers, and detectors

- **Incidents**  
  Correlation, orchestration, and incident lifecycle management

- **Search & Logs**  
  Read‑only log and search APIs

- **Operations Center**  
  Web UI for visibility and operations

Each area maps cleanly to one or more units and elements.

## Local Development

For local work, Herringbone is run with:

- Docker + Docker Compose v2
- hbctl as the single control entry point
- Encrypted secrets stored at `~/.hbctl/secrets.enc`

Important rules:
- Run `hbctl` **from the Herringbone repo root**
- Do not manually invoke `docker-compose`
- Use `hbctl login` to manage credentials

## Common Workflows

Typical developer workflows:

- Start everything:
  ```bash
  hbctl start --all
  ```

- Inspect what is running:
  ```bash
  hbctl status
  ```

- View logs:
  ```bash
  hbctl logs --unit parser --follow
  ```

- Restart a service:
  ```bash
  hbctl restart --element parser-extractor
  ```

- Fully reset local MongoDB (destructive):
  ```bash
  docker volume rm herringbone_mongo_data
  hbctl start --all
  ```

## Philosophy

Herringbone is intentionally:
- Modular
- Explicit
- Operator‑controlled
- Built to scale from local development to production