!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Carol moderates and reads payouts](../journeys/carol-moderates-and-reads-payouts.md).

# M38 — admin-service

## What it is

Admin work was already split: identity owns seller approval, catalog owns products, payment owns the ledger. The back-office still wants **one URL**. `admin-service` (port **8096**) is a BFF with no database. It forwards the admin JWT and aggregates.

```
GET  /api/1.0/admin/seller-applications          → identity GET /seller-applications
POST /api/1.0/admin/seller-applications/{id}/approve|reject
POST /api/1.0/admin/products/{id}/hide           → catalog POST /products/{id}/hide
GET  /api/1.0/admin/payouts                      → payment GET /payments  (SUCCEEDED only)
                                                 sums gross / commission / payout
```

Hide is the moderation write: Mongo `hidden=true`, Redis keys deleted, `product.changed` with `hidden=true` so search drops the document. Public GET of a hidden product is **404** (same as missing). Identity seller APIs stay; `/admin/*` is the storefront-admin path.

**Ceiling:** no un-hide. No Keycloak role change on approve (still a profile flag). Payout report is in-memory payment rows. Search can lag if Kafka is down (catalog dual-write).

## Why we need it now

Guests can search. Sellers can list. Checkout pays. The missing actor is the person who says “this shop is real” and “this listing is gone” and “how much did we keep.”

## Alternatives and trade-off

- **Gateway-only to identity/catalog/payment:** fewer services, three CORS paths, no payout sum.
- **Copy seller approval into admin-service:** two sources of truth.
- **Soft-delete in Mongo only:** search would still show the mug.

## Where it lives

- `services/admin-service` — RestClient BFF, port 8096
- Catalog — `Product.hide`, public GET 404, event `hidden`
- Payment — `GET /api/1.0/payments` ROLE_admin|service
- Search — skip `hidden` documents
- Gateway — `/api/1.0/admin/**`
- CI job `admin-service`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\admin-service
.\mvnw.cmd test
cd ..\catalog-service
.\mvnw.cmd test
cd ..\payment-service
.\mvnw.cmd test
```

Two SUCCESS charges must sum to `totalPayout=180000.00` on `/admin/payouts`. Hide then GET product must be 404.

## Questions

1. Why a BFF instead of teaching the frontend three base URLs?
2. Why 404 on a hidden product instead of 410 Gone?
3. Why does approve-seller not add a Keycloak role?
