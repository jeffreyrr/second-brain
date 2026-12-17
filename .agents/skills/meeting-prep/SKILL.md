---
name: meeting-prep
description: >
  Build a one-page pre-call brief from this folder's wiki pages and the
  last 14 days of wiki/log.md. Trigger on /meeting-prep, "prep me for",
  or "pre-call brief". It does not read a calendar and it does not invent
  owners. File the brief only when asked.
argument-hint: "<topic or page>"
---

# meeting-prep

The brief comes from this wiki only. The brain root is the directory that contains `CLAUDE.md`.

## Input

A name the user gives: a person, an organization, a product, or a subject. Find it in `wiki/index.md` and the matching pages under `wiki/entities/`, `wiki/concepts/`, `wiki/sources/`, and `wiki/comparisons/`.

## Output

Print a one-page brief:

- Why this meeting, in one line, only if a page states it.
- Open items the pages actually state.
- Log lines from the last 14 days of `wiki/log.md` that mention the topic.
- People named on those pages. Leave an unknown owner unknown.
- Short excerpts, each cited to a page (`see [[slug]]`).

## Steps

1. Read `wiki/index.md`, then the pages that match the name. If none match, say so and stop.
2. Read `wiki/log.md` headings dated within 14 days. Keep lines that name the topic.
3. Print the brief. Empty sections stay empty.
4. File it only when the user asks. Then follow `.agents/skills/save/SKILL.md` and use `type: comparison`.

## Guardrails

- Do not invent attendees, decisions, or status.
- A log line is a record of filing, not a decision, unless the page says it was decided.
- Leave secrets and private personal data out of the brief.
