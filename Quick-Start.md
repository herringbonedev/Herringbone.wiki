# Herringbone Quickstart (Local, hbctl)

This guide gets a local Herringbone stack running using **hbctl**.

**Important:** `hbctl` lives in the **hbctl repo**, and it is meant to be executed from the **Herringbone repo root**
(where the `compose.*.yml` files live). hbctl shells out to Docker Compose using those files.

---

## Prerequisites

- Docker (Docker Compose v2)
- Go 1.21+
- Git
- Linux or macOS (WSL2 works on Windows)

---

## 1) Clone the Repositories

Recommended layout (side-by-side):

```text
~/src/herringbone/
  hbctl/
  herringbone/
```

Clone:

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

## 3) Configure Secrets (Required)

hbctl stores encrypted secrets at:

```text
~/.hbctl/secrets.enc
```

You populate that encrypted store using `hbctl login <backend>`.

### 3.1 MongoDB credentials

For local Docker Compose, the Mongo service is typically reachable from containers by service name,
so **use `mongodb` as the host** unless your compose files define a different service name.

```bash
hbctl login mongodb --user herringbone --password 'change-me' --host mongodb
```

Optional flags (if you need them):

- `--port 27017`
- `--database herringbone`
- `--auth-source admin`
- `--replica-set <name>`

### 3.2 JWT secret phrase

This is used by auth token minting/bootstrap logic.

```bash
hbctl login jwtsecret --secret 'your-jwt-secret-phrase'
```

### 3.3 Service keypair (recommended: generate)

hbctl supports generating and saving an RSA service keypair:

```bash
hbctl login servicekey --generate
```

(Optional) choose key size:

```bash
hbctl login servicekey --generate --bits 4096
```

---

## 4) Run hbctl from the Herringbone repo root

hbctl expects to find compose files like:

- `compose.mongo.yml`
- `compose.herringbone.auth.yml`
- `compose.*.yml` for other elements

So change into the Herringbone repos docker directory before starting anything:

```bash
cd ~/src/herringbone/herringbone/docker
```

---

## 5) Discover Units and Elements

List units (subsystems):

```bash
hbctl units
```

List elements (services):

```bash
hbctl elements
```

Useful filters:

```bash
hbctl elements --filter parser
hbctl elements --names
hbctl elements --wide
hbctl elements --json
```

---

## 6) Start the Stack

### Start everything

```bash
hbctl start --all
```

What this does (high level):

- Decrypts your `~/.hbctl/secrets.enc`
- Ensures MongoDB is running and bootstraps the app user if needed
- Starts `herringbone-auth`
- If token bootstrap is enabled, generates runtime secrets and service tokens into:
  - `./secrets/runtime/`
- Starts the remaining elements

### Start a single unit

```bash
hbctl start --unit detection
```

(Units must match what `hbctl units` prints.)

### Start a single element

```bash
hbctl start --element herringbone-auth
```

Receiver note (required flag):

```bash
hbctl start --element logingestion-receiver --type UDP
```

### Skip token creation/bootstrap (advanced)

If you want hbctl to **not** generate admin/service tokens:

```bash
hbctl start --all --no-token-create
```

---

## 7) Check Status

```bash
hbctl status
```

Scope status to a unit:

```bash
hbctl status --unit parser
```

JSON output:

```bash
hbctl status --json
```

---

## 8) View Logs

Logs supports:
- `--unit <name>`
- `--follow`
- `--tail <N>`
- and optional element names as positional args

Examples:

Follow logs for a unit:

```bash
hbctl logs --unit parser --follow
```

Tail logs for a specific element (positional):

```bash
hbctl logs herringbone-auth --tail 200
```

---

## 9) Stop / Restart

Stop the full stack:

```bash
hbctl stop
```

Stop one element:

```bash
hbctl stop --element herringbone-search
```

Restart one element:

```bash
hbctl restart --element parser-extractor
```

---

## Troubleshooting

### “failed to load MongoDB secret / JWT secret / service keys”
You haven’t run the corresponding `hbctl login ...` command yet, or you entered the wrong encryption passphrase.

### “error: --type required for receiver”
Start the receiver with a type:

```bash
hbctl start --element logingestion-receiver --type UDP
```

### Mongo is up but services can’t connect
Double-check the Mongo host you stored via:

```bash
hbctl login mongodb ...
```

For Compose networking, it usually needs to be `mongodb` (service name), not `localhost`.

---