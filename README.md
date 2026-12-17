# Second Brain

**Repo:** [github.com/jeffreyrr/second-brain](https://github.com/jeffreyrr/second-brain)

A portable, self-contained knowledge base your AI assistant maintains for you. Drop in
sources — articles, notes, even past chats — and Claude reads them and keeps a
cross-linked Markdown wiki you fully own: searchable, syncable, and readable in any
editor. **You read it; Claude writes it.** No app, no database, no lock-in — just
Markdown plus a couple of optional Python helpers. Extract the folder anywhere (macOS
or Windows) and point your assistant at `CLAUDE.md`.

## Features

- **Capture & ingest** ([how](#use-it)) — drop files, URLs, or notes; Claude summarizes and cross-links them into pages.
- **Deep research** ([how](#use-it)) — Claude splits the topic into sub-questions, searches the web with source diversity/bias in mind, downloads real sources into `raw/`, ingests them, then files a short synthesis comparing them.
- **Ask & digest** ([how](#use-it)) — cited answers to your questions, plus "what's new" recaps.
- **Health-check** ([how](#use-it)) — finds contradictions, orphans, and gaps. Offers a lint once at the start of a session when the wiki has changed and the last lint was at least 7 days ago.
- **Lifecycle skills** ([how](#use-it)) — `/ingest`, `/query`, and `/lint` in this folder, for this wiki only.
- **Advanced ingestion** ([how](#use-it)) — `/defuddle`, `/url-tweet-ingest`, `/deep-research`, and `/autoresearch` on this wiki.
- **Companion skills** ([how](#use-it)) — `/think`, `/save`, `/spark`, `/canvas`, Obsidian format skills, `/meeting-prep`, `/proposal-sow-draft`, and `/weekly-digest`.
- **Import past chats** ([details](docs/guide.md#import-past-chats)) — pull durable topics from ChatGPT, Claude.ai, and Claude Code exports. Gemini and Perplexity need a JSON conversion or a small file read.
- **Local search** ([details](docs/guide.md#running-the-python-helpers)) — fast BM25 over the whole wiki.
- **Sync & mobile** ([details](docs/guide.md#sync-and-mobile)) — read and capture from any device.
- **Obsidian view** ([details](docs/guide.md#using-obsidian)) — browse the linked graph on desktop or phone.
- **Backups & restore** ([details](docs/guide.md#backups-and-restore)) — timestamped snapshots plus per-file version history.
- **Optional add-ons** ([details](docs/guide.md#optional-add-ons)) — defuddle CLI, qmd search. Canvas and Bases skills are included; viewing them needs Obsidian.

```
raw/            your sources (existing files stay unchanged)
wiki/           the wiki Claude maintains (summaries, entities, concepts, index, log; canvases/ on first canvas)
tools/          search.py, chat_import.py, backup.py — local helpers (need Python; Claude Code)
docs/           guide.md + Obsidian-markdown conventions
.agents/skills/  lifecycle, ingestion, and companion skills
CLAUDE.md       the rulebook Claude follows
```

## Quick setup

Paste this to an assistant that can reach your Google Drive and your skills. It puts the project in `My Drive/second-brain`, adds this repo's skills to your collection, and points your system prompt at that folder's `CLAUDE.md`.

```
I would like to use this second brain project through my Google Drive, can you extract this second-brain project into a second-brain folder in the root of my Google Drive Folder.

https://github.com/jeffreyrr/second-brain

After that is setup I would like to add all of the skills in the repository to my skills collection.

Finally I would like to update my system prompt to reference the CLAUDE.md file in the Google Drive second brain folder. The system prompt should be updated to look like this:
Use the agents file in my Google drive located at `My Drive/second-brain/CLAUDE.md` as the system prompt.
```

Start a new chat after the system prompt is saved. It only takes effect in chats opened afterward.

## Quick update

Paste this when this repository has new skills and your Drive copy should pick them up. It refreshes `My Drive/second-brain` from GitHub, keeps the wiki and raw sources already there, and brings your skills collection in line with `.agents/skills/` in that folder.

```
My second brain project is already in my Google Drive at `My Drive/second-brain`. Please update that folder from the latest version of this repository:

https://github.com/jeffreyrr/second-brain

Keep the wiki pages and raw sources already in that folder. Update the project files, including the skills in `.agents/skills/`, `CLAUDE.md`, `README.md`, `docs/`, and `tools/`.

Then update my skills collection from the skills in that folder. Add any skill from the repository that is missing from my collection. If I already have a copy of one of these skills, replace that copy with the one from the folder. Leave my other skills alone.

My system prompt should stay as it is when it already says this:
Use the agents file in my Google drive located at `My Drive/second-brain/CLAUDE.md` as the system prompt.
If it does not say that, update it to that sentence.
```

Start a new chat afterward only if the system prompt changed. It takes effect in chats opened after it is saved.

## Use it

New here? Just say **`getting started`** and Claude walks you through your first source.

- **Add:** drop a file into `raw/`, say `ingest <filename>` (or `ingest all`).
- **Research:** `deep research <topic>` or `/deep-research` — Claude breaks the topic into sub-questions,
  searches the web, shows you candidate sources (flagging obvious bias), downloads the
  ones you approve into `raw/`, ingests them like any other source, then files a short
  synthesis page comparing findings and noting any gaps. `/autoresearch` is the unattended loop.
- **A link:** paste an X or YouTube URL, or say `/url-tweet-ingest`. It lands as a raw snapshot plus wiki pages. An article URL needs `defuddle` first; see [Optional add-ons](docs/guide.md#optional-add-ons).
- **Capture:** say `remember this: …` — Claude files a quick note for you, no fuss.
- **Ask:** `what does the wiki say about X?` — Claude answers with citations.
- **Catch up:** `what's new?` — a short digest in the chat. `/weekly-digest` files it as `wiki/comparisons/digest-YYYY-MM-DD.md`.
- **Maintain:** `health-check the wiki` or `/lint`. At the start of a session, Claude offers a lint once when the wiki has changed since the last lint and that lint was at least 7 days ago.
- **Skills:** `/ingest`, `/query`, `/lint`, `/defuddle`, `/url-tweet-ingest`, `/deep-research`, `/autoresearch`. What each one does is under [Features](#features).
- **Companion skills:** `/think`, `/save`, `/spark`, `/canvas`, `/weekly-digest`, `/meeting-prep`, `/proposal-sow-draft`, `/json-canvas`, `/obsidian-bases`, `/obsidian-cli`, `/obsidian-markdown`. What each one does is under [Features](#features).
- **Back up:** `back up my brain` — any environment that can run `python3 tools/backup.py` writes a timestamped zip next to this folder. Otherwise compress the folder by hand. Your sync service also keeps per-file history; see [Backups and restore](docs/guide.md#backups-and-restore).
- **Import past chats:** say `ingest my chat history` — Claude groups ChatGPT, Claude.ai, and Claude Code exports by topic and asks which to keep. Gemini and Perplexity need a JSON conversion, or a small file read. See [Import past chats](docs/guide.md#import-past-chats).

> **Tip:** ingest and health-check in a **clean chat session**. A fresh session keeps
> Claude focused on the wiki and avoids dragging in unrelated context from a long chat.

---

Every feature in depth → [`docs/guide.md`](docs/guide.md) · the assistant's full rulebook → `CLAUDE.md`.

## License

MIT — see [`LICENSE`](LICENSE). Reuses MIT-licensed conventions from
[kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) and adapted
skills from [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian).
Attributions are in [`docs/guide.md`](docs/guide.md#optional-add-ons).
