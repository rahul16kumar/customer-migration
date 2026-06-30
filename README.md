# customer-migration

A MuleSoft Mule 4 app that migrates active customer records from a legacy MySQL database to a target system via a bulk HTTP upsert API. Failed records are routed to an Anypoint MQ Dead Letter Queue (DLQ).

## What It Does

1. **Trigger** — HTTP `POST /migrate` (port `8082`) starts the job
2. **Source** — Streams `SELECT * FROM legacy_customers WHERE account_status = 'ACTIVE'` from MySQL
3. **Batch Job** (`blockSize=200`, `maxConcurrency=5`, `maxFailedRecords=-1`):
   - **Step 1 – transform-step**: DataWeave maps `id→customerId`, `upper(name)→customerName`, `region default "UNKNOWN"`
   - **Step 2 – bulk-upload-step**: Aggregates 50 records → `POST /v1/bulk-upsert` (HTTPS)
   - **Step 3 – dlq-routing-step**: Catches all failures → publishes structured envelope to `customer-migration-dlq` (Anypoint MQ)
4. **On Complete** — Logs `Total | Successful | Failed` counts

## Configuration

Edit `src/main/resources/config.properties` before running:

```properties
http.host=0.0.0.0
http.port=8082

db.url=jdbc:mysql://localhost:3306/legacy_db
db.user=<your-db-user>
db.password=<your-db-password>
db.driver=com.mysql.cj.jdbc.Driver

bulk.upsert.host=<target-api-host>
bulk.upsert.port=443
bulk.upsert.basePath=/

amq.url=https://mq-us-east-1.anypoint.mulesoft.com/api/v1
amq.clientId=<your-client-id>
amq.clientSecret=<your-client-secret>
```

## Run

```bash
# Build
mvn clean package

# Trigger migration (app running on port 8082)
curl -X POST http://localhost:8082/migrate
```

## Tech Stack

| Item | Value |
|---|---|
| Mule Runtime | 4.4.0+ |
| Java | 17 |
| HTTP Connector | 1.10.4 |
| DB Connector | 1.14.10 |
| Anypoint MQ Connector | 4.0.8 |