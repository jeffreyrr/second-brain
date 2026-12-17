---
name: spark
description: >
  Report recurring themes across recently touched pages in this folder's
  wiki. Read-only. Trigger on /spark, "what's emerging", "what patterns
  are forming", "surface recent themes", or "what am I circling".
  It does not create or edit pages.
argument-hint: "[days]"
---

# spark

Scan pages touched recently for a phrase or question that keeps returning and does not have a page yet. Report the clusters. Stop there.

The brain root is the directory that contains `CLAUDE.md`. Read this repository's `wiki/` only. Do not create, edit, or stub any page.

Inspired by Mart Kempenaar's `/spark` note in [Obsidian + Claude Code](https://medium.com/@martk/obsidian-claude-code-the-claude-code-skills-that-make-your-vault-feel-alive-4ec05a1ec1e6). Rewritten for this wiki.

## Steps

1. Window is the last 14 days unless the user names another. From the brain root, run `git log --since="14 days ago" --name-only -- wiki/`. If that is empty or git is unavailable, use the dated headings at the tail of `wiki/log.md`.
2. Read the touched pages. Skip `wiki/index.md` and `wiki/log.md`.
3. Keep a term that appears as plain text, not already a `[[wikilink]]`, in two or more of those files, or three or more times in one file, and that is not already a page under `wiki/concepts/`, `wiki/entities/`, `wiki/sources/`, `wiki/comparisons/`, or `wiki/overview.md`. Prefer a multi-word phrase or a proper noun.
4. Report the strongest 3–5 clusters: a name, the pages, and one line on what the connection might be. If none clear that bar, say nothing is coalescing yet.
5. Ask whether any cluster should become a page. If the user says yes, hand off to `.agents/skills/save/SKILL.md`. This skill's job ends at the report.

## Skip

- A term that already has a page.
- Repetition inside a single page with no second page.
- A generic word with no shared referent.
