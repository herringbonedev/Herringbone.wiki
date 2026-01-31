# hbctl Usage Guide

This is the complete reference for **hbctl**, the Herringbone Control CLI used to run the platform locally with Docker Compose.

---

## Synopsis

```bash
hbctl <command> [options]
```

Common flow:

1) Store encrypted credentials (`hbctl login ...`)
2) Discover what you can run (`hbctl units`, `hbctl elements`)
3) Start (`hbctl start ...`)
4) Observe (`hbctl status`, `hbctl logs ...`)
5) Stop / restart (`hbctl stop`, `hbctl restart ...`)

---

## Where to run hbctl

hbctl is built from the **hbctl** repo, but it is intended to be executed from the **Herringbone repository root** so it can locate the `compose.*.yml` files. fileciteturn2file5L112-L124

---

## Secrets & encrypted credential store

hbctl keeps an encrypted secrets file at:

```text
~/.hbctl/secrets.enc
```

You populate this store using:

```bash
hbctl login <backend> [options]
```

Available backends:
- `mongodb`
- `jwtsecret`
- `servicekey`

---

## Command Reference

### `hbctl help`
Prints usage, commands, and the built-in catalog of elements and units.

```bash
hbctl help
```

---

### `hbctl version`
Prints the hbctl version string.

```bash
hbctl version
```

---

### `hbctl login`
Stores encrypted credentials used by `hbctl start` and other local operations.

#### `hbctl login mongodb`
Stores MongoDB connection credentials.

**Required:**
- `--user`
- `--password`
- `--host`

**Optional:**
- `--port` (default: `27017`)
- `--database` (default: `herringbone`)
- `--auth-source` (default: `admin`)
- `--replica-set`

Example (local compose networking typically uses the Mongo service name `mongodb`):

```bash
hbctl login mongodb --user herringbone --password 'change-me' --host mongodb
```

#### `hbctl login jwtsecret`
Stores the JWT secret phrase.

```bash
hbctl login jwtsecret --secret 'your-jwt-secret-phrase'
```

#### `hbctl login servicekey`
Stores (or generates) the RSA service identity keypair.

Options:
- `--public` path to public key PEM
- `--private` path to private key PEM
- `--public-key` inline public key PEM text
- `--private-key` inline private key PEM text
- `--generate` generate a new keypair
- `--bits` RSA key size when generating (default: `4096`)

Generate (recommended):

```bash
hbctl login servicekey --generate
```

Generate with custom key size:

```bash
hbctl login servicekey --generate --bits 4096
```

---

### `hbctl units`
Lists available units (subsystems).

```bash
hbctl units
```

Notes:
- Units are the logical groupings hbctl uses for start/status/logs.

---

### `hbctl elements`
Lists runnable elements (services).

```bash
hbctl elements
```

Options:
- `--json` output JSON
- `--names` output only element names
- `--filter <text>` filter by name, description, or unit
- `--wide` show wide table with units

Examples:

```bash
hbctl elements --filter parser
hbctl elements --names
hbctl elements --wide
hbctl elements --json
```

---

### `hbctl start`
Starts an element, a unit, or the full stack.

```bash
hbctl start [--element <name> | --unit <name> | --all] [options]
```

Options:
- `--element <name>` element (service) to start
- `--unit <name>` unit (subsystem) to start
- `--all` start the full Herringbone stack
- `--type <UDP|TCP|HTTP>` receiver type (only relevant when starting the receiver)
- `--no-token-create` do not create admin/service tokens

Examples:

Start everything:

```bash
hbctl start --all
```

Start a unit (unit name must match what `hbctl units` prints):

```bash
hbctl start --unit detection
```

Start an element:

```bash
hbctl start --element herringbone-auth
```

Start the receiver (requires `--type`):

```bash
hbctl start --element logingestion-receiver --type UDP
```

Skip token bootstrap/creation:

```bash
hbctl start --all --no-token-create
```

High-level behavior of `start --all` (as captured in your Quickstart): fileciteturn2file1L85-L92
- decrypts `~/.hbctl/secrets.enc`
- ensures MongoDB is running and bootstraps the app user if needed
- starts `herringbone-auth`
- if token bootstrap is enabled, writes runtime secrets/tokens into `./secrets/runtime/`
- starts remaining elements

---

### `hbctl status`
Shows running elements, optionally scoped by unit.

```bash
hbctl status [options]
```

Options:
- `--unit <name>` show status for a specific unit
- `--json` output status as JSON

Examples:

```bash
hbctl status
hbctl status --unit detection
hbctl status --json
```

---

### `hbctl logs`
Views logs for a unit, or for specific element(s) provided as positional arguments.

```bash
hbctl logs [--unit <name>] [--follow] [--tail <N>] [element...]
```

Options:
- `--unit <name>` show logs for a unit (subsystem)
- `--follow` follow log output
- `--tail <N>` number of lines to show from the end of logs

Examples:

Follow logs for a unit:

```bash
hbctl logs --unit parser --follow
```

Tail logs for a specific element (positional element name):

```bash
hbctl logs herringbone-auth --tail 200
```

---

### `hbctl stop`
Stops the full stack, or a specific element.

```bash
hbctl stop [--element <name>]
```

Options:
- `--element <name>` element (service) to stop

Examples:

Stop everything:

```bash
hbctl stop
```

Stop one element:

```bash
hbctl stop --element herringbone-search
```

---

### `hbctl restart`
Restarts a single element.

```bash
hbctl restart --element <name>
```

Options:
- `--element <name>` element (service) to restart

Example:

```bash
hbctl restart --element parser-extractor
```

---

## Built-in Units & Elements (catalog)

hbctl ships with a built-in catalog used by `hbctl help`, `hbctl units`, and `hbctl elements`.

### Units
- `database`
- `receiver`
- `logs`
- `search`
- `auth`
- `parser`
- `detection`
- `incidents`
- `operations-center`

### Elements
- `logingestion-receiver` — UDP/TCP/HTTP log ingestion receiver (unit: `receiver`)
- `herringbone-logs` — Logs API (unit: `logs`)
- `herringbone-search` — Read-only search API (unit: `search`)
- `herringbone-auth` — Standard authentication API (unit: `auth`)
- `parser-cardset` — Cardset metadata parser service (unit: `parser`)
- `parser-enrichment` — Log enrichment parser service (unit: `parser`)
- `parser-extractor` — Regex/JSONPath extractor service (unit: `parser`)
- `detectionengine-detector` — Detection engine detector service (unit: `detection`)
- `detectionengine-matcher` — Detection engine matcher service (unit: `detection`)
- `detectionengine-ruleset` — Detection engine ruleset service (unit: `detection`)
- `incidents-incidentset` — Incident aggregation & tracking service (unit: `incidents`)
- `incidents-correlator` — Incident correlation engine (unit: `incidents`)
- `incidents-orchestrator` — Incident orchestration service (unit: `incidents`)
- `operations-center` — Operations Center UI (unit: `operations-center`)

Note:
- `mongodb` is treated as part of the `database` unit in hbctl’s unit mapping, even though it is not listed in the elements table output.

---

## Local update / reset helpers (development only)

### Refresh images before stop/start or restart

If you are updating images locally and want to remove stale layers/unused resources first:

```bash
docker system prune -f
```

Then restart your stack:

```bash
hbctl stop
hbctl start --all
```

### Recreate MongoDB from scratch (local only)

If you need to fully reset MongoDB locally (this **deletes all Mongo data**):

```bash
docker volume rm herringbone_mongo_data
```

Then start again:

```bash
hbctl start --all
```

---

## Common errors

### `error: --type required for receiver`
Start the receiver with a type:

```bash
hbctl start --element logingestion-receiver --type UDP
```

### Secrets not found / decrypt errors
If you see failures like “failed to load MongoDB secret / JWT secret / service keys”, you likely have not run the corresponding `hbctl login ...` command yet or entered the wrong encryption passphrase. fileciteturn2file0L106-L108