# Herringbone Quickstart

This guide gets a local Herringbone stack running using **hbctl**, the official control CLI for the platform.

**hbctl is a standalone repository** and acts as the control plane for a separate Herringbone project checkout.

You do not manually run docker-compose.

---

## Prerequisites

You need the following installed locally:

- Docker (Docker Compose v2 required)
- Go 1.21+
- Git
- Linux or macOS (WSL2 works on Windows)

---

## Repository Layout (Important)

hbctl expects the Herringbone project to exist **on disk**, but **not inside the hbctl repo**.

Recommended layout:

```text
~/src/herringbone/
  hbctl/
  herringbone/
```

---

## 1) Clone Repositories

```bash
mkdir -p ~/src/herringbone
cd ~/src/herringbone

git clone https://github.com/herringbonedev/hbctl.git
git clone https://github.com/herringbonedev/herringbone.git
```

---

## 2) Build hbctl

```bash
cd ~/src/herringbone/hbctl
go build -o hbctl
```

(Optional) Install globally:

```bash
sudo mv hbctl /usr/local/bin/
```

Verify:

```bash
hbctl version
```

---

## 3) Set the Active Project

hbctl operates against a **project**, which corresponds to a Herringbone checkout.

From inside the Herringbone repo:

```bash
cd ~/src/herringbone/herringbone
hbctl project set .
```

Verify:

```bash
hbctl project status
```

---

## 4) Inspect Units and Elements

List available units:

```bash
hbctl units
```

List elements for a unit:

```bash
hbctl elements detectionengine
```

---

## 5) Start Services

### Start the Entire Platform

```bash
hbctl start --all
```

### Start a Single Unit

```bash
hbctl start --unit detectionengine
```

### Start a Single Element

```bash
hbctl start --element herringbone-auth
```

---

## 6) Check Status

```bash
hbctl status
```

---

## 7) View Logs

```bash
hbctl logs --element herringbone-auth
```

or

```bash
hbctl logs --unit detectionengine
```

---

## 8) Stop or Restart Services

Stop everything:

```bash
hbctl stop --all
```

Restart a single element:

```bash
hbctl restart --element herringbone-auth
```

---

## Project Model (Core Concept)

Herringbone is organized using a strict **Unit / Element** model.

- **Unit**  
  A logical capability group (auth, detectionengine, logs, incidents, etc.)

- **Element**  
  A deployable service within a unit (API, worker, watcher, ruleset, etc.)

hbctl enforces this model and should always be used instead of raw Docker commands.

---

## Troubleshooting

### No Units or Elements Found
Ensure:
- The project is set correctly
- You are pointing at the correct Herringbone checkout
- Compose files exist and are named correctly

### Containers Start but APIs Fail
Check:
- MongoDB connectivity
- Auth service availability
- Service-to-service token configuration

---

## Next Steps

- Configure ingestion sources
- Add detection rules and fingerprints
- Explore enrichment and classification
- Prepare for Kubernetes or GitOps deployment

hbctl is designed to scale from local development to production-grade orchestration.