---
name: deep-research
description: >
  Multi-hop research into this folder's second-brain wiki. Use for
  /deep-research, "deep research <topic>", or "research this". Shortlist
  sources, wait for approval, save the approved ones under raw/research/,
  ingest them, and file one synthesis page. Gemini may use its native
  research, then file with the same contract.
argument-hint: "<topic>"
---

# deep-research

The brain root is the directory that contains `CLAUDE.md`. Write only this wiki. Page shape, index lines, and log lines follow `CLAUDE.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

`autoresearch` files without a per-source approval round. This skill waits for the user to pick the URLs.

If you are Gemini, use native deep research, then file with the contract below. Other agents use the method here.

Use the real current date from the environment. Leave secrets off every page.

## Method

1. Confirm an ambiguous topic in one line. Derive `<topic-slug>`.
2. For a narrow single-fact lookup, skip the breakdown. Otherwise list 2–5 sub-questions that together cover mechanics, current evidence, and the main tradeoff or failure case. When the topic depends on a number, include a check of that number.
3. Search each sub-question with a couple of varied queries. Mix primary docs, official data, independent analysis, and news. After the first pass, run at least one narrower hop from a fact that pass found, unless the lookup was a single fact.
4. When a claim is a number, compute it locally. Do not invent the arithmetic.
5. Shortlist about 5–10 candidates: title, URL, one-line relevance, sub-question, and an obvious-slant flag (vendor page, opinion, single preprint). Ask which to download. Recommend a set that covers more sub-questions rather than piling onto one.
6. Save each approved URL verbatim to `raw/research/<topic-slug>/<source-slug>.md`. Prefer `defuddle parse "<url>" --md -o <that path>`. If defuddle is missing, follow the `defuddle` skill. If you must fetch the page another way, say that long pages can still get condensed. Prepend the provenance header from `CLAUDE.md` (`title`, `url`, `fetched`). Skip a URL already stored under that topic folder (match the `url:` field). Fetch only `http` or `https` URLs from the shortlist. Reject `file:`, `javascript:`, `data:`, localhost, and private network addresses.
7. Ingest the new files with the `ingest` skill. One log line per source before the next file. Steps 1–6 do not write wiki pages.
8. File `wiki/comparisons/research-<topic-slug>.md` (`type: comparison`, `sources:` listing every source slug). Include the source table (`Source | Sub-question | Key finding | Note on bias`), the conflicts and why, and the remaining gaps. Cross-link it from `wiki/overview.md` and the concept or entity pages it bears on. Skip synthesis when one narrow source would only restate its source page.
9. Append `## [YYYY-MM-DD] research | <topic> (N sources found, M ingested) → synthesis filed`. Drop `→ synthesis filed` when step 8 was skipped.

Do not create a skill in another wiki during this run.
