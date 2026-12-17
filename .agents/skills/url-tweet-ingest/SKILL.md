---
name: url-tweet-ingest
description: >
  Ingest one X/Twitter URL, YouTube URL, or web article into this folder's
  second-brain wiki. Use when someone pastes a status link, a YouTube link,
  or an article URL and wants it in this wiki. Trigger on /url-tweet-ingest,
  "ingest this URL", "save this tweet", "file this article", or a bare https
  URL that should become a wiki source. A file already in raw/ uses ingest.
argument-hint: "<url>"
---

# url-tweet-ingest

The brain root is the directory that contains `CLAUDE.md`. One URL becomes a new raw snapshot, a `wiki/sources/` page, at least one `wiki/entities/` page, an index line, and a log line. Page shape follows `CLAUDE.md` and `docs/obsidian-markdown.md`. If this skill and `CLAUDE.md` disagree, follow `CLAUDE.md` and update this skill.

This path files without a discussion round. A named file already in `raw/` uses the `ingest` skill.

Use the real current date from the environment. Leave tokens, cookies, and credentials out of the raw snapshot and the wiki page. Do not edit a raw file after it is written.

## Where the raw snapshot goes

| URL | Raw file |
| --- | --- |
| `x.com/*/status/*` or `twitter.com/*/status/*` | `raw/social/x-<handle>-<id>.md` |
| YouTube watch, shorts, or `youtu.be` | `raw/youtube/yt-<id>.md` |
| Any other `http` or `https` article | `raw/Clippings/<slug>.md` |

Prepend this provenance header to the raw file:

```yaml
---
title: Page Title
url: https://...
fetched: YYYY-MM-DD
---
```

## Steps

1. Derive the slug from the handle and status id, the video id, or the article title. If `wiki/sources/<slug>.md` already exists, stop and say it is already ingested.
2. Article: run `defuddle parse "<url>" --md -o raw/Clippings/<slug>.md`. If defuddle is missing, follow the `defuddle` skill and write nothing until it works.
3. X or Twitter: fetch the public post text. A public API such as `https://api.fxtwitter.com/<handle>/status/<id>` is enough. Write the author, the url, and the post text into the raw snapshot. Do not send cookies or tokens.
4. YouTube: write a metadata snapshot with the title, channel, and url. If `yt-dlp` is on the path, include the captions. A downloaded media file is optional.
5. Write `wiki/sources/<slug>.md` and `wiki/entities/<author-or-site>.md` with `CLAUDE.md` frontmatter. Wikilink them. Update any concept page the source clearly touches.
6. Update `wiki/index.md`. Append `## [YYYY-MM-DD] ingest   | <title>`.
7. If the new page contradicts an existing claim, flag it with a callout and ask before changing the older claim.
8. Update `wiki/overview.md` only when the big picture shifts.

## Failure

A missing defuddle on a web URL, or a failed fetch, writes nothing. Say what failed. Do not paste raw HTML into `raw/`.
