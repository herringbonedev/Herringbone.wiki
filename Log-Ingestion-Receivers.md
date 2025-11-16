# Log Ingestion Receivers

The Herringbone Log Ingestion Receiver is to create a simple endpoint that accepts any data in any format and insert it into a central MongoDB.

## Receiver basics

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