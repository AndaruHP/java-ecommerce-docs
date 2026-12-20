# Style guide

Write for a junior developer who knows basic Java and what an HTTP request is, but has never seen microservices, Kafka, OAuth2 or Docker Compose.

The reader is **not** Andaru, and is **not** someone who already knows this codebase. Do not write as if the reader built the system, remembers the milestones, or wants a tour of class names. Write so a newcomer can follow, then do something.

These pages are for practice. Reading them is not the finish line. A reader should be able to click, send a request, or look at a screen, and then match what they saw to the explanation. Put a short "Try this" near the top of behaviour pages. After a hard step, say what the reader should see if the shop is running.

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
15. **Practice, then names.** Lead with what happens and what to try. Class names, file paths, and milestone numbers belong later, or on a reference page. Do not make the reader collect trivia before they can act.
16. **Assume no insider knowledge.** If a sentence only makes sense to someone who already built java-ecommerce, rewrite it.

Before/after example of the difference this guide makes:

> Too dense: "Pattern B: authorization code + PKCE, Keycloak owns the password form."
>
> Slow enough: "When you click **Log in**, the shop does not show its own username and password form. Your browser is sent to a login page run by Keycloak, a separate program whose only job is managing accounts and passwords. After you type the right password, Keycloak sends your browser back to the shop with a short-lived **code**. The shop exchanges that code for a **token**, a signed piece of data that proves who you are. That raises a question: what if someone steals the code on the way back? This is the problem PKCE solves…"

Mermaid rules: `sequenceDiagram` for journeys, `flowchart` for structure. Keep a diagram under about 12 boxes; split it if it grows. Use the same participant names as the text.
