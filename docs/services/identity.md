# Identity service

Read first: [Authentication and authorization](../concepts/authentication-and-authorization.md), [Databases per service](../concepts/databases-per-service.md).

Identity-service owns shop profiles, addresses, and seller applications. Keycloak still owns passwords and roles.

Port 8084. Postgres database `identity`. Virtual threads and Hikari pool 10.

## Internal flow

The first `GET /me` get-or-creates a profile keyed by JWT `sub`, and stores `preferred_username` as the display name. A seller application sets status `PENDING`. Admin approve or reject changes that status in Postgres only. Approve does not call the Keycloak Admin API, so the token still lacks `seller` until the realm itself grants it.

## HTTP API

- `GET /api/1.0/me`, `PUT /api/1.0/me`: any logged-in user
- `POST /api/1.0/me/addresses`: any logged-in user
- `POST /api/1.0/me/seller-application`: any logged-in user
- `GET /api/1.0/seller-applications`: admin
- `POST /api/1.0/seller-applications/{id}/approve` and `/reject`: admin

## Events

None.

## Outbound calls

None.

## Important code

```java
@GetMapping
ProfileResponse me(@AuthenticationPrincipal Jwt jwt) {
	return ProfileResponse.from(identities.me(jwt.getSubject(), jwt.getClaimAsString("preferred_username")));
}
```

The profile key is `sub`. The display name is a claim, not the ownership key.

## Related concepts

[Authentication and authorization](../concepts/authentication-and-authorization.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/identity-service/src/main/java/com/andaru/ecommerce/identity/adapter/in/web/MeController.java
- services/identity-service/src/main/java/com/andaru/ecommerce/identity/domain/Profile.java
- services/identity-service/src/main/resources/application.yml
-->
