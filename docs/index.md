# java-ecommerce documentation

This site explains how **java-ecommerce** works. java-ecommerce is a multi-vendor online shop backend: several small programs (called services) work together so a customer can browse, buy, and pay, and a seller can list products.

The pages here are written slowly. They assume you know basic Java and what an HTTP request is. They do not assume you have seen microservices, Kafka, OAuth2, or Docker Compose.

This site is still being built. The first real page is the checkout journey. Most other sections are still placeholders.

## Who this is for

- Andaru, reading back how the system he built actually behaves.
- Junior developers who have never seen a system split into many services.

## Where to start

Read [What happens when Alice clicks Checkout](journeys/alice-clicks-checkout.md). It follows one purchase from the browser click to the confirmation email.

The application code lives in a separate repository: [AndaruHP/java-ecommerce](https://github.com/AndaruHP/java-ecommerce).
