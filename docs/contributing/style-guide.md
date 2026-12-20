# Style guide

Write for a junior developer who knows basic Java and what an HTTP request is, but has never seen microservices, Kafka, OAuth2 or Docker Compose.

The reader is **not** Andaru, and is **not** someone who already knows this codebase. Write so a newcomer can understand what was built and how it works.

Technical pages explain the system. Assume the shop is already running. Do not open those pages with setup steps. Alice, Bob, and Carol may appear as examples. The main subject is the technology and the process.

1. **Problem before solution.** Open every concept with what goes wrong without it, in a concrete scenario. Only then introduce the idea.
2. **Define every term the first time it appears on the page**, in plain words, even if another page defines it too. Add it to the glossary.
3. **One idea per paragraph.** Short paragraphs, three to five sentences.
4. **Concrete over abstract.** Use a real SKU, a real price in IDR, a real request, a real status, and a real code path. Alice, Bob, and Carol are examples, not the lesson.
5. **Small steps.** If an explanation has more than one moving part, number the steps. Each step says who does what to whom.
6. **Prose first, diagram second.** The diagram summarises what the text already explained. Never let a diagram be the only explanation.
7. **State prerequisites at the top** ("Read first: Tokens and JWT") and link them.
8. **No invented shorthand**, no arrow chains like `A → B → fails` in prose, no unexplained acronyms. Spell out an acronym the first time (e.g. "Proof Key for Code Exchange (PKCE)").
9. **Say why, then how.** A reader who knows why a thing exists remembers the how.
10. **Name trade-offs honestly**, including what this project deliberately does not do yet (its "ceiling").
11. **Code snippets are short** (under ~20 lines), quoted from the real code, and followed by a sentence explaining what to notice.
12. **Admonitions sparingly**: `!!! note` for side facts, `!!! warning` for real traps. Not for decoration.
13. **Tone**: calm, direct, second person ("you"). No hype words.
14. **Explain the mechanism.** Say what the component does, which technology it uses, and how the process runs. Do not turn the page into a file tour.
15. **Assume no insider knowledge.** If a sentence only makes sense to someone who already built the ecommerce project, rewrite it.
16. **Keep the file-check list out of the page.** Put the checked files in an HTML comment at the bottom. The reader should see a short "Verified against" line, not a long file list.
17. **Call the codebase the ecommerce project.** Do not use the folder name in reader-facing prose.
18. **Do not end technical pages with "What to remember", "Try this first", "Try it yourself", or "Where it lives".**

Before/after example of the difference this guide makes:

> Too thin: "Kafka lets email happen later."
>
> Technical enough: "Checkout commits the order and an outbox row in one Postgres transaction. Debezium later reads that row from the write-ahead log and publishes it to Kafka. Notification-service consumes `order.order.confirmed.v1` and sends mail. The Place order response does not wait for that consumer."

Mermaid rules: `sequenceDiagram` for journeys, `flowchart` for structure. Keep a diagram under about 12 boxes; split it if it grows. Use the same participant names as the text.
