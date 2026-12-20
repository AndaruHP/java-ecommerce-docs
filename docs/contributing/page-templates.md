# Page templates

## Concept page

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

## Journey page

1. Title (a user action)
2. Read first
3. Try this first (storefront clicks or requests, and what you should see)
4. The starting situation (who, what is in their cart, which services are running)
5. The steps, numbered, each "who calls whom, with what, and what comes back"
6. `sequenceDiagram`
7. What can go wrong at each step, and what the system does about it
8. Try it yourself (the `.http` requests or storefront clicks)
9. What to remember
10. Verified against

Start here and Big picture pages also open with a short Try this, then the explanation. Write for a newcomer who has not seen this shop.

## Service page

Reference pages use fixed headings so pages are comparable.

1. Responsibility (one paragraph)
2. Port, database, Maven module path
3. HTTP endpoints (method, path, who may call it, short purpose)
4. Events published and consumed (topic, when, payload summary)
5. Services it calls, and with which credentials (user token, machine token, none)
6. Configuration worth knowing (`application.yml` keys)
7. Tests worth reading
8. Related concepts and journeys
9. Verified against
