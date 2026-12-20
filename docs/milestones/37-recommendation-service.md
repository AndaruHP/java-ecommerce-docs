!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Recommendation service](../services/recommendation.md).

# M37 — recommendation-service

## What it is

Search answers “what matches this string.” Recommendations answer “what else?” from **completed orders**, not from page views (those events do not exist yet).

`recommendation-service` (port **8095**) listens to `order.order.confirmed.v1` and keeps three rule-based lists:

```
confirmed {sku, buyerId}
  trending        ZINCRBY reco:trending sku
  bought-together last sku per buyer → pair both directions
  similar         SKUs that share the family prefix (MUG-RED → MUG)
```

```
GET /api/1.0/recommendations/trending
GET /api/1.0/recommendations/bought-together?sku=MUG-RED
GET /api/1.0/recommendations/similar?sku=MUG-RED
```

Gateway public. Redis is the store (same instance as cart). One order is still one SKU, so “bought together” is **sequential purchases by the same buyer**, not two lines on one receipt.

**Ceiling:** last-sku-per-buyer is in-memory (restart forgets the next pair). No OpenSearch more-like-this. No view events. Tests use an in-memory map (`recommendation.store.redis=false`).

## Why we need it now

The catalog can be searched. The next shop question is “people who bought this also bought… / trending / other colours of the mug.” That is order data, not catalog text.

## Alternatives and trade-off

- **OpenSearch more-like-this:** needs the search index and a hop; family prefix is honest while SKUs look like `MUG-RED`.
- **Co-occurrence in one cart:** checkout is still one SKU (M25/M26). Sequential buyer pairing is the data we actually have.
- **View events for trending:** no `product.viewed` topic yet; sales count is the proxy.

## Where it lives

- `services/recommendation-service` — Kafka + Redis, port 8095
- Gateway — `/api/1.0/recommendations`
- CI job `recommendation-service`

## Verify

```powershell
docker compose up -d redis kafka
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\recommendation-service
.\mvnw.cmd test
```

Two confirms of `MUG-RED` then one `TEA-TIN` must list mug first on trending. The same buyer buying mug then tea must appear on bought-together both ways.

## Questions

1. Why is bought-together sequential per buyer instead of items in one order?
2. Why a SKU prefix for similar instead of OpenSearch MLT?
3. Why is last-sku-per-buyer not in Redis too?
