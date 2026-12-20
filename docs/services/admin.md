# Admin service

Read first: [Authentication and authorization](../concepts/authentication-and-authorization.md), [API gateway](../concepts/api-gateway.md).

Admin-service is the admin back-office API. It has no database. It forwards the admin token to identity, catalog, and payment.

Port 8096.

## Internal flow

List applications asks identity. Approve and reject ask identity. Hide asks catalog. Payouts ask payment for succeeded payments and sum gross, commission, and payout.

The outbound calls send `Authorization: Bearer` with the same admin token the browser sent. Admin-service does not use client credentials.

## HTTP API

All require `admin`:

- `GET /api/1.0/admin/seller-applications`
- `POST /api/1.0/admin/seller-applications/{id}/approve`
- `POST /api/1.0/admin/seller-applications/{id}/reject`
- `POST /api/1.0/admin/products/{id}/hide`
- `GET /api/1.0/admin/payouts`

## Events

None.

## Outbound calls

Identity 8084, catalog 8083, payment 8087, all with the admin user token.

## Important code

```java
public List<PayoutLine> succeeded(String accessToken) {
	var body = http.get()
			.uri("/api/1.0/payments")
			.header(HttpHeaders.AUTHORIZATION, "Bearer " + accessToken)
			.retrieve()
			.body(PaymentView[].class);
```

Payment rows live in Postgres and use a fake gross, so payouts survive a payment-service restart. The amounts are still the mock ledger, not the cart price.

## Related concepts

[Authentication and authorization](../concepts/authentication-and-authorization.md), [API gateway](../concepts/api-gateway.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/admin-service/src/main/java/com/andaru/ecommerce/admin/adapter/in/web/AdminController.java
- services/admin-service/src/main/java/com/andaru/ecommerce/admin/adapter/out/http/RestPaymentLedger.java
- services/admin-service/src/main/java/com/andaru/ecommerce/admin/application/AdminService.java
-->
