!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Bob becomes a seller](../journeys/bob-becomes-a-seller.md).

# M16 — identity-service

## What it is

Keycloak stores **who can log in** (username, password, realm roles). The shop also needs **profile data**: display name, shipping addresses, and a seller application that an admin can approve.

That lives in a new hexagon, `identity-service`, on port **8084**. Postgres already runs for inventory; this milestone adds a second database `identity` on the same server (different user, different catalog). Credentials stay in Keycloak. `profiles.keycloak_subject` is the JWT `sub`.

```
  HTTP  -->  MeController / SellerApplicationAdminController
             (inbound adapter)  -->  IdentityService  -->  ProfileRepository (port)
                                                            ^
                                                            |
                                              JpaProfileRepository
```

`GET /api/1.0/me` **get-or-creates** a `Profile` from the token. `POST /me/seller-application` sets status `PENDING`. Admin `POST /seller-applications/{id}/approve` (or `reject`) is `@PreAuthorize("hasRole('admin')")`.

**Ceiling:** approve writes `APPROVED` in our table. It does **not** call the Keycloak Admin API to grant `ROLE_seller`. Bob is still a seller because the realm JSON seeded him that way. Ownership of catalog products is **M17**.

Gateway routes `/me` and `/seller-applications` to 8084 and JWT-checks those paths (same matcher idea as orders/stock).

## Why we need it now

A JWT `sub` is not a shipping address. Catalog `sellerId` (next) needs a stable shop profile, not a Keycloak GUI click. Seller onboarding is a domain workflow (`PENDING` / `APPROVED` / `REJECTED`), which does not belong in the IdP.

## Alternatives and trade-off

- **Keycloak user attributes for address:** possible, but then inventory/order/catalog would speak Keycloak’s admin API for shop data, and we could not Flyway it.
- **New Postgres container:** extra port and volume for one more database. Same server, two databases, is enough.
- **Approve assigns `ROLE_seller` now:** needs a confidential admin client and Keycloak Admin API. That is a later slice, not this hexagon.
- **One table, no seller_applications:** a status column on `profiles` is smaller, but an application has its own id that admin URLs need.

`docker-entrypoint-initdb.d` runs **only on an empty volume**. If `inventory_pg` already exists from M8, Compose will not create the `identity` user/database. Create them once (see Verify).

## Where it lives

- `services/identity-service` — hexagon, Flyway `V1__identity_tables.sql`, port 8084
- `deploy/postgres/init.sql` — `CREATE USER/DATABASE identity` on first Postgres start
- `compose.yaml` — mounts that init script
- Gateway `identity.uri` + route id `identity` + securityMatcher `/me` and `/seller-applications`
- CI job `identity-service`

Unchanged: Keycloak realm, catalog/inventory/order domain.

## Verify

```powershell
docker compose up -d
```

If Postgres was created before this milestone:

```powershell
docker compose exec postgres psql -U inventory -d postgres -c "CREATE USER identity WITH PASSWORD 'identity';"
docker compose exec postgres psql -U inventory -d postgres -c "CREATE DATABASE identity OWNER identity;"
```

Ignore errors if they already exist. Then:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\identity-service
.\mvnw.cmd test
```

Repeat for `services\gateway` (new route + 401 on `/me`).

With Keycloak + gateway + identity-service running, alice’s token:

```powershell
curl.exe -s -H "Authorization: Bearer <alice-token>" http://localhost:8080/api/1.0/me
```

`POST /api/1.0/me/seller-application` as alice, then `GET /api/1.0/seller-applications` as carol, then `POST .../approve`. After approve, alice’s JWT is still `ROLE_customer` until M17.

## Questions

1. Why is `keycloak_subject` on `profiles` instead of storing passwords in Postgres?
2. Why does `GET /me` create a row if none exists?
3. Why does approve not change alice’s Keycloak roles?
