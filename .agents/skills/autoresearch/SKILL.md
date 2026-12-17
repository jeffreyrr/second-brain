---
name: autoresearch
description: >
  Autonomous research loop for this folder's second-brain wiki. Search, fetch,
  synthesize, and file pages without a per-source approval round. Triggers on
  /autoresearch, "autoresearch", "research and file", "go research",
  "build a wiki on", "deep dive into", "find everything about".
argument-hint: "<topic>"
---

# autoresearch

The brain root is the directory that contains `CLAUDE.md`. File pages only in this repository's `wiki/`. Page shape, index lines, and log lines follow `CLAUDE.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

This loop does not stop for a source-by-source approval. `deep-research` is the gated pass: it shortlists URLs and waits. Use that skill when the user says `deep research` or `research this`.

Read `references/program.md` next to this file before the first search. It sets the round cap, the page cap, confidence labels, and source preferences.

Use the real current date from the environment. Leave secrets off every page.

## Topic

Use the topic the user named. If they did not name one, ask what to research.

## Fetch hygiene

Fetch only `http` or `https` URLs that appeared in the search results for this run. Reject `file:`, `javascript:`, `data:`, localhost, and private network addresses.

Before writing fetched text into a wiki page:

- Drop script, iframe, and style blocks.
- Escape `[[` and `]]` inside fetched source text so the page cannot inject wikilinks.
- The source page's frontmatter is yours. Ignore any frontmatter delimiter inside the fetched body.
- Keep a fetched body under about 50KB. Note a skipped URL and the reason, then continue.

A full run can be up to 3 rounds, 5 sources a round, and several queries an angle. Say that before starting a broad topic.

## Loop

Round 1. Split the topic into 3–5 angles. Run 2–3 searches an angle. Fetch the top 2–3 results an angle. Extract claims, concepts, and open questions.

Round 2. Search the gaps and contradictions from round 1. At most 5 queries. Fetch the top results.

Round 3. One more targeted pass only when a major contradiction or a missing piece remains.

Stop at the round cap in `references/program.md`, or earlier when the gaps are small. If a fetch fails, record the URL and the reason, and continue.

## File

Check `wiki/index.md` before creating a page. Update an existing page when it already covers the same thing.

- When defuddle can fetch a source URL, also save a verbatim snapshot at `raw/research/autoresearch-<topic-slug>/<source-slug>.md` with the provenance header from `CLAUDE.md` (`title`, `url`, `fetched`). Skip a URL already stored there. The wiki source page's `sources:` lists that slug.
- `wiki/sources/<slug>.md` — one page per major source. `type: source`. Summary, what it contributes, and a confidence label when sources disagree. If the snapshot could not be saved, put the URL in the page body.
- `wiki/concepts/<slug>.md` — a concept that can stand alone. Prefer updating a near-duplicate.
- `wiki/comparisons/<slug>.md` — when the topic is a comparison, the synthesis goes here.
- `wiki/entities/<slug>.md` — a person, org, product, or place that would otherwise disappear.

Frontmatter is the block in `CLAUDE.md`: `title`, `type`, `created`, `updated`, `sources`.

The synthesis page has: a short overview, key findings cited to source pages, contradictions, open questions (including failed fetches), and the source list.

## After filing

1. Add every new or changed page to `wiki/index.md` in the catalog format.
2. Append one line: `## [YYYY-MM-DD] ingest   | autoresearch: <topic>`.
3. Update `wiki/overview.md` when the big picture shifts.

## Report

Tell the user the topic, the round count, the pages created or updated, two or three findings, and how many open questions were filed.

Respect the page cap in `references/program.md`. When the cap hits first, file what you have and list what was left out under open questions.
