# Spec: technical rewrite of the documentation site

Approved by Andaru on 2026-12-21.

## Goal

The site teaches a junior developer what the ecommerce project is and how it works. The weight is on technology and process: what each tool does, why it is in this project, how the steps run, and what the important code means.

Alice, Bob, and Carol may appear as examples. They are not the spine of the explanation.

## Assumptions

- Documentation language stays English.
- Technical pages assume every service is already running.
- Wave 1 rewrites the technical sections. Journeys stay storytelling and are improved later. How-to stays later.
- Do not modify the ecommerce application repo.

## Keep

- Current nav: Start here, Big picture, Concepts, Journeys, Services, How-to, Operations, Milestones.
- Mermaid diagrams.
- Glossary definitions for juniors.
- Short code snippets, quoted from real code, with an explanation of what to notice.
- HTML comment with checked files, plus a visible `Verified against` line.
- Call the codebase the ecommerce project.

## Wave 1

Rewrite:

- Concepts: deeper technical pages.
- Services: each service's job, internal flow, data, outbound calls, important code.
- Operations: how CI, scans, observability, and k6 work.
- Big picture: architecture and the main technical flows.

Update Start here so a reader knows the site now explains how the system works.

## Remove from technical pages

- Try this first
- Try it yourself
- What to remember
- Where it lives
- Visible file lists

## Page shape for a technical page

1. Title
2. Read first
3. The problem
4. The idea
5. Role in this project
6. How it works, step by step
7. Important code, explained
8. Diagram
9. Trade-offs and ceiling
10. Verified against

## Wave 2, later

- Journeys remain use-case stories.
- How-to remains recipes.
