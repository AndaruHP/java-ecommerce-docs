# Troubleshooting

Read first: [Run the shop locally](run-locally.md).

These are real local problems that show up around this shop. Start with the symptom.

## The storefront does not open

Check that the gateway is running on port 8080. Catalog can be up while the front door is down.

## Login still shows an old realm

Keycloak imports the realm only into an empty data directory. Recreate the container:

```powershell
docker compose up -d --force-recreate keycloak
```

Wait until [http://localhost:8180](http://localhost:8180) opens.

## REST Client sends an empty Bearer token

Send the login requests first. Use the `$` JSONPath from the file comments. Tokens expire after about 5 minutes.

## A SQL service cannot find its database

Postgres init SQL runs only on an empty volume. If `inventory_pg` already existed from an older run, Compose will not create the newer databases. That includes `identity`, `payments`, `shipping`, `promotions`, `notifications`, and `reviews`.

Create the missing user and database by hand, matching `deploy/postgres/init.sql`. For example:

```powershell
docker compose exec postgres psql -U inventory -d inventory -c "CREATE USER payments WITH PASSWORD 'payments';"
docker compose exec postgres psql -U inventory -d inventory -c "CREATE DATABASE payments OWNER payments;"
```

Repeat that pattern for the other missing names. Recreating the volume also works, and it deletes the old Postgres data.

## Confirmation email never arrives

The order can be `PAID` while Kafka or Debezium is down. Check Kafka, Connect, notification-service, and Mailpit. If the connector is missing, recreate `connect-init`.

## Checkout fails after a code change around HTTP clients

Cart and admin need the RestClient starter. Order-service's cart client must not use the shared builder that attaches the machine token. If cart calls start sending the service token, that is the bug to look for.

## The laptop runs out of memory

Start a slice from the run-locally page. Leave OpenSearch, Grafana, and the full checkout set off until you need them. Do not raise the Hikari pool from 10 to a huge number.

## What to remember

- Gateway down means the storefront is down.
- Keycloak re-import needs a recreate.
- Empty REST tokens usually mean login was skipped or expired.
- Email lag is often Kafka or Debezium, not a failed payment.

<!--
Checked files:
- marketplace.http
- compose.yaml
- deploy/postgres/init.sql
- docs/learning notes for Keycloak recreate, identity DB, connect-init
- services/order-service RestCartClient
-->

Verified against ecommerce project commit `02b2009`.
