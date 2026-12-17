---
name: lint
description: >
  Health-check this folder's second-brain wiki. Use when asked to lint the
  wiki, "health-check the wiki", check for conflicts, find orphans or stale
  claims, or when deciding the weekly lint nudge. Trigger on /lint. Report
  contradictions and apply claim fixes only after the user confirms.
---

# lint

The brain root is the directory that contains `CLAUDE.md`. Read and write this repository's `wiki/` only. Log lines follow `CLAUDE.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

Use the real current date from the environment. Nudge state lives only in `wiki/log.md`.

## When to run

Run when the user asks for a health-check, a lint, a conflict check, orphans, or stale claims.

At the start of a session, offer a lint once when both gates pass. Do not block the user's request. Ask at most once per session.

1. The wiki changed since the last lint: at least one `ingest` line, or a filed answer (`query … → page filed`), appears after the most recent `## [DATE] lint` line. A read-only query does not count.
2. The most recent lint line, including `lint | skipped`, is 7 or more days old, or there is no lint line yet.

Read the tail with `grep "^## \[" wiki/log.md | tail -5`.

- Accept: run the checks below. The finishing log line resets both gates.
- Decline: append `## [YYYY-MM-DD] lint     | skipped — user declined` and do not ask again for 7 days, even if more wiki changes arrive.

## Checks

Report:

- Contradictions between pages.
- Stale claims a newer source superseded.
- Orphan pages with no inbound wikilinks.
- Concepts mentioned often that still lack their own page.
- Missing cross-references.
- Data gaps a web search could fill.

Then suggest questions to investigate and sources to look for.

## Fixes

Propose fixes. Apply a fix only after the user confirms it. Leave an unresolved contradiction or a stale claim marked on the page with a callout from `docs/obsidian-markdown.md`, for example `> [!warning] Superseded by [[newer-page]]`.

For a data gap, offer the `deep-research` skill, rather than only naming the gap.

When the pass finishes, append `## [YYYY-MM-DD] lint     | N issues found, M fixed`.
