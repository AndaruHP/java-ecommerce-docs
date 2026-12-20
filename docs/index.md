# Ecommerce project documentation

This site explains how the **ecommerce project** works. It is a small multi-vendor shop: guests browse, a customer buys, a seller lists products, and an admin moderates. The backend is a gateway plus 13 services, so each program owns one job.

The pages assume you know basic Java and what an HTTP request is. They do not assume you already know this codebase, microservices, Kafka, OAuth2, or Docker Compose.

Technical pages explain the technology and the process: what each tool does, why it is here, how the steps run, and what the important code means. Those pages assume the shop is already running.

## Who this is for

Junior developers who have never seen a system split into many services, and anyone reading this shop for the first time.

## Where to start

Open [What we are building](start-here/what-we-are-building.md). Then read [How to read these docs](start-here/how-to-read.md). After that, [The map](big-picture/the-map.md) shows which program owns which job, and [Concepts](concepts/index.md) explains the tools one at a time.

The application code lives in a separate repository: [AndaruHP/java-ecommerce](https://github.com/AndaruHP/java-ecommerce).
