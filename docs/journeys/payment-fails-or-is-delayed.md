# Payment fails, or is delayed

Read first: [What happens when Alice clicks Checkout](alice-clicks-checkout.md), [Saga orchestration](../concepts/saga-orchestration.md), [Saga tracking](../concepts/saga-tracking.md).

## Try this first

The storefront always asks for payment success. To see failure or delay, use `marketplace.http`.

1. Place an order with a new idempotency key and `X-Mock-Payment: FAILURE`.
2. You should get a failed order. Stock should come back. Mailpit should stay unchanged.
3. Place another order with `X-Mock-Payment: DELAY`.
4. The first response can still be `PENDING_PAYMENT`.
5. After about 2 seconds, fetch the order again. It should become `PAID` if the webhook arrived.

## The starting situation

Alice is logged in as a customer. Her cart holds one SKU. Order, inventory, payment, and shipping are running.

## The steps

1. Alice, or the `.http` file, sends checkout with a mock payment header.
2. Order-service reserves stock and saves the pending order, same as the happy path.
3. Payment-service returns `FAILED`, `PENDING`, or `SUCCEEDED`.
4. **Failure.** Order-service compensates: release stock, release voucher, order `FAILED`, saga `COMPENSATED`.
5. **Delay.** The order stays `PENDING_PAYMENT`. About 2 seconds later, payment-service sends the webhook. Order-service then follows the success path.
6. **Timeout.** If the webhook never arrives, the 10 second saga deadline fails the order and marks the saga `TIMED_OUT`.

Shipping can also fail after payment succeeded. That also compensates. The payment mock is not refunded in this project.

## Diagram

```mermaid
flowchart TD
  Charge[Charge payment] --> Result{Status?}
  Result -->|FAILED| Undo[Compensate]
  Result -->|PENDING| Wait[Wait for webhook or 10s]
  Result -->|SUCCEEDED| Ship[Ship]
  Wait -->|webhook| Ship
  Wait -->|deadline| Timeout[TIMED_OUT]
```

## What can go wrong

| Case | What the system does |
| --- | --- |
| Payment `FAILURE` | Stock released, order `FAILED`, no confirmation email |
| Payment call throws | Treated as failure, stock released |
| Payment `DELAY` | Pending until webhook or timeout |
| Payment-service restarts during `DELAY` | The `PENDING` row stays in Postgres. The 2 second task is gone. The saga timeout can fail the order |
| Shipping `FAILURE` after pay | Compensate after money was already captured in the mock |

<!--
Checked files:
- services/order-service OrderService
- services/payment-service PaymentService
- services/payment-service application.yml
- marketplace.http
- frontend/js/app.js checkoutPage
-->

Verified against ecommerce project commit `02b2009`.
