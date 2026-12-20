# Plan: documentation site for java-ecommerce

This file is the brief for the agent that builds the site. Read all of it before writing anything. When this plan and the code disagree, the code wins; note the difference and tell Andaru.

## 1. Goal and decisions already made

Andaru built a multi-vendor e-commerce backend called **java-ecommerce**, one milestone at a time (M1–M46). This project is a separate documentation website that explains how that system works, so that someone can read it and actually understand the technical ideas inside.

Decisions (made by Andaru, do not reopen):

| Topic | Decision |
| --- | --- |
| Location | Separate project at `D:\Andaru\projects\java-ecommerce-mkdocs` (this folder), its own Git repo |
| Language | English |
| Readers | Andaru himself, and junior developers who have never seen microservices |
| Publishing | GitHub Pages |
| Diagrams | Mermaid |
| First real page | Pilot: "What happens when Alice clicks Checkout" |

The single most important requirement: **explanations must be slow and assume no prior knowledge.** Andaru found earlier AI explanations hard to follow because they were dense and assumed the reader already knew the terms. Section 6 (style guide) is not optional polish; it is the product.

## 2. Source of truth

- Code: `D:\Andaru\projects\java-ecommerce` (GitHub: `https://github.com/AndaruHP/java-ecommerce`).
- Do **not** modify anything in `java-ecommerce`. This project only reads it.
- Before you write a page, read the code it describes. Do not describe behaviour from memory or from this plan alone. Every page about behaviour must name the files it was checked against.
- Existing terse milestone notes: `java-ecommerce/docs/learning/01-…md` to `46-…md`. They are a good map of *what exists and why*, but they are written in exactly the dense style we are moving away from. Use them as research, not as prose to copy.
- Drift risk: because the docs live in a different repo, they can silently go stale when the code changes. Mitigation: every behaviour page ends with a "Verified against" line, for example `Verified against java-ecommerce commit c50eeee`. Get the hash with `git -C D:\Andaru\projects\java-ecommerce rev-parse --short HEAD`.
- Links to code: use GitHub URLs to `https://github.com/AndaruHP/java-ecommerce/blob/main/<path>`. Note that at the time of writing, several local commits are not pushed yet, so some files may 404 on GitHub until Andaru pushes. Do not push the code repo yourself.

## 3. Tooling

**Build tool:** Zensical, configured with an `mkdocs.yml` in Material for MkDocs format.

Background, so the choice makes sense: Material for MkDocs is the well-known "GitHub-looking" MkDocs theme. It entered maintenance mode in November 2025 (critical fixes only, until 5 May 2027). The same team built its successor, Zensical, which reads the same `mkdocs.yml` and Markdown. Zensical 0.1.x is in beta (0.1.7 on PyPI as of 17 Dec 2026). Writing in Material format and building with Zensical means the content works with either tool.

Fallback: if Zensical cannot render something we need (especially Mermaid), build with `mkdocs-material` 9.7.x instead. Content must not change between the two.

Setup:

- Python virtual environment inside this folder (`.venv/`, git-ignored).
- `requirements.txt` with pinned versions (`zensical==0.1.7`, plus `mkdocs-material==9.7.*` only if the fallback is used).
- Local preview: `zensical serve`. Build: `zensical build` (output `site/`, git-ignored). Check `zensical --help` for the exact flags of the pinned version.

Mermaid, Material-style config (verify it renders under Zensical with a test page in phase 0):

```yaml
markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
  - tables
  - toc:
      permalink: true
```

Theme features worth enabling: light/dark toggle, `navigation.sections`, `navigation.indexes`, `navigation.footer`, `search.suggest`, `search.highlight`, `content.code.copy`. Add a `repo_url` pointing at the docs repo and an extra link to the code repo.

## 4. Repo layout

```text
java-ecommerce-mkdocs/
  PLAN.md                  this file (keep it; update the phase checklist at the bottom)
  README.md                how to preview and build locally
  mkdocs.yml
  requirements.txt
  .gitignore               .venv/ site/ __pycache__/
  .github/workflows/docs.yml
  docs/
    index.md
    start-here/
    big-picture/
    concepts/
    journeys/
    services/
    how-to/
    operations/
    milestones/
    contributing/
      style-guide.md
      page-templates.md
```

## 5. Information architecture

The site follows the Diátaxis idea: separate pages by **what the reader is trying to do**. Mixing "how do I run it", "why does it work this way" and "what are the endpoints" on one page is the main reason technical docs feel hard to read.

Nav order and pages (names are a starting point; adjust if a page turns out too big or too small):

1. **Home** (`index.md`): what the project is in five sentences, who it is for, where to start.
2. **Start here**
   - What we are building: a small Tokopedia/Shopee. Actors: guest, customer (Alice), seller (Bob), admin (Carol).
   - How to read these docs: the sections and which one to open for which need.
   - Glossary: every term used anywhere on the site, one or two plain sentences each, linking to its concept page. Grows with every page.
3. **Big picture**
   - The map: the 14 services plus gateway, what each one owns, which database each one uses. One flowchart.
   - One story, end to end: Alice buys a mug from Bob, told at a high level, linking to the journey pages.
   - Synchronous vs asynchronous: HTTP calls vs Kafka events, and why the system uses both.
4. **Concepts** (one idea per page, explained from zero). Suggested order, simplest first:
   1. Microservices and why split at all
   2. Hexagonal architecture (ports and adapters)
   3. API gateway
   4. HTTP API design here: versioned paths `/api/1.0/...`, validation, ProblemDetail errors
   5. Authentication vs authorization; Keycloak
   6. Tokens and JWT
   7. Login with authorization code + PKCE (browser)
   8. Machine-to-machine auth: client credentials (`order-service` client, `service` role)
   9. Databases per service (Postgres, MongoDB, Redis, OpenSearch) and Flyway migrations
   10. Optimistic locking
   11. Resilience: timeouts, retries, circuit breakers (Resilience4j)
   12. Kafka basics: topics, producers, consumers
   13. Transactional outbox
   14. Change data capture with Debezium
   15. Idempotency (Idempotency-Key header, inbox)
   16. Retry and dead-letter topics
   17. Avro and Schema Registry
   18. Saga orchestration and compensation
   19. Saga tracking and timeouts
   20. Caching (cache-aside with Redis)
   21. CQRS read model for search (OpenSearch)
   22. Rate limiting at the gateway
   23. Observability: metrics, tracing, structured logs
5. **Journeys** (step by step, each with a Mermaid `sequenceDiagram`)
   - Pilot: What happens when Alice clicks Checkout
   - Logging in from the storefront
   - Bob becomes a seller (apply, Carol approves)
   - Bob lists a product and sets stock
   - Alice browses and searches
   - Payment fails, or is delayed (compensation and timeout)
   - Alice reviews the product
   - Carol moderates and reads payouts
6. **Services** (reference: look things up, not read in order). One page per service with the fixed template in section 7: gateway, catalog, inventory, order, identity, cart, payment, shipping, promotion, notification, review, search, recommendation, admin, plus the HTML storefront.
7. **How-to**
   - Run it locally with limited RAM (which Docker containers and which services for which scenario)
   - Try the APIs with a REST Client `.http` file, including how to capture and reuse tokens
   - Troubleshooting (real errors seen so far, e.g. `RestClient.Builder` bean missing, Keycloak not re-importing the realm, RAM exhaustion)
8. **Operations**: CI pipeline, static analysis, security scanning, E2E test, container images, dashboards and SLO alerts, load tests with k6, profiling.
9. **Milestones**: M1–M46. Port the existing notes in phase 8 with a banner at the top: "Original milestone note, written tersely during the build. For a slower explanation, read …" plus links to the matching concept pages.
10. **Contributing**: style guide, page templates.

## 6. Style guide (copy into `docs/contributing/style-guide.md` and follow it on every page)

Write for a junior developer who knows basic Java and what an HTTP request is, but has never seen microservices, Kafka, OAuth2 or Docker Compose.

1. **Problem before solution.** Open every concept with what goes wrong without it, in a concrete scenario. Only then introduce the idea.
2. **Define every term the first time it appears on the page**, in plain words, even if another page defines it too. Add it to the glossary.
3. **One idea per paragraph.** Short paragraphs, three to five sentences.
4. **Concrete over abstract.** Use Alice, Bob and Carol, a real SKU, a real price in IDR, a real request and response. Not "a service sends an event".
5. **Small steps.** If an explanation has more than one moving part, number the steps. Each step says who does what to whom.
6. **Prose first, diagram second.** The diagram summarises what the text already explained. Never let a diagram be the only explanation.
7. **State prerequisites at the top** ("Read first: Tokens and JWT") and link them.
8. **End with "What to remember"**: three to five bullets.
9. **No invented shorthand**, no arrow chains like `A → B → fails` in prose, no unexplained acronyms. Spell out an acronym the first time (e.g. "Proof Key for Code Exchange (PKCE)").
10. **Say why, then how.** A reader who knows why a thing exists remembers the how.
11. **Name trade-offs honestly**, including what this project deliberately does not do yet (its "ceiling").
12. **Code snippets are short** (under ~20 lines), quoted from the real code with the file path, and followed by a sentence explaining what to notice.
13. **Admonitions sparingly**: `!!! note` for side facts, `!!! warning` for real traps. Not for decoration.
14. **Tone**: calm, direct, second person ("you"). No hype words.

Before/after example of the difference this guide makes:

> Too dense: "Pattern B: authorization code + PKCE, Keycloak owns the password form."
>
> Slow enough: "When you click **Log in**, the shop does not show its own username and password form. Your browser is sent to a login page run by Keycloak, a separate program whose only job is managing accounts and passwords. After you type the right password, Keycloak sends your browser back to the shop with a short-lived **code**. The shop exchanges that code for a **token**, a signed piece of data that proves who you are. That raises a question: what if someone steals the code on the way back? This is the problem PKCE solves…"

Mermaid rules: `sequenceDiagram` for journeys, `flowchart` for structure. Keep a diagram under about 12 boxes; split it if it grows. Use the same participant names as the text.

## 7. Page templates (copy into `docs/contributing/page-templates.md`)

**Concept page**

1. Title
2. Read first (prerequisites)
3. The problem (concrete scenario, what breaks)
4. The idea (plain words)
5. How it works, step by step
6. Diagram
7. Where it lives in java-ecommerce (files, links)
8. Trade-offs and what this project does not do yet
9. What to remember
10. Verified against (commit)

**Journey page**

1. Title (a user action)
2. Read first
3. The starting situation (who, what is in their cart, which services are running)
4. The steps, numbered, each "who calls whom, with what, and what comes back"
5. `sequenceDiagram`
6. What can go wrong at each step, and what the system does about it
7. Try it yourself (the `.http` requests or storefront clicks)
8. What to remember
9. Verified against

**Service page** (reference, fixed headings so pages are comparable)

1. Responsibility (one paragraph)
2. Port, database, Maven module path
3. HTTP endpoints (method, path, who may call it, short purpose)
4. Events published and consumed (topic, when, payload summary)
5. Services it calls, and with which credentials (user token, machine token, none)
6. Configuration worth knowing (`application.yml` keys)
7. Tests worth reading
8. Related concepts and journeys
9. Verified against

## 8. Pilot page: "What happens when Alice clicks Checkout"

Purpose: calibrate tone and depth with Andaru before writing anything else. Stop after this page and wait for his feedback.

Research these files first (paths relative to `java-ecommerce/`):

- `frontend/js/app.js` (`checkoutPage`, `api`, login/token handling)
- `services/gateway/src/main/resources/application.yml`, `services/gateway/src/main/java/.../SecurityConfig.java`, `RateLimitFilter.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java` (`place`, `applyPayment`, `ship`, `compensate`, `expireDue`)
- `services/order-service/src/main/java/com/andaru/ecommerce/order/domain/Saga.java`, `Order.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/*` (cart, inventory, promotion, payment, shipping clients; `InventoryOAuth2Config`)
- `services/order-service/src/main/resources/application.yml`
- `deploy/keycloak/marketplace-realm.json`, `deploy/debezium/orders-outbox.json`
- consumers of `order.confirmed` in notification, review and recommendation services
- `docs/learning/20`, `25`, `26`, `27`, `17`, `19`, `29` for background

Draft outline (verify every step against the code before writing it):

1. Starting situation: Alice is logged in (she has a JWT from Keycloak), her cart holds one SKU from Bob, Bob set stock.
2. The browser sends `POST /api/1.0/orders` to the gateway with `Authorization: Bearer <token>`, a fresh `Idempotency-Key`, the mock headers `X-Mock-Payment` / `X-Mock-Shipping`, and optionally `X-Voucher: SAVE10`.
3. The gateway checks the token and the rate limit, then forwards to order-service.
4. Order-service checks the token again and that Alice has the `customer` role.
5. Idempotency: if this key was seen before, return the existing order instead of creating a second one. Explain why a double click or a network retry makes this necessary.
6. Read Alice's cart from cart-service. Reject an empty cart or more than one SKU (single-seller, single-SKU checkout rule).
7. Create the order in state `PENDING_PAYMENT`.
8. Reserve stock at inventory-service, using order-service's own machine token (client credentials), not Alice's token. Explain why.
9. If there is a voucher, reserve it at promotion-service; if that fails, release the stock again.
10. One database transaction: save the order, write the `order.placed` event to the outbox table, remember the idempotency key, start the saga with a deadline. Explain why these must commit together.
11. Charge payment at payment-service.
12. Three outcomes:
    - success: order becomes `PAID`, shipping-service creates a shipment, `order.confirmed` is recorded, saga `COMPLETED`, cart cleared;
    - failure: compensation (release stock, release voucher, order `FAILED`, saga `COMPENSATED`);
    - delay: order stays pending; a payment webhook may finish it later, or the saga deadline expires and it is compensated (`TIMED_OUT`).
13. After the response: the outbox row reaches Kafka (via Debezium, or the poller in tests), and other services react to `order.confirmed` (email via Mailpit, "may review" record, "bought together" recommendations).
14. The browser moves to the order page, which reads the order and its saga.

Diagrams: one `sequenceDiagram` for the happy path (steps 2–12 success), one small `flowchart` for the three payment outcomes.

Glossary entries this page will need at minimum: token, JWT, role, gateway, idempotency key, saga, compensation, transaction, outbox, Kafka topic, event, client credentials.

## 9. Phases

Do one phase, then stop and report to Andaru. Do not chain phases unless he says so.

- [x] **Phase 0: scaffold.** Git repo, `.gitignore`, `requirements.txt`, `mkdocs.yml`, empty section index pages, style guide, page templates, glossary seed, a hidden Mermaid test page. Confirm `zensical serve` shows the nav and renders one `sequenceDiagram` and one `flowchart`. Add `.github/workflows/docs.yml` (build on every push; deploy to Pages only from `main`), but do not create the GitHub repo or push.
- [x] **Phase 1: pilot page** (section 8), plus the glossary entries it needs. Stop for Andaru's feedback on tone and depth. Adjust the style guide with whatever he says before continuing.
- [x] **Phase 2: Start here + Big picture.**
- [x] **Phase 3: Concepts** (in the order of section 5).
- [x] **Phase 4: Journeys.**
- [x] **Phase 5: Services.**
- [x] **Phase 6: How-to.**
- [x] **Phase 7: Operations.**
- [x] **Phase 8: Milestones port** with banners and links.
- [ ] **Phase 9: publish.** Only when Andaru asks: he creates (or approves creating) the GitHub repo, pushes, and enables Pages with source "GitHub Actions".

Done for each page means: follows the template, every term defined or linked, diagram renders, links resolve in `zensical build` without warnings, "Verified against" filled in.

## 10. Working rules

- Git author: `Andaru Hymawan <130301294+AndaruHP@users.noreply.github.com>`. Conventional Commits (`docs: …`, `chore: …`).
- After each commit, run `git log -1 --format=full`. Andaru does not want AI tool names in commit history. If a `Co-authored-by:` line naming an AI tool appears, remove it before pushing anything.
- Never push unless Andaru asks.
- Never edit `java-ecommerce`.
- Keep this file's phase checklist up to date.

## Appendix A: facts to start from (verify before relying on them)

Ports on localhost:

| Port | What |
| --- | --- |
| 8080 | gateway (also serves the HTML storefront) |
| 8081 | inventory-service |
| 8082 | order-service |
| 8083 | catalog-service |
| 8084 | identity-service |
| 8085 | Kafka UI |
| 8086 | cart-service |
| 8087 | payment-service (no gateway route) |
| 8088 | shipping-service |
| 8089 | promotion-service (no gateway route) |
| 8090 | notification-service |
| 8091 | Schema Registry |
| 8092 | review-service |
| 8093 | Kafka Connect (Debezium) |
| 8094 | search-service |
| 8095 | recommendation-service |
| 8096 | admin-service |
| 8180 | Keycloak |
| 9092 | Kafka |
| 5432 / 27017 / 6379 / 9200 | Postgres / MongoDB / Redis / OpenSearch |
| 9090 / 3001 / 3200 / 3100 | Prometheus / Grafana / Tempo / Loki |
| 4318, 4317 | OpenTelemetry collector |
| 8025, 1025 | Mailpit (web, SMTP) |

Storage per service: catalog uses MongoDB; review uses MongoDB for review documents and Postgres for purchase eligibility; inventory, order, identity, payment, shipping, promotion, and notification use Postgres; cart uses Redis; search uses OpenSearch; recommendation uses Redis and OpenSearch; admin has no database of its own (it aggregates identity, catalog and payment).

Auth (Keycloak realm `marketplace`):

- Users: `alice`/`alice` (customer), `bob`/`bob` (seller), `carol`/`carol` (admin).
- Client `storefront`: public, used by the browser with authorization code + PKCE (S256). Password grant is still enabled for API testing only.
- Client `order-service`: confidential, client credentials, service account with realm role `service`. It is the only service that requests its own token; it uses it to call inventory, payment, shipping and promotion. Admin-service forwards Carol's token instead.

Stack: Java 25, Spring Boot 4.2, Spring Cloud Gateway, hexagonal architecture checked by ArchUnit, Flyway, Resilience4j, Kafka (JSON events, Avro for `order.placed`), Debezium outbox, Redis, OpenSearch, OpenTelemetry, Prometheus/Grafana/Tempo/Loki, k6, GitHub Actions. Versioned API paths `/api/1.0/...`. Errors as RFC 9457 ProblemDetail. Money as amount + ISO 4217 currency, IDR only.
