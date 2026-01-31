This wiki is your complete guide to mastering Herringbone, equipping you with the knowledge to build your own custom SIEM or log management solution.

Before diving into the hands-on guides, we highly recommend starting with the Concepts documentation. It lays the foundation for everything else you’ll learn here and will help you get the most out of the practical resources that follow.

# Herringbone Quickstart

This guide gets a local Herringbone stack running using **hbctl**, the official control CLI for the platform.

No manual docker-compose commands are required.

---

## Prerequisites

You need the following installed locally:

- Docker (with Docker Compose v2)
- Go 1.21+ (for building hbctl)
- Git
- Linux or macOS (WSL2 works on Windows)

---

## Clone the Repository

```bash
git clone https://github.com/herringbonedev/herringbone.git
cd herringbone
```

If you are working with private or enterprise repositories, clone those instead.

---

## Build hbctl

hbctl is the control plane for starting, stopping, and managing the Herringbone platform.

```bash
cd hbctl
go build -o hbctl
```

(Optional) Install globally:

```bash
sudo mv hbctl /usr/local/bin/
```

Verify:

```bash
hbctl --help
```

---

## Initialize Secrets

Herringbone uses encrypted, project-scoped secrets managed by hbctl.

On first run, hbctl will prompt you to initialize and encrypt secrets such as:

- MongoDB credentials
- JWT signing secrets
- Bootstrap tokens (optional)

```bash
hbctl secrets init
```

Secrets are stored locally and decrypted only at runtime.

---

## Start the Platform

### Start the Full Stack

```bash
hbctl start --project herringbone --all
```

This will:

- Decrypt secrets
- Generate runtime environment variables
- Start all units and elements in dependency order

---

### Start a Specific Unit

```bash
hbctl start --project herringbone --unit detectionengine
```

---

### Start a Specific Element

```bash
hbctl start --project herringbone --element herringbone-auth
```

---

## Verify Services

Check running containers:

```bash
docker ps
```

Check logs for a specific element:

```bash
docker logs herringbone-auth
```

---

## Stop the Platform

### Stop Everything

```bash
hbctl stop --project herringbone
```

### Stop a Specific Element

```bash
hbctl stop --project herringbone --element herringbone-auth
```

---

## Project Model (Important)

Herringbone is organized using a strict **Unit / Element** model:

- **Unit**  
  A logical capability group (auth, detectionengine, logs, incidents, etc.)

- **Element**  
  A deployable service inside a unit (API, worker, watcher, ruleset, etc.)

hbctl enforces this model and should always be used instead of raw Docker commands.

---

## Authentication Notes

- User authentication is handled by `herringbone-auth`
- Internal services use service tokens
- Bootstrap mode may be enabled during first startup
- Production deployments should disable bootstrap mode and rotate secrets

---

## Troubleshooting

### Compose File Not Found
Ensure you are running hbctl from the repository root and that compose files exist for the requested unit/element.

### Secrets Decryption Fails
Re-run:

```bash
hbctl secrets init
```

Ensure your passphrase is correct.

### Containers Start but APIs Fail
Check:
- MongoDB connectivity
- JWT secrets
- Service-to-service tokens

---

## Next Steps

- Explore the API docs for each unit
- Configure ingestion sources
- Add rules, fingerprints, and enrichment
- Deploy to Kubernetes using Kustomize or GitOps

hbctl is designed to scale from local development to production deployments with minimal changes.