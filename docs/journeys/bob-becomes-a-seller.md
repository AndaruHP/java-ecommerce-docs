# Bob becomes a seller

Read first: [Authentication and authorization](../concepts/authentication-and-authorization.md).

## Try this first

If the shop is running:

1. Log in as `bob` / `bob`. You should already see **Seller**. Bob is seeded as a seller in Keycloak.
2. Log in as Alice, open Account, and apply as a seller if you want to see the application path.
3. Log in as `carol` / `carol`, open Admin, and approve or reject a pending application.

Approving writes `APPROVED` on the profile. It does not add the Keycloak `seller` role.

## The starting situation

Bob already has the `seller` role in the local realm. A brand-new account can still use the application form. Carol is the admin who reviews applications.

## The steps

1. A logged-in user opens Account and applies as a seller.
2. The browser calls identity-service through the gateway: `POST /api/1.0/me/seller-application`.
3. Identity stores the application as `PENDING`.
4. Carol opens Admin. Admin-service asks identity for pending applications, using Carol's token.
5. Carol approves or rejects. Admin-service forwards that call to identity-service.
6. Identity updates the profile. It does not call the Keycloak Admin API.

## Diagram

```mermaid
sequenceDiagram
  participant Alice
  participant Gateway
  participant Identity
  participant Carol
  participant Admin
  Alice->>Gateway: apply as seller
  Gateway->>Identity: PENDING
  Carol->>Admin: approve
  Admin->>Identity: APPROVED
```

## What can go wrong

| Step | What goes wrong | What the system does |
| --- | --- | --- |
| Apply | Already pending or approved | `409` |
| Admin list | Caller is not admin | `403` |
| Approve | Unknown application id | `404` |

<!--
Checked files:
- frontend/js/app.js
- services/identity-service seller application flow
- services/admin-service AdminService
- deploy/keycloak/marketplace-realm.json
-->

Verified against ecommerce project commit `98a8686`.
