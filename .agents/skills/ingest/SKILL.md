---
name: ingest
description: >
  File a source into this folder's second-brain wiki. Use for a file in raw/,
  a saved HTML page, "ingest all", batch catch-up, or chat-history ingest.
  Trigger on /ingest, "ingest", "ingest <filename>", "ingest all",
  "process everything", or "ingest my chat history". A pasted URL is
  url-tweet-ingest. "deep research" is deep-research. An unattended
  research loop is autoresearch.
---

# ingest

The brain root is the directory that contains `CLAUDE.md`. Read and write this repository's `wiki/` only. Page shape, wikilinks, citations, `wiki/index.md` lines, and `wiki/log.md` lines follow `CLAUDE.md` and `docs/obsidian-markdown.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

Existing files in `raw/` stay as they are. New snapshots may be added: a sibling `.md` for one saved HTML article, `raw/Clippings/`, `raw/social/`, and `raw/youtube/` from `url-tweet-ingest`, and `raw/research/<topic-slug>/` from `deep-research`. Leave chat exports outside this folder. Leave secrets, credentials, and private personal data off every page.

Use the real current date from the environment for `created`, `updated`, and log lines.

A file under `raw/` (except `raw/README.md`) is processed once `wiki/sources/<slug>.md` exists.

## Route

- One named file, or `/ingest <filename>`: **Single source**. Discuss takeaways before writing, unless the user asked for an unattended batch.
- `ingest all` / `process everything`, or several new files at once: **Ingest all**.
- One saved `.html` article: follow the `defuddle` skill, then **Single source**. Large HTML chat exports go to **Chat history**.
- One pasted `http` or `https` URL: follow `.agents/skills/url-tweet-ingest/SKILL.md`.
- `deep research` / `research this`: follow `.agents/skills/deep-research/SKILL.md`.
- `autoresearch`, `research and file`, or `build a wiki on`: follow `.agents/skills/autoresearch/SKILL.md`.
- `ingest my chat history`: **Chat history**.
- A nearly empty wiki, or `getting started`: follow **Beginner guidance** in `CLAUDE.md`, then offer to ingest the first source.

## Single source

1. Read the raw source fully.
2. Discuss key takeaways and ask what to emphasize.
3. Write `wiki/sources/<slug>.md` (kebab-case, mirroring the source).
4. Update or create the `wiki/entities/` and `wiki/concepts/` pages it touches. Wikilink them. Flag a contradiction with a callout. Ask before changing an existing claim.
5. Update `wiki/overview.md` when the big picture shifts.
6. Update `wiki/index.md`.
7. Append one `wiki/log.md` line: `## [YYYY-MM-DD] ingest   | Source Title`.
8. Report the pages touched.

## Ingest all

1. List `raw/` recursively, drop `README.md`, and list files with no matching `wiki/sources/<slug>.md`. Show the list and the count.
2. Process each file with **Single source**. Keep per-file discussion lighter unless the user wants depth. Still write full pages and cross-links.
3. Append that file's `wiki/log.md` line immediately after finishing it, before starting the next file.
4. Summarize files processed, pages created or updated, and anything skipped, with the reason.

Default to one source at a time. Use ingest all for unattended catch-up.

## HTML

For one saved `.html` article, follow the `defuddle` skill and write a sibling `.md`, then run **Single source** on that markdown. If the page is small and clean, read the HTML directly.

## Chat history

Read the export where it already sits.

1. Confirm the path, or offer `~/.claude/projects/**/*.jsonl`. Ask before scanning local Claude Code sessions.
2. Run `python3 tools/chat_import.py index <path> --json`. Do not load the raw export into context. On Windows, use `python` when that is the installed command.
3. Cluster by topic. Present groups with counts and a few example titles.
4. Ask which groups to keep. Recommend skipping one-off chats.
5. For each chosen group, run `python3 tools/chat_import.py show <path> <id>` and file only the distilled pages. Set `sources: [chat-export]` (or the provider name). Update `wiki/index.md` and append `## [YYYY-MM-DD] ingest | chat history: <grouping> (N chats)`.
6. Leave credentials, keys, and personal data out of the pages.

Per-provider export steps are in `docs/guide.md`. Prefer JSON or JSONL.

## Done

Report which pages changed. Each source has its own log line, written before the next file starts.
