# Deploying Herringbone with Portainer

This guide explains how to deploy Herringbone with Portainer while still using `hbctl` for the Herringbone-specific setup work such as generating secrets and service tokens.

## Overview

The recommended hybrid deployment model is:

```text
hbctl prepares Herringbone.
Portainer runs and manages Herringbone.
```

Use `hbctl` to generate the required secrets, tokens, and deployment artifacts. Then deploy the generated Compose stack in Portainer.

This gives you the best of both worlds:

```text
hbctl:
  - Initializes Herringbone
  - Generates runtime secrets
  - Generates service tokens
  - Prepares deployment files

Portainer:
  - Deploys the stack
  - Manages containers
  - Shows logs
  - Restarts services
  - Manages volumes and networks
```

## What hbctl start Does

The current `hbctl start` command supports:

```bash
hbctl start --all
hbctl start --unit <unit>
hbctl start --element <element>
hbctl start --type udp
hbctl start --no-token-create
```

Internally, the command accepts these options and passes them into `local.Start(...)`:

```text
Project
Element
Unit
All
RecvType
NoTokenCreate
```

In Portainer, these concepts map to Compose stacks, services, environment variables, and optional bootstrap behavior.

## Portainer Mapping

| hbctl option | Portainer equivalent |
|---|---|
| `--all` | Deploy the full Herringbone stack |
| `--unit parser` | Deploy or manage a parser stack |
| `--element herringbone-search` | Start, stop, or restart an individual service |
| `--type udp` | Set `RECEIVER_TYPE=UDP` |
| `--type tcp` | Set `RECEIVER_TYPE=TCP` |
| `--type http` | Set `RECEIVER_TYPE=HTTP` |
| `--type remote` | Set `RECEIVER_TYPE=REMOTE` |
| `--no-token-create` | Skip bootstrap/token creation and use pre-generated tokens |

## Recommended Deployment Flow

Use this flow for the current alpha deployment.

```text
1. Prepare the host directory
2. Generate secrets and service tokens with hbctl
3. Create the Docker network
4. Deploy the merged Compose file in Portainer
5. Manage the running containers from Portainer
```

## Step 1: Prepare the Host Directory

On the Docker host where Portainer is running:

```bash
sudo mkdir -p /opt/herringbone
sudo mkdir -p /opt/herringbone/secrets/runtime
```

Copy the following files into `/opt/herringbone`:

```text
herringbone-portainer-alpha-0.4.0.yml
init-mongo.js
nginx.conf
```

The directory should look like this:

```text
/opt/herringbone/
  herringbone-portainer-alpha-0.4.0.yml
  init-mongo.js
  nginx.conf
  secrets/
    runtime/
```

## Step 2: Generate Secrets and Service Tokens

Run `hbctl` on the Docker host.

```bash
hbctl init
hbctl secrets generate
hbctl tokens generate
```

The important requirement is that runtime secrets and service tokens exist under:

```text
/opt/herringbone/secrets/runtime/
```

Expected files include:

```text
jwt_secret
service_jwt_private_key
service_jwt_public_key
bootstrap_token
detectionengine_detector_service_token
detectionengine_matcher_service_token
detectionengine_ruleset_service_token
incidents_correlator_service_token
incidents_incidentset_service_token
incidents_orchestrator_service_token
parser_cardset_service_token
parser_enrichment_service_token
```

These files replace the token creation work that `hbctl start` normally performs.

## Step 3: Create the Docker Network

Create the Herringbone Docker network:

```bash
docker network create herringbone_net
```

If the network already exists, Docker will report that it already exists. That is fine.

To verify:

```bash
docker network ls | grep herringbone_net
```

## Step 4: Deploy the Stack in Portainer

In Portainer:

```text
Stacks → Add stack
```

Use this stack name:

```text
herringbone
```

Paste or upload the merged Compose file:

```text
herringbone-portainer-alpha-0.4.0.yml
```

This merged Compose file is the Portainer equivalent of:

```bash
hbctl start --all --type udp
```

## Step 5: Add Stack Environment Variables

Add these environment variables in the Portainer stack editor:

```env
HB_HOME=/opt/herringbone

MONGO_ROOT_PASS=change-this-root-password
MONGO_HOST=mongodb
MONGO_PORT=27017
MONGO_USER=admin
MONGO_PASS=change-this-app-password
DB_NAME=herringbone
AUTH_DB=admin

RECEIVER_TYPE=UDP
CONTEXT_ID=default
RECEIVER_QUEUE=50000
RECEIVER_WORKERS=4
RECEIVER_BATCH_SIZE=500
RECEIVER_BATCH_FLUSH_MS=250
UDP_BUFFER=8192
UDP_SOCKET_RCVBUF=16777216
BATCH_DIRECT_MONGO=true
```

## Receiver Type Options

To run the UDP receiver:

```env
RECEIVER_TYPE=UDP
```

To run the TCP receiver:

```env
RECEIVER_TYPE=TCP
```

To run the HTTP receiver:

```env
RECEIVER_TYPE=HTTP
```

To run the remote receiver:

```env
RECEIVER_TYPE=REMOTE
```

If using remote mode, also configure the remote forwarding URL if required by the receiver:

```env
REMOTE_URL=http://proxy:9000/logingestion/remote
```

## Step 6: Deploy the Stack

Click:

```text
Deploy the stack
```

Portainer will create the containers, attach them to the network, mount the volumes and secrets, and start the services.

## Step 7: Verify the Deployment

In Portainer, check:

```text
Containers
Logs
Networks
Volumes
```

At minimum, verify that these services are running:

```text
mongodb
herringbone-auth
herringbone-logs
herringbone-search
parser-cardset
parser-extractor
parser-enrichment
detectionengine-matcher
detectionengine-ruleset
detectionengine-detector
incidents-incidentset
incidents-correlator
incidents-orchestrator
operations-center
proxy
logingestion-receiver
```

## Step 8: Test Log Ingestion

For UDP:

```bash
echo "test herringbone log from portainer" | nc -u -w1 localhost 7004
```

For TCP:

```bash
echo "test herringbone log from portainer" | nc -w1 localhost 7004
```

Then check the receiver logs in Portainer.

## Important Portainer Difference

The current Herringbone Docker bundle is split into multiple Compose fragments, such as:

```text
compose.mongo.yml
compose.herringbone.auth.yml
compose.herringbone.logs.yml
compose.herringbone.search.yml
compose.parser.cardset.yml
compose.parser.extractor.yml
compose.parser.enrichment.yml
compose.detectionengine.matcher.yml
compose.detectionengine.ruleset.yml
compose.detectionengine.detector.yml
compose.incidents.incidentset.yml
compose.incidents.correlator.yml
compose.incidents.orchestrator.yml
compose.operations.center.yml
compose.proxy.yml
compose.logingestion.receiver.yml
```

That works well for `hbctl` because it can start selected fragments for `--all`, `--unit`, or `--element`.

Portainer works best with a single merged stack file.

## Secret Name Issue

Several existing Compose fragments use the same secret name:

```text
service_token
```

Each fragment points that secret name to a different token file.

That is acceptable when Compose fragments are started separately, but it causes problems in a single merged Portainer stack.

The merged Portainer Compose file should use unique secret source names, while keeping the in-container target path as:

```text
/run/secrets/service_token
```

Example:

```yaml
secrets:
  - source: detectionengine_detector_service_token
    target: service_token
```

This allows each service to keep reading:

```text
/run/secrets/service_token
```

while Portainer sees unique secret definitions.

## Best Practice for Current Alpha

Use this workflow:

```bash
hbctl init
hbctl secrets generate
hbctl tokens generate
```

Then deploy the merged Compose file in Portainer.

After deployment, use Portainer for:

```text
Viewing logs
Restarting services
Inspecting containers
Checking health
Managing volumes
Managing networks
```

Avoid editing the same deployment from both `hbctl` and Portainer at the same time.

## Source of Truth Rule

Choose one source of truth.

### If hbctl is the source of truth

Use Portainer only for:

```text
Logs
Restarts
Visibility
Troubleshooting
```

Do not manually edit the Portainer stack.

### If Portainer is the source of truth

Use `hbctl` only for:

```text
Generating secrets
Generating service tokens
Rendering Compose files
Preparing deployment bundles
```

Then let Portainer own the running stack.

## Recommended Future hbctl Command

A future Portainer-friendly command should be added to `hbctl`:

```bash
hbctl compose render --target portainer --all --type udp
```

It should output:

```text
docker-compose.portainer.yml
.env
README-portainer.md
```

The generated Compose file should:

```text
Use one merged stack
Use unique secret source names
Preserve expected in-container secret paths
Support RECEIVER_TYPE through environment variables
Support full-stack deployment
Avoid requiring manual Compose fragment merging
```

## Simple Summary

Use `hbctl` to prepare Herringbone.

Use Portainer to run Herringbone.

The practical workflow is:

```bash
hbctl init
hbctl secrets generate
hbctl tokens generate
```

Then in Portainer:

```text
Stacks → Add stack → herringbone → deploy merged Compose file
```

This mimics:

```bash
hbctl start --all --type udp
```

while allowing Portainer to manage the running deployment.