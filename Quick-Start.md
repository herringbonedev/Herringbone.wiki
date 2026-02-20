# Herringbone Quickstart (Local, hbctl)

This guide gets a local Herringbone stack running using **hbctl**.

All repositories use proper GitHub Releases and tags. The current
release is:

alpha-0.1.0

Make sure the Herringbone release and the hbctl binary are on the same
version.

Download hbctl from: https://github.com/herringbonedev/hbctl/releases

Download Herringbone from:
https://github.com/herringbonedev/Herringbone/releases

hbctl must be executed from inside the extracted Herringbone directory
(the one that contains the docker compose files).

## Prerequisites

-   Docker (Docker Compose v2)
-   Git
-   Linux or macOS (WSL2 works on Windows)

Go is not required if you download the prebuilt hbctl binary.

## 1) Download hbctl

Go to:

https://github.com/herringbonedev/hbctl/releases

Download the binary for your platform from the alpha-0.1.0 release.

Example for Linux:

``` bash
chmod +x hbctl
sudo mv hbctl /usr/local/bin/
```

Verify:

``` bash
hbctl version
```

The version should match alpha-0.1.0.

## 2) Download Herringbone

Go to:

https://github.com/herringbonedev/Herringbone/releases

Download the alpha-0.1.0 archive for your platform.

Extract it into a directory of your choice:

``` bash
mkdir -p ~/src/herringbone
cd ~/src/herringbone

tar -xzf Herringbone-alpha-0.1.0.tar.gz
cd Herringbone-alpha-0.1.0
```

You should now see a `docker/` directory inside this folder.

All hbctl commands must be run from inside the Herringbone directory.

## 3) Configure Secrets (Required)

hbctl stores encrypted secrets at:

\~/.hbctl/secrets.enc

Populate the encrypted store using hbctl login.

### 3.1 MongoDB credentials

For local Docker Compose, Mongo is reachable by service name from
containers. Use `mongodb` as the host unless your compose files define
something else.

``` bash
hbctl login mongodb   --user herringbone   --password 'change-me'   --host mongodb
```

Optional flags:

-   --port 27017
-   --database herringbone
-   --auth-source admin
-   --replica-set `<name>`{=html}

### 3.2 JWT secret phrase

``` bash
hbctl login jwtsecret --secret 'your-jwt-secret-phrase'
```

### 3.3 Service keypair

Recommended: generate a new RSA keypair.

``` bash
hbctl login servicekey --generate
```

Optional:

``` bash
hbctl login servicekey --generate --bits 4096
```

## 4) Change Into the Docker Directory

hbctl shells out to Docker Compose using the compose files inside the
Herringbone release.

``` bash
cd docker
```

You should see files like:

-   compose.mongo.yml
-   compose.herringbone.auth.yml
-   compose.\*.yml

All hbctl commands should be run from this directory.

## 5) Discover Units and Elements

List units:

``` bash
hbctl units
```

List elements:

``` bash
hbctl elements
```

Useful filters:

``` bash
hbctl elements --filter parser
hbctl elements --names
hbctl elements --wide
hbctl elements --json
```

## 6) Start the Stack

Start everything:

``` bash
hbctl start --all
```

High level behavior:

-   Decrypts \~/.hbctl/secrets.enc
-   Ensures MongoDB is running
-   Bootstraps the Mongo application user if needed
-   Starts herringbone-auth
-   Generates runtime tokens into:

./secrets/runtime/

-   Starts the remaining elements

Start a single unit:

``` bash
hbctl start --unit detection
```

Start a single element:

``` bash
hbctl start --element herringbone-auth
```

Receiver requires a type:

``` bash
hbctl start --element logingestion-receiver --type UDP
```

Skip token bootstrap (advanced):

``` bash
hbctl start --all --no-token-create
```

## 7) Check Status

``` bash
hbctl status
```

Scoped:

``` bash
hbctl status --unit parser
```

JSON output:

``` bash
hbctl status --json
```

## 8) View Logs

Follow logs for a unit:

``` bash
hbctl logs --unit parser --follow
```

Tail logs for a specific element:

``` bash
hbctl logs herringbone-auth --tail 200
```

## 9) Stop / Restart

Stop full stack:

``` bash
hbctl stop
```

Stop one element:

``` bash
hbctl stop --element herringbone-search
```

Restart one element:

``` bash
hbctl restart --element parser-extractor
```

## Troubleshooting

failed to load MongoDB secret / JWT secret / service keys You have not
run the corresponding hbctl login command, or you entered the wrong
encryption passphrase.

error: --type required for receiver

``` bash
hbctl start --element logingestion-receiver --type UDP
```

Mongo is running but services cannot connect

Verify the Mongo host stored via:

``` bash
hbctl login mongodb ...
```

For Docker Compose networking, it usually must be `mongodb` and not
`localhost`.