# Inventory service

Read first: [Optimistic locking](../concepts/optimistic-locking.md), [Retry and dead-letter topics](../concepts/retry-and-dlt.md), [Avro and Schema Registry](../concepts/avro-and-schema-registry.md).

Inventory-service owns stock counts. Guests can read remaining stock. Sellers and admins set stock. Checkout reserves and releases stock with a machine token.

Port 8081. Postgres database `inventory`. Flyway owns the schema. Hikari pool size is 10. Virtual threads are enabled.

## Internal flow

Upsert writes `available` for a SKU. Reserve loads the row, decrements if quantity fits, and saves under optimistic locking. Release adds quantity back. A version conflict becomes `409 Concurrent Update`.

The Kafka listener decodes Avro `order.order.placed.v1` and records the order id in an inbox. It does not change stock. Checkout already reserved stock over HTTP.

## HTTP API

- `GET /api/1.0/stock/{sku}`: public
- `PUT /api/1.0/stock/{sku}`: seller or admin
- `POST /api/1.0/stock/{sku}/reserve`: service
- `POST /api/1.0/stock/{sku}/release`: service

## Events

Consumes `order.order.placed.v1`. Failed consumes retry twice after the first attempt, then go to `order.order.placed.v1.dlt`.

## Outbound calls

Schema Registry, to decode Avro. No HTTP calls to other shop services.

## Important code

```java
@Transactional
public StockItem reserve(String sku, int quantity) {
	var item = get(sku);
	item.reserve(quantity);
	return stocks.save(item);
}
```

The version check happens in the JPA adapter on save, not in this method.

## Related concepts

[Optimistic locking](../concepts/optimistic-locking.md), [Retry and dead-letter topics](../concepts/retry-and-dlt.md), [Avro and Schema Registry](../concepts/avro-and-schema-registry.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/application/StockService.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/web/StockController.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/OrderPlacedListener.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/out/persistence/StockItemEntity.java
-->
