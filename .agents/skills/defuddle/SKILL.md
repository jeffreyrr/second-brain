---
name: defuddle
description: >
  Extract clean Markdown from HTML pages with the Defuddle CLI. Use when
  cleaning a URL or a saved HTML file, before ingest, or on /defuddle.
  When the extract is for this wiki, save it under this folder's raw/.
---

# Defuddle

Use the Defuddle CLI when a web page or saved HTML file should become clean Markdown. It removes navigation, ads, and other page clutter.

The brain root is the directory that contains `CLAUDE.md`. When the extract is for this wiki, write the file under that root: `raw/Clippings/<slug>.md` for an article URL, or a sibling `.md` next to a saved `.html` file. Then file the wiki pages with `ingest` or `url-tweet-ingest`.

Check availability with `defuddle --help`. If it is missing, explain the dependency and offer `npm install -g defuddle`. Do not claim extraction succeeded if the tool is unavailable or returns an error. Do not paste a raw HTML dump into `raw/` to compensate.

From kepano/obsidian-skills (MIT).

## Usage

Always use `--md` for markdown output:

```bash
defuddle parse <url-or-file> --md
```

Save to file:

```bash
defuddle parse <url-or-file> --md -o raw/Clippings/<slug>.md
```

Extract specific metadata:

```bash
defuddle parse <url> -p title
defuddle parse <url> -p description
defuddle parse <url> -p domain
```

## Output formats

| Flag | Format |
|------|--------|
| `--md` | Markdown (default choice) |
| `--json` | JSON with both HTML and markdown |
| (none) | HTML |
| `-p <name>` | Specific metadata property |
