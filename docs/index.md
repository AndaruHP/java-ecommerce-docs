# java-ecommerce documentation

This site explains how **java-ecommerce** works. java-ecommerce is a small multi-vendor shop: guests browse, Alice buys, Bob sells, and Carol administers. The backend is split into a gateway and 13 services, so each program owns one job.

The pages are written slowly. They assume you know basic Java and what an HTTP request is. They do not assume you already know this codebase, microservices, Kafka, OAuth2, or Docker Compose.

These pages are for practice. When a page says **Try this**, do the click or the request if the shop is running, then match what you saw to the explanation.

## Who this is for

Junior developers who have never seen a system split into many services, and anyone reading this shop for the first time.

## Where to start

Open [What we are building](start-here/what-we-are-building.md). Then read [How to read these docs](start-here/how-to-read.md). After that, [One story, end to end](big-picture/one-story.md) shows a purchase at a high level, and [What happens when Alice clicks Checkout](journeys/alice-clicks-checkout.md) walks the pay click slowly.

The application code lives in a separate repository: [AndaruHP/java-ecommerce](https://github.com/AndaruHP/java-ecommerce).
