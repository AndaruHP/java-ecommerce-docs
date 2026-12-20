# HTTP API design

Read first: [API gateway](api-gateway.md).

## The problem

If every service invents its own URL shape and error body, the storefront needs a special parser per call. If money is a JSON number, JavaScript can turn `25000.10` into a nearby binary float. If a list endpoint returns an unbounded array, a catalog page can pull every product at once.

## The idea

This shop uses a small set of HTTP rules:

- The version is in the path: `/api/1.0/...`.
- Errors are RFC 9457 **ProblemDetail**: `application/problem+json` with `title`, `status`, and `detail`.
- Catalog lists are paginated: `page`, `size`, `items`, `totalElements`.
- Money is an object with `amount` as a string and `currency` as an ISO code.

## Role in this project

Controllers map `@RequestMapping(path = "/api/{version}/...", version = "1.0")`. Spring is configured to read the version from the path segment and to emit ProblemDetail.

The storefront reads `title` and `detail` from error bodies. Gateway `429` uses the same problem shape.

## How it works here

1. A client calls a versioned path, for example `GET /api/1.0/products?page=0&size=20`.
2. Bean Validation checks the body on writes.
3. A validation or domain failure becomes ProblemDetail, not a bare string.
4. A successful catalog list returns one page, sorted by name, with hidden products left out.
5. A price in JSON looks like `{"amount":"75000.00","currency":"IDR"}`.

```mermaid
flowchart LR
  Client[Client] --> Path["/api/1.0/..."]
  Path --> Ok[JSON body]
  Path --> Err[ProblemDetail]
```

## Important code

Money stays a string on the wire:

```java
record MoneyDto(
		@NotBlank @Pattern(regexp = "^[0-9]+(\\.[0-9]+)?$") String amount,
		@NotBlank @Size(min = 3, max = 3) String currency) {
	Money toDomain() {
		return Money.of(amount, currency);
	}
}
```

The domain type uses `BigDecimal`. Extra fraction digits are rejected, not silently rounded.

A validation failure names the problem:

```java
var problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
problem.setTitle("Bad Request");
problem.setProperty("errors", fieldErrors(exception));
```

## Trade-offs

A shared error shape and string money make the browser and the services easier to keep honest. The ceiling: search is not paginated. Order lists return a raw array. Catalog list defaults `page=0` and `size=20`, and the controller does not currently clamp size to a maximum.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductController.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductApi.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/CatalogExceptionHandler.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitFilter.java
-->
