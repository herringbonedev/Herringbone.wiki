# Log Ingestion Receivers

The Herringbone Log Ingestion Receiver is to create a simple endpoint that accepts any data in any format and insert it into a central MongoDB.

## Receiver basics

The receiver comes with `modes` that you can change by setting the `RECEIVER_TYPE` environment variable when starting the receiver container image. Currently there are 3 modes to choose from: `HTTP`, `UDP`, and `TCP`