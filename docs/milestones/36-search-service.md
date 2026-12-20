!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [CQRS search](../concepts/cqrs-search.md).

# M36 — search-service (OpenSearch CQRS)

## What it is

The storefront **search box** is not `GET /products?page=` with a Java `contains`. Mongo is the write model. Search is a **read model**: catalog publishes JSON, search-service writes OpenSearch, guests query OpenSearch.

```
POST/PUT catalog product
  Mongo save
  Kafka  catalog.catalog.product.changed.v1   JSON {id, name, sellerId, skus[]}
        │
        ▼  search-service
  PUT OpenSearch products/_doc/{id}?refresh=true
        │
GET /api/1.0/search?q=mug&sellerId=
  multi_match name+skus  +  terms facet on sellerId
```

`search-service` (port **8094**) has no Mongo. Gateway `/api/1.0/search` is public. Facet is seller counts on the **current hit set**, not the whole index.

**Ceiling:** catalog dual-writes Mongo then Kafka (no outbox — catalog is Mongo). OpenSearch `refresh=true` on every write so local demo search sees the name change; do not copy that to production. No DLT. In-memory index when `search.index.opensearch=false` (tests).

## Why we need it now

List-by-name is a catalog page. Guests type “mug” and expect relevance plus a seller facet. That is a different store and a different service.

## Alternatives and trade-off

- **`$text` on Mongo:** one database, weaker facets, couples browse load to writes.
- **Elasticsearch:** same API family; OpenSearch is Apache 2.0 and matches the AWS target.
- **Outbox in catalog:** right, extra Mongo collection; postponed until search is wrong once.

## Where it lives

- `services/search-service` — Kafka listener, OpenSearch HTTP adapter, port 8094
- Catalog — `ProductEvents` JSON after create/rename
- `compose.yaml` — `opensearch` 9200 (security plugin off)
- Gateway — `/api/1.0/search`
- CI job `search-service`

## Verify

```powershell
docker compose up -d opensearch kafka
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\search-service
.\mvnw.cmd test
cd ..\catalog-service
.\mvnw.cmd test
cd ..\gateway
.\mvnw.cmd test
```

`GET /api/1.0/search?q=mug` must return the product whose name or SKU contains mug, plus a `sellers` facet.

## Questions

1. Why is search a second service instead of a Mongo text index on catalog?
2. Why `refresh=true` here and why is that a ceiling?
3. Why JSON catalog events, not Avro like `order.placed`?
