---
name: weekly-digest
description: >
  File the last 7 days of wiki/log.md as
  wiki/comparisons/digest-YYYY-MM-DD.md with three next actions. Trigger
  on /weekly-digest, or when the user asks to file a digest. The read-only
  recap, when nobody asked to file one, is the Digest section of
  .agents/skills/query/SKILL.md.
argument-hint: "[YYYY-MM-DD]"
---

# weekly-digest

File a running record of the last 7 days. The brain root is the directory that contains `CLAUDE.md`. Page shape follows `CLAUDE.md`. Use the real current date from the environment, or the date the user passed for a backfill.

The chat recap that leaves no page is Digest in `.agents/skills/query/SKILL.md`.

## Output

`wiki/comparisons/digest-YYYY-MM-DD.md`:

```yaml
---
title: Digest YYYY-MM-DD
type: comparison
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
---
```

Body:

- Counts of `ingest`, `query`, `research`, and `lint` lines in the window.
- The matching log lines, quoted.
- Three next actions. Each one points at a log line, a thin page, or an empty section of `wiki/index.md`.

## Steps

1. Read `wiki/log.md`. Keep headings whose date is inside the 7 days ending on the digest date.
2. Read the pages those lines name when the line is too short to summarize.
3. Write the page. If the window has no lines, say that, and still give three next actions only when the wiki's current pages support them.
4. Add or update the Comparisons line in `wiki/index.md`: `- [[digest-YYYY-MM-DD]] — week ending YYYY-MM-DD  <!-- sources: 0, updated: YYYY-MM-DD -->`
5. Append `## [YYYY-MM-DD] query    | weekly digest → comparisons/digest-YYYY-MM-DD filed` to `wiki/log.md`.

## Guardrails

- Quote log titles. Do not promote a claim that appears only in chat.
- Three actions, not a backlog.
- Do not edit `raw/`.
- Cross-link `[[overview]]` when `wiki/overview.md` exists.
