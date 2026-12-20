!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Payment service](../services/payment.md).

# M34 — payment ledger

## What it is

Money finally **splits**. A successful charge is not one blob: the marketplace keeps a commission, the seller is owed a payout. Order still has no price, so payment uses a fake gross of **100000.00 IDR**.

```
SUCCEEDED
  gross      100000.00 IDR   (fake unit total)
  commission  10000.00 IDR   (10%, RoundingMode.HALF_EVEN)
  payout      90000.00 IDR   (gross − commission)

FAILED / PENDING → no ledger
```

`Money.percent(10)` is the business split. `Money.allocate(n)` is the remainder-on-first-shares helper from M1’s ceiling — used when an amount cannot divide evenly into n parts (see `MoneyTest`).

GET/POST `/api/1.0/payments` now include `gross`, `commission`, `payout` (`{amount, currency}`) when present.

**Ceiling:** fake gross, not catalog price × qty. No refund of M30 shipping failure. In-memory still. 10% hardcoded.

## Why we need it now

Payment already captured. Shipping already booked. The missing money story is “who keeps how much.” Stage G checkout is complete once commission exists.

## Alternatives and trade-off

- **Price from catalog:** extra hop, order still has no Money. Fake unit is honest about that gap.
- **Equal allocate(10) as commission:** same as 10% only when the amount divides evenly. Percent + HALF_EVEN is the fee rule; allocate is for splitting remainder pennies.

## Where it lives

- `services/payment-service` — `Money.percent` / `allocate` / `minus`, ledger on SUCCEEDED
- No new port, compose image, or gateway route

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\payment-service
.\mvnw.cmd test
```

A SUCCESS charge body must show `commission.amount=10000.00` and `payout.amount=90000.00`. FAILURE must omit them.

## Questions

1. Why HALF_EVEN instead of always rounding the marketplace up?
2. Why is allocate a different operation from percent?
3. Why a fake 100000 IDR instead of catalog’s mug price?
