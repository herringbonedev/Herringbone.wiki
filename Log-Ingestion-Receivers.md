# Log Ingestion Receivers

The Herringbone Log Ingestion Receiver is to create a simple endpoint that accepts any data in any format and insert it into a central MongoDB.

## Receiver Basics

The receiver comes with `modes` that you can change by setting the `RECEIVER_TYPE` environment variable when starting the receiver container image. Currently there are 3 modes to choose from: `HTTP`, `UDP`, and `TCP`

Without a MongoDB connection the receivers will still collect logs but send them no where for storage and further analysis. Set the following environment variables to ensure the receiver has a database connection to store what it receives.

```
MONGO_HOST="127.0.0.1"
MONGO_PORT="27017"
DB_NAME="herringbone"
COLLECTION_NAME="logs"
MONGO_REPLICA_SET # Optional
MONGO_USER=<secret>
MONGO_PASS=<secret>
```

## Where to Run The Receiver

Run the receiver anywhere is performs best. It does not need to run in the same cluster as the other Herringbone microservices. Run it in Kubernetes or a stand-alone docker container on a remote server. The only thing the receiver needs is to connect to the central MongoDB that the Herringbone instance uses. 

Note: If you are to run your receivers inside of a Kubernetes cluster it must be noted that the source addresses might be altered due to CNI configuration.

### UDP / TCP Receivers

This receiver mode will accept any message sent over the `TCP` or `UDP` protocol and store it in the MongoDB.

### HTTP receivers

This mode starts an API server that accepts a `data` argument at the `/receiver` route with the raw log data.

`<receiver_api>/receiver?data=<raw log>`

### Forwarders and Remote Receivers

You can start the receiver container up in `REMOTE` mode by using the `RECEIVER_TYPE=REMOTE` environment variable.

This will startup an HTTP endpoint `/logingestion/receiver/remote` that can accept messages in the forwarder format.

To start a forwarder you can start a receiver as normal with the `RECEIVER_TYPE=TCP, UDP, or HTTP` and include an extra environment variable `FORWARD_ROUTE=<route to your remote>/logingestion/receiver/remote`.

The receiver will accept messages like normal but know to pack the message in the forwarder format and ship it off to the remote.

The remote will preserve the source address of the origin message.

Some example cases for using a remote receiver:
- Running the Herringbone stack in Kubernetes but don't want to be locked into advanced CNI configurations to preserve source address.
- Guard remote receiver with database connection
- Setting up an edge network of receivers

# Log Ingestion Architecture Diagram

```mermaid
flowchart LR

subgraph SRC[Log Sources]
  APP[applications]
  HOST[servers]
  NET[network devices]
end

subgraph REC[Receiver Service]
  MODE[modes http udp tcp]
  STORE[store raw log]
  FWD[forward message]
end

subgraph REM[Remote Receiver]
  RAPI[remote http endpoint]
  RSTORE[store raw log]
end

subgraph DB[MongoDB]
  LOGS[(logs collection)]
end

APP --> REC
HOST --> REC
NET --> REC

MODE --> STORE
STORE --> LOGS

REC -->|optional forward| FWD
FWD --> RAPI
RAPI --> RSTORE
RSTORE --> LOGS
