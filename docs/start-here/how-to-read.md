# How to read these docs

Read first: [What we are building](what-we-are-building.md).

This site explains how the ecommerce project works. Technical pages assume the shop is already running. They cover the technology, the runtime steps, and the important code.

You do not need to read the site from top to bottom. Open the section that matches the question you have right now.

## The sections, and the need each one serves

**Start here** is for a first visit. It tells you what the shop is, how to use this site, and what the words mean.

**Big picture** is for orientation. It shows the services, one purchase at a high level, and the difference between a call that waits and a message that arrives later.

**Concepts** explain one idea from the problem through the code: tokens, Kafka, sagas, and so on. Start at [Concepts](../concepts/index.md).

**Journeys** follow one user action, step by step. Start at [Journeys](../journeys/index.md). Use a journey when you want the slow path of a click.

**Services** explain each program: the job it owns, the flow inside it, the data it keeps, and the important code. Start at [Services](../services/index.md).

**How-to** pages are recipes: run the shop, send requests from `marketplace.http`, fix a known local error. Start at [How-to](../how-to/index.md). Those recipes come after the explanations.

**Operations** explains how CI, scans, dashboards, load tests, and profiling work. Start at [Operations](../operations/index.md). **Milestones** holds the original terse build notes, with links to slower pages. Start at [Milestones](../milestones/index.md).

**Contributing** is for writing more pages. The [style guide](../contributing/style-guide.md) is the rule: technical, plain, and written for a junior who has never seen this codebase.

## How a technical page is built

A concept page starts with the problem, then the idea, then the role in this project, then the runtime steps and the important code.

Hard words are defined the first time they appear. The glossary repeats them in one or two sentences, so you can look them up later without rereading a whole page.

Diagrams come after the words. If a picture is confusing, go back to the numbered steps. The picture is a summary, not the lesson.

At the bottom, **Verified against** names the ecommerce project commit. If the behaviour later changes, that line is how you know the page may be stale. A later commit hash alone is not a problem if the files behind the page did not change.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- mkdocs.yml
- docs/start-here/what-we-are-building.md
- docs/concepts/index.md
- docs/services/index.md
- docs/operations/index.md
-->
