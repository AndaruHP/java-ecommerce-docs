# Carol moderates and reads payouts

Read first: [Bob becomes a seller](bob-becomes-a-seller.md), [The map](../big-picture/the-map.md).

## Try this first

If the shop is running:

1. Log in as `carol` / `carol`.
2. Open Admin.
3. You should see seller applications, a hide-product form, and payouts.
4. If a paid order exists, payouts should show a succeeded payment split.
5. Log in as Alice and open Admin. The page should say admin role required.

## The starting situation

Carol is logged in with the `admin` role. Admin-service is running. Identity, catalog, and payment must be running for the three admin jobs.

## The steps

1. Carol opens Admin. The browser calls admin-service through the gateway.
2. Admin-service lists pending seller applications from identity-service, using Carol's token.
3. Carol can approve or reject an application.
4. Carol can hide a product by id. Admin-service calls catalog hide with Carol's token. Public reads of that product then return not found.
5. Carol opens payouts. Admin-service asks payment-service for succeeded payments and sums gross, commission, and payout.

A successful mock payment uses a fake gross of `100000.00` IDR, with 10% commission.

## Diagram

```mermaid
sequenceDiagram
  participant Carol
  participant Admin
  participant Identity
  participant Catalog
  participant Payment
  Carol->>Admin: list applications
  Admin->>Identity: pending
  Carol->>Admin: hide product
  Admin->>Catalog: hide
  Carol->>Admin: payouts
  Admin->>Payment: succeeded payments
```

## What can go wrong

| Step | What goes wrong | What the system does |
| --- | --- | --- |
| Any admin call | Caller is not admin | `403` |
| Hide | Unknown product | Catalog error |
| Payouts | Payment restarted | In-memory payments are gone |

<!--
Checked files:
- frontend/js/app.js adminPage
- services/admin-service AdminController and AdminService
- services/payment-service PaymentController
-->

Verified against ecommerce project commit `98a8686`.
