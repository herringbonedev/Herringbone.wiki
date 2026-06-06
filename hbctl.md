# hbctl Operator Guide

`hbctl` is the local control CLI for Herringbone Docker Compose deployments.

It is used to start, stop, upgrade, inspect, and bootstrap Herringbone services while protecting local MongoDB data and managing the runtime secrets required by the platform.

This page is intended for operators running Herringbone locally with Docker Compose.

---

## Table of Contents

- [What hbctl Is](#what-hbctl-is)
- [What hbctl Is Not](#what-hbctl-is-not)
- [Required Directory Layout](#required-directory-layout)
- [Core Concepts](#core-concepts)
- [Core vs Enterprise Mode](#core-vs-enterprise-mode)
- [Build and Install](#build-and-install)
- [Version and Revision](#version-and-revision)
- [Secrets Model](#secrets-model)
- [Authentication and User Tokens](#authentication-and-user-tokens)
- [Starting the Stack](#starting-the-stack)
- [Stopping the Stack](#stopping-the-stack)
- [Status](#status)
- [Logs](#logs)
- [Receivers](#receivers)
- [Upgrade Workflows](#upgrade-workflows)
- [MongoDB Init and Migration Replay](#mongodb-init-and-migration-replay)
- [MongoDB Safety Rules](#mongodb-safety-rules)
- [Service Account Token Bootstrap](#service-account-token-bootstrap)
- [Prune](#prune)
- [Common Operator Workflows](#common-operator-workflows)
- [Troubleshooting](#troubleshooting)
- [Environment Variables](#environment-variables)
- [Command Reference](#command-reference)
- [Operational Philosophy](#operational-philosophy)

---

## What hbctl Is

`hbctl` is the control-plane CLI for operating a local Herringbone deployment.

It wraps Docker Compose operations with Herringbone-specific lifecycle rules so the operator does not have to manually coordinate dozens of services, token files, compose projects, MongoDB initialization, and safe upgrade behavior.

## Required Directory Layout

Run `hbctl` from the Herringbone `docker/` directory.

Example core/free checkout:

```text
~/Projects/Herringbone/
  docker/
    compose.mongo.yml
    compose.proxy.yml
    compose.herringbone.auth.yml
    compose.parser.extractor.yml
    compose.search.yml
    init-mongo.js
    secrets/
```

Example enterprise checkout:

```text
~/Projects/Herringbone-enterprise/
  docker/
    compose.mongo.yml
    compose.proxy.yml
    compose.herringbone.auth.yml
    compose.fingerprint.scoreset.yml
    compose.fingerprint.identifier.yml
    compose.parser.enrichment.yml
    init-mongo.js
    secrets/
```

Run commands from the `docker/` directory:

```bash
cd ~/Projects/Herringbone/docker
hbctl status
```

Enterprise:

```bash
cd ~/Projects/Herringbone-enterprise/docker
hbctl status
```

`hbctl` expects compose files and `init-mongo.js` to be discoverable from the current working directory.

---

## Core Concepts

### Protected Core

Protected core services are services that should not be stopped, pruned, recreated, or upgraded accidentally.

Protected core services are:

- MongoDB
- proxy
- auth

These services are treated differently because they are foundational:

- MongoDB stores platform data.
- Auth issues and validates tokens.
- Proxy provides the normal local entry point.

`hbctl stop --all` does not stop protected core services by default.

### Application Services

Application services are the normal Herringbone services that can be stopped, pruned, recreated, or upgraded more safely.

Examples:

- parser services
- search services
- detection services
- incident services
- operations center
- fingerprint services
- enrichment services

### Receivers

Receivers are intentionally managed separately from the main stack.

A receiver has its own:

- type
- port
- mode
- compose project
- runtime environment

This prevents accidental port conflicts and keeps receiver lifecycle separate from the rest of the system.

### Units

A unit is a logical subsystem.

Examples:

- `auth`
- `parser`
- `detection`
- `incidents`
- `search`
- `logs`
- `fingerprint`

### Elements

An element is one deployable service.

Examples:

- `herringbone-auth`
- `parser-extractor`
- `parser-cardset`
- `herringbone-search`
- `detectionengine-detector`
- `incidents-orchestrator`
- `fingerprint-scoreset`
- `fingerprint-identifier`

---

## Core vs Enterprise Mode

`hbctl` supports two deployment modes.

### Core / Free Mode

Core/free mode is the default.

```bash
hbctl start --all
```

Core/free mode:

- starts core/free services
- uses the normal compose service names
- replays the common `init-mongo.js`
- ensures default org data
- ensures scopes
- ensures indexes
- does not create enterprise platform org data
- does not start enterprise-only services

### Enterprise Mode

Enterprise mode is explicit.

```bash
hbctl start --all --enterprise
```

Enterprise mode:

- includes enterprise services
- sets enterprise runtime environment
- bootstraps enterprise service accounts
- replays the common `init-mongo.js`
- ensures enterprise platform/org seed data
- starts enterprise application services

Enterprise mode does **not** rename Docker Compose services.

Compose service names stay the real service names from the compose files, for example:

```text
herringbone-auth
fingerprint-scoreset
fingerprint-identifier
parser-enrichment
```

`--enterprise` controls mode and included services. It does not mean Docker service names get a `-e` suffix.

---

## Build and Install

Build from the hbctl repository:

```bash
go build -o hbctl .
```

Install globally:

```bash
sudo cp hbctl /usr/local/bin/hbctl
```

Verify:

```bash
hbctl version
```

If the repository includes a Makefile, use:

```bash
make build
sudo cp hbctl /usr/local/bin/hbctl
```

or:

```bash
make install
```

---

## Version and Revision

Check the installed version:

```bash
hbctl version
```

Example output:

```text
version  alpha-0.6.0
rev      rev-a3f9c21b7e04
```

The `version` field is the public hbctl version.

The `rev` field is an opaque build identifier. It should not describe the patch or feature name. It exists so operators can confirm that they installed a newer build.

---

## Secrets Model

`hbctl` uses two kinds of secrets.

### Encrypted hbctl Secrets

Encrypted CLI-managed secrets are stored in:

```text
~/.hbctl/secrets.enc
```

This file may contain values such as:

- MongoDB bootstrap credentials
- saved auth token
- login metadata
- service bootstrap metadata

### Runtime Secret Files

Runtime files used by Docker Compose live under:

```text
secrets/runtime/
```

Examples:

```text
bootstrap_token
jwt_secret
service_jwt_private_key
service_jwt_public_key
herringbone_service_token
parser_extractor_service_token
parser_cardset_service_token
detectionengine_detector_service_token
fingerprint_scoreset_service_token
fingerprint_identifier_service_token
parser_enrichment_service_token
```

These files are bind-mounted into containers by Docker Compose.

Because Docker bind mounts require the source file to exist, `hbctl` creates missing runtime token files before starting services.

### Custom Secrets Directory

Use `--secrets` to place hbctl-managed secrets somewhere else:

```bash
hbctl --secrets /secure/herringbone/secrets start --all
```

When `--secrets` is used:

- encrypted hbctl secrets are stored at `<path>/secrets.enc`
- runtime secret files are written under `<path>/runtime`
- compose-compatible environment variables are exported for relocated secrets paths

---

## Authentication and User Tokens

Log in to Herringbone auth and store the returned user token in the encrypted hbctl secrets store:

```bash
hbctl login -u admin@example.com -p 'your-password'
```

Override auth URL and path if needed:

```bash
hbctl login -u admin@example.com -p 'your-password' \
  --auth-url http://localhost:7001 \
  --login-path /login
```

The stored token is saved under `auth_token` in `secrets.enc`.

The token is not printed to the terminal.

Manual curl equivalent:

```bash
TOKEN=$(
  curl -sS -X POST "http://localhost:8080/herringbone/auth/login" \
    -H "Content-Type: application/json" \
    -d '{"email":"admin@example.com","password":"your-password"}' \
  | jq -r '.access_token // .token // .jwt // .accessToken'
)

echo "$TOKEN"
```

---

## Starting the Stack

### Start Core / Free

```bash
hbctl start --all
```

What happens:

1. Loads encrypted hbctl secrets.
2. Prepares runtime auth secrets.
3. Ensures proxy exists and is running.
4. Ensures MongoDB exists and is running.
5. Ensures auth exists and is running.
6. Replays common `init-mongo.js`.
7. Skips enterprise platform/org seed.
8. Ensures required service account token files exist.
9. Starts application services.
10. Does not start receivers.

### Start Enterprise

```bash
hbctl start --all --enterprise
```

What happens:

1. Loads encrypted hbctl secrets.
2. Prepares runtime auth secrets.
3. Ensures proxy exists and is running.
4. Ensures MongoDB exists and is running.
5. Ensures auth exists and is running.
6. Replays common `init-mongo.js`.
7. Ensures enterprise platform/org seed data.
8. Ensures required core and enterprise service account token files exist.
9. Starts application and enterprise services.
10. Does not start receivers.

### Start a Unit

```bash
hbctl start --unit parser
```

Enterprise unit:

```bash
hbctl start --unit fingerprint --enterprise
```

### Start an Element

```bash
hbctl start --element parser-extractor
```

Enterprise element:

```bash
hbctl start --element fingerprint-identifier --enterprise
```

---

## Stopping the Stack

Stop application services:

```bash
hbctl stop --all
```

This stops and prunes application containers.

It does not remove volumes.

It does not stop protected core services.

Protected core services must be stopped explicitly:

```bash
hbctl stop --mongo
hbctl stop --proxy
hbctl stop --auth
```

Keep stopped containers around for debugging:

```bash
hbctl stop --all --keep-containers
```

Stop one unit:

```bash
hbctl stop --unit parser
```

Stop one element:

```bash
hbctl stop --element parser-extractor
```

---

## Status

Show compact status:

```bash
hbctl status
```

The default status view should stay small.

Example:

```text
SERVICE                  STATE     REPLICAS   PORTS
herringbone-auth         running   1/1        7001
herringbone-search       running   1/1        7014
parser-extractor         running   3/3
```

Include stopped/exited containers:

```bash
hbctl status --all
```

Machine-readable output:

```bash
hbctl status --json
```

---

## Logs

Show unit logs:

```bash
hbctl logs --unit parser
```

Follow unit logs:

```bash
hbctl logs --unit parser --follow
```

Show element logs:

```bash
hbctl logs --element parser-extractor
```

Follow element logs:

```bash
hbctl logs --element parser-extractor --follow
```

---

## Receivers

Receivers are managed separately.

### Start a UDP Receiver

```bash
hbctl receiver start --type udp --port 7004
```

Enterprise:

```bash
hbctl receiver start --type udp --port 7004 --enterprise
```

### Start a TCP Receiver

```bash
hbctl receiver start --type tcp --port 7004
```

### List Receivers

```bash
hbctl receiver list
```

### Receiver Logs

```bash
hbctl receiver logs --type udp --port 7004 --follow
```

### Restart a Receiver

```bash
hbctl receiver restart --type udp --port 7004
```

### Stop a Receiver

```bash
hbctl receiver stop --type udp --port 7004
```

### Forward Receiver Example

```bash
hbctl receiver start \
  --type udp \
  --mode forward \
  --port 9050 \
  --forward-route 10.0.0.25:7004 \
  --ingestion-key-file ./ingestion.key
```

Inline key:

```bash
hbctl receiver start \
  --type udp \
  --mode forward \
  --port 9050 \
  --forward-route 10.0.0.25:7004 \
  --ingestion-key hb_ingest_existing_value
```

`hbctl` does not mint ingestion keys for receiver forwarding. Supply the existing key.

---

## Upgrade Workflows

`hbctl upgrade` has four main modes.

### 1. List Available Releases

```bash
hbctl upgrade --list-releases
```

Limit results:

```bash
hbctl upgrade --list-releases --limit 5
```

JSON:

```bash
hbctl upgrade --list-releases --json
```

This lists GitHub releases only. It does not compare the local version.

### 2. Stage a Release Without Applying It

```bash
hbctl upgrade --release-tag <tag>
```

This:

1. downloads the release
2. extracts it under `.hbctl/releases/`
3. archives the current compose directory under `.hbctl/archive/<tag>-<timestamp>/`
4. preserves `secrets/`, `secrets.enc`, and `.hbctl/`
5. installs the new release files
6. does not restart services

Use this when you want to inspect the staged files before applying.

### 3. Stage and Apply a Release

```bash
hbctl upgrade --release-tag <tag> --now
```

Enterprise:

```bash
hbctl upgrade --release-tag <tag> --now --enterprise
```

This stages the release and then performs a safe local upgrade.

### 4. Safe Local Upgrade

```bash
hbctl upgrade --all
```

Enterprise:

```bash
hbctl upgrade --all --enterprise
```

This does not download a release. It applies the compose files already present in the current directory.

Upgrade one element:

```bash
hbctl upgrade --element parser-extractor
```

Enterprise element:

```bash
hbctl upgrade --element fingerprint-identifier --enterprise
```

### Safe Upgrade Steps

A safe local upgrade:

1. ensures MongoDB is reachable
2. replays common `init-mongo.js`
3. runs enterprise platform/org seed only when `--enterprise` is supplied
4. ensures runtime token files exist
5. pulls images unless `--no-pull` is supplied
6. recreates targeted app service containers
7. does not run `docker compose down`
8. does not remove Docker volumes
9. does not manage receivers

Preview:

```bash
hbctl upgrade --all --dry-run
```

Skip pulls:

```bash
hbctl upgrade --all --no-pull
```

---

## MongoDB Init and Migration Replay

`hbctl` replays `init-mongo.js` after MongoDB is reachable.

This matters because Docker's native MongoDB init hook only runs on a brand-new empty volume.

If an existing deployment already has a MongoDB volume, changes to `init-mongo.js` would normally not be applied. hbctl fixes that by replaying the init script as an idempotent migration seed.

Use `init-mongo.js` for safe, repeatable database add-ons such as:

- scopes
- scope metadata updates
- default org seed
- indexes
- default collection records
- non-destructive schema support data

Core/free mode:

```text
common init only
```

Enterprise mode:

```text
common init
enterprise platform/org seed
```

Enterprise-only platform data should not be created in core/free mode.

---

## MongoDB Safety Rules

MongoDB is protected.

Normal hbctl operations must not remove MongoDB data.

Avoided during normal lifecycle operations:

```bash
docker compose down -v
docker volume rm
docker rm -v
```

`hbctl stop --all` leaves MongoDB running.

`hbctl upgrade --all` does not recreate MongoDB.

MongoDB image upgrades should be manual and deliberate.

Recommended before any manual MongoDB upgrade:

1. stop app services
2. back up MongoDB
3. verify backup
4. upgrade MongoDB intentionally
5. restart services

---

## Service Account Token Bootstrap

Many Herringbone services require service account tokens mounted from `secrets/runtime`.

Before starting services, hbctl checks for required token files and creates missing ones.

Use `--token-create` to force refresh tokens:

```bash
hbctl start --all --token-create
```

Enterprise:

```bash
hbctl start --all --enterprise --token-create
```

Single service:

```bash
hbctl start --element parser-extractor --token-create
```

The old `--no-token-create` flag is deprecated and should not be used.

---

## Prune

Remove stopped Herringbone application containers:

```bash
hbctl prune
```

This does not remove volumes.

Include protected core containers only when explicitly requested:

```bash
hbctl prune --core
```

Even with `--core`, volumes are not removed.

---

## Common Operator Workflows

### Fresh Core Start

```bash
cd ~/Projects/Herringbone/docker
hbctl start --all
hbctl receiver start --type udp --port 7004
hbctl status
```

### Fresh Enterprise Start

```bash
cd ~/Projects/Herringbone-enterprise/docker
hbctl start --all --enterprise
hbctl receiver start --type udp --port 7004 --enterprise
hbctl status
```

### Stop Apps, Keep Core Running

```bash
hbctl stop --all
```

### Stop Everything

```bash
hbctl stop --all
hbctl stop --auth
hbctl stop --proxy
hbctl stop --mongo
```

### Refresh Current Compose Files

```bash
hbctl upgrade --all
```

Enterprise:

```bash
hbctl upgrade --all --enterprise
```

### Download a Release and Apply Later

```bash
hbctl upgrade --list-releases
hbctl upgrade --release-tag <tag>
hbctl upgrade --all
```

### Download a Release and Apply Now

```bash
hbctl upgrade --release-tag <tag> --now
```

Enterprise:

```bash
hbctl upgrade --release-tag <tag> --now --enterprise
```

### Restart One Service

```bash
hbctl restart --element parser-extractor
```

### Upgrade One Service

```bash
hbctl upgrade --element parser-extractor
```

---

## Troubleshooting

### `platform org not initialized`

This only matters for enterprise.

Run enterprise startup or upgrade so enterprise seed runs:

```bash
hbctl start --all --enterprise
```

or:

```bash
hbctl upgrade --all --enterprise
```

Core/free mode should not create enterprise platform org data.

### Missing Runtime Token File

Example error:

```text
bind source path does not exist: secrets/runtime/fingerprint_scoreset_service_token
```

Fix:

```bash
hbctl start --all --enterprise --token-create
```

Core:

```bash
hbctl start --all --token-create
```

### Port Already Allocated

A fixed host port can only be bound by one container.

If a service publishes a fixed port such as:

```text
7051:7051
```

do not run multiple replicas of that service on the same host.

### Receiver Restarting in Main Project

Receivers should not be started by `hbctl start --all`.

Stop the accidental main-project receiver:

```bash
hbctl stop --element logingestion-receiver
```

Start the dedicated receiver:

```bash
hbctl receiver start --type udp --port 7004
```

Enterprise:

```bash
hbctl receiver start --type udp --port 7004 --enterprise
```

### Too Many Exited Containers in Status

Default status should hide stopped containers.

Clean old stopped app containers:

```bash
hbctl prune
```

If you intentionally want to inspect stopped containers:

```bash
hbctl status --all
```

### MongoDB Auth Problems

Do not delete the MongoDB volume first.

Check status:

```bash
hbctl status
```

Try starting again:

```bash
hbctl start --all
```

If credentials were changed manually, fix the stored hbctl MongoDB credentials or recover the MongoDB root password.

### Reset Local MongoDB

This deletes local data permanently:

```bash
docker volume rm herringbone_mongo_data
hbctl start --all
```

Only use this for disposable local development data.

---

## Environment Variables

Disable color:

```bash
NO_COLOR=1 hbctl status
HBCTL_NO_COLOR=1 hbctl upgrade --all --dry-run
```

Use a GitHub token for release listing or downloads:

```bash
GITHUB_TOKEN=ghp_xxx hbctl upgrade --list-releases
```

Custom secrets directory:

```bash
hbctl --secrets /secure/herringbone/secrets start --all
```

---

## Command Reference

### Version

```bash
hbctl version
```

### Status

```bash
hbctl status
hbctl status --all
hbctl status --json
```

### Login

```bash
hbctl login -u <email> -p <password>
hbctl login -u <email> -p <password> --auth-url http://localhost:7001 --login-path /login
```

### Start

```bash
hbctl start --all
hbctl start --all --enterprise
hbctl start --unit parser
hbctl start --element parser-extractor
```

### Stop

```bash
hbctl stop --all
hbctl stop --unit parser
hbctl stop --element parser-extractor
hbctl stop --mongo
hbctl stop --proxy
hbctl stop --auth
```

### Restart

```bash
hbctl restart --element parser-extractor
hbctl restart --unit parser
hbctl restart --all
```

### Logs

```bash
hbctl logs --unit parser
hbctl logs --element parser-extractor
hbctl logs --unit parser --follow
```

### Upgrade

```bash
hbctl upgrade --list-releases
hbctl upgrade --release-tag <tag>
hbctl upgrade --release-tag <tag> --now
hbctl upgrade --all
hbctl upgrade --all --enterprise
hbctl upgrade --element parser-extractor
```

### Receiver

```bash
hbctl receiver start --type udp --port 7004
hbctl receiver start --type udp --port 7004 --enterprise
hbctl receiver list
hbctl receiver logs --type udp --port 7004 --follow
hbctl receiver restart --type udp --port 7004
hbctl receiver stop --type udp --port 7004
```

### Prune

```bash
hbctl prune
hbctl prune --core
```