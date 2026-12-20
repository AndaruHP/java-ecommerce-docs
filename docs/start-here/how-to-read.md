# How to read these docs

Read first: [What we are building](what-we-are-building.md).

These pages are for practice. Reading a page is useful. Clicking, sending a request, or watching a screen is how you check that you understood it.

You do not need to read the site from top to bottom. Open the section that matches the job you have right now.

## Try this first

Pick one question you actually have, then open only that door:

1. "What is this shop, and who are Alice, Bob, and Carol?" Open [What we are building](what-we-are-building.md). Then do the four logins if the shop is running.
2. "I keep seeing a word I do not know." Open the [Glossary](glossary.md).
3. "Which program owns products, stock, or orders?" Open [The map](../big-picture/the-map.md).
4. "What happens when someone buys a mug?" Open [One story, end to end](../big-picture/one-story.md), then the slower checkout journey.
5. "Why does the order page say PAID before the email arrives?" Open [Synchronous vs asynchronous](../big-picture/sync-vs-async.md).

If you can match your question to one of those, you are reading the site the intended way.

## The sections, and the need each one serves

**Start here** is for a first visit. It tells you what the shop is, how to use this site, and what the words mean.

**Big picture** is for orientation. It shows the services, one purchase at a high level, and the difference between a call that waits and a message that arrives later.

**Concepts** will explain one idea from zero: tokens, Kafka, sagas, and so on. Those pages are not written yet. Until they exist, the glossary and the checkout journey carry the first definitions.

**Journeys** follow one user action, step by step. The first journey is [What happens when Alice clicks Checkout](../journeys/alice-clicks-checkout.md). Use a journey when you want the slow path of a click.

**Services** will be lookup pages: port, endpoints, who may call them. Use those when you already know the idea and need a fact. They are not written yet.

**How-to** will be recipes: run the shop, send requests from `marketplace.http`, fix a known local error. Those pages are not written yet.

**Operations** will cover the pipeline, scans, and dashboards. **Milestones** will hold the original terse build notes, with links to slower pages. Both are later.

**Contributing** is for writing more pages. The [style guide](../contributing/style-guide.md) is the rule: slow, plain, and practice-first.

## How a page is built

Most behaviour pages start with **Try this**. Do that if you can. Then read.

Hard words are defined the first time they appear. The glossary repeats them in one or two sentences, so you can look them up later without rereading a whole page.

Diagrams come after the words. If a picture is confusing, go back to the numbered steps. The picture is a summary, not the lesson.

At the bottom, **Where this was checked** names the code files. **Verified against** names the java-ecommerce commit. If the code later changes, that line is how you know the page may be stale.

## What to remember

- Open the section that matches your current question. You do not have to start at Home and read everything.
- Try the click or the request when a page offers one.
- Use the glossary when a word is in the way.
- Journeys are for following a user action. The map is for finding which service owns a job.
- Concepts, Services, How-to, Operations, and Milestones are still being written. The Start here, Big picture, and checkout pages are the ones to use now.

## Where this was checked

- `mkdocs.yml` (nav sections)
- `docs/start-here/what-we-are-building.md`
- `docs/start-here/glossary.md`
- `docs/big-picture/the-map.md`
- `docs/big-picture/one-story.md`
- `docs/big-picture/sync-vs-async.md`
- `docs/journeys/alice-clicks-checkout.md`

Verified against java-ecommerce commit `84185d1`.
