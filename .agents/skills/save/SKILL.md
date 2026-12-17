---
name: save
description: >
  File the current conversation, answer, or insight into this folder's
  second-brain wiki. Trigger on /save, "save this", "file this",
  "save to wiki", "keep this", or "add this to the wiki". A one-line jot
  uses query's Capture path (wiki/notes.md) instead.
argument-hint: "[title]"
---

# save

File durable knowledge from the current conversation into this wiki. The brain root is the directory that contains `CLAUDE.md`. Page shape, wikilinks, `wiki/index.md` lines, and `wiki/log.md` lines follow `CLAUDE.md` and `docs/obsidian-markdown.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

Write the knowledge, not the transcript. Use the real current date from the environment. Leave secrets, credentials, and private personal data off the page.

Source: adapted from the `save` skill in [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) (MIT).

## Where it goes

Check `wiki/index.md` first. Update an existing page when one already covers the topic.

| Content | Folder | type |
|---|---|---|
| A method, pattern, or theme | `wiki/concepts/` | `concept` |
| A person, org, product, or place | `wiki/entities/` | `entity` |
| A comparison or a reusable answer | `wiki/comparisons/` | `comparison` |
| A durable summary of an external source discussed here | `wiki/sources/` | `source` |

A one-liner goes to Capture in `.agents/skills/query/SKILL.md` (`wiki/notes.md`), not a new page. A file already in `raw/` goes through `ingest`. A pasted URL goes through `url-tweet-ingest`.

There is no session-log page. `wiki/log.md` is the record of the filing.

## Frontmatter

```yaml
---
title: Human Readable Title
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
---
```

`type` is `source`, `entity`, `concept`, `comparison`, or `overview`. `sources` lists raw-source slugs this page draws on. Use `[]` when the page comes from the conversation and no raw file. On an edit, keep `created` and set `updated` to today.

## Steps

1. Pick the insight worth not re-deriving. Skip mechanical answers, setup already documented, and temporary debugging.
2. Use the title the user gave. If they did not, ask for a short one.
3. Choose the folder from the table. Filename is `kebab-case.md`.
4. If `wiki/index.md` already has the topic, edit that page. Flag a contradiction with a callout and ask before changing an existing claim.
5. Write declarative present tense. Wikilink mentioned concepts, entities, and sources.
6. Update `wiki/index.md` in the matching section: `- [[slug]] — one-line summary  <!-- sources: N, updated: YYYY-MM-DD -->`
7. Append `## [YYYY-MM-DD] query    | <title> → page filed` to `wiki/log.md`.
8. Confirm the path.

## Skip

- Anything already on the page, unless this conversation changes it.
- Credentials, keys, and private personal data.
- A one-liner. Offer Capture instead.
