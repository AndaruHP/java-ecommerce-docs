!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Load tests with k6](../operations/load-tests-k6.md).

# M40 — k6 scenarios (browse, checkout, flash sale)

## What it is

M10 proved two threads can fight over `version`. That is not a **load profile**. k6 drives the gateway the way a crowd would.

Three scripts under `load/k6/`:

| Script | Question | Shape |
| --- | --- | --- |
| `browse.js` | Can guests read catalog/search/reco? | 5 VUs, 30s, mostly GET |
| `checkout.js` | Can alice add-to-cart and place? | 2 arrivals/s, JWT + `Idempotency-Key` |
| `flash-sale.js` | What happens when 20 callers reserve 5 mugs? | shared 20 iterations vs stock 5 |

Flash sale seeds `PUT /stock/MUG-RED` as bob (`available: 5`) then storms `POST .../reserve` with the order-service client-credentials token. Expect a mix of **200** and **409** (insufficient stock or optimistic lock). That is the success criterion, not “all 200.”

k6 is **not** in Compose. Run it on the host against gateway **8080**. CI only checks the scripts still mention the right paths (no live shop in GitHub).

**Ceiling:** no k6 cloud, no ramp to 10k VUs, no Testcontainers k6. Checkout will 409 once stock is gone — that is data, not a script bug.

## Why we need it now

Rate limiting (M39) and dashboards (M41) need traffic. A flash sale is the honest test of optimistic locking (M10) at the HTTP edge.

## Alternatives and trade-off

- **JMeter GUI:** fine, not a file you review in git as easily.
- **Gatling Java:** same JVM, heavier for three scripts.
- **curl in a loop:** no percentiles, no VU scheduler.
- **Hit inventory on 8081:** skips the gateway bucket. The crowd comes through 8080.

## Where it lives

- `load/k6/config.js` — `BASE_URL`, Keycloak tokens
- `load/k6/browse.js`, `checkout.js`, `flash-sale.js`
- `K6ScriptsTest` in gateway (path assertions)

## Verify

Install [k6](https://k6.io/docs/get-started/installation/). Gateway, Keycloak, catalog, inventory, cart, order, search, recommendation running.

```powershell
k6 run load\k6\browse.js
k6 run load\k6\checkout.js
k6 run load\k6\flash-sale.js
```

Flash sale: `flash_reserved` around 5, `flash_rejected` the rest. Gateway tests:

```powershell
cd services\gateway
.\mvnw.cmd test
```

## Questions

1. Why is a wall of 409 on flash sale a **pass**, not a fail?
2. Why seed stock in `setup()` instead of hoping Mongo/Postgres already has 5?
3. Why go through the gateway instead of inventory:8081?
