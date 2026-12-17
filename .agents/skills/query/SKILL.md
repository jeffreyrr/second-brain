---
name: query
description: >
  Answer from this folder's second-brain wiki, capture a one-line note, or
  give a read-only recap. Use for a question about this wiki, "what do we know",
  "what does the wiki say about", "remember this", "jot this down", "what's new",
  "catch me up", or a digest when nobody asked to file one. Trigger on /query.
argument-hint: "<question or note>"
---

# query

The brain root is the directory that contains `CLAUDE.md`. Read and write this repository's `wiki/` only. Page shape, wikilinks, `wiki/index.md` lines, and `wiki/log.md` lines follow `CLAUDE.md` and `docs/obsidian-markdown.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

This skill covers Query, Capture, and Digest. Use the real current date from the environment.

## Route

- A question about the wiki: **Query**.
- `remember this` / `jot this down`: **Capture**.
- `what's new` / `weekly digest` / `catch me up`: **Digest**. File the digest only when the user asks for a running record. Filing follows `.agents/skills/weekly-digest/SKILL.md`.
- `/save` or "file this": `.agents/skills/save/SKILL.md`. A one-liner stays **Capture**.

## Query

1. Read `wiki/index.md` first.
2. When the pages are not obvious from the index, run `python3 tools/search.py "query"` (`python` on Windows when that is the installed command). If the tool cannot run, navigate from `wiki/index.md`.
3. Read the candidate pages. Answer with citations to wiki pages and raw sources (`see [[source-slug]]`).
4. When the answer is reusable, offer to file it, usually as `wiki/comparisons/<slug>.md`. If the user accepts, write the page, update `wiki/index.md`, and append `## [YYYY-MM-DD] query    | <question> → page filed`. If they decline, leave no new page.

## Capture

1. When the note belongs on an existing page, append it there, dated.
2. Otherwise append a dated bullet to `wiki/notes.md`. Create that file on first use.
3. Keep a one-liner as a note. Offer to promote it into `wiki/concepts/` or `wiki/entities/` later, or to fold several related notes into a page once they accumulate.
4. Append a `wiki/log.md` line only when capture creates or meaningfully changes a page. A jot on `wiki/notes.md` stays out of the log.

## Digest

1. Read recent `wiki/log.md` entries and the pages updated since the last digest or lint.
2. Summarize what was added, what changed, and which new connections showed up.
3. Suggest 2–3 next steps: a question to explore, a thin page to grow, or a source to find.
4. Offer to file the digest. When the user wants a running record, follow `.agents/skills/weekly-digest/SKILL.md`. Otherwise leave no trace.
