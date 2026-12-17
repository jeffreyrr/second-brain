# Second Brain — Recreation Prompts (exact, for this repo)

These are the literal prompts, in the order actually run (matching this repo's
git history), that produced everything in this repository — no placeholders.
Run these sixteen against a fresh agent session in an empty directory and you get
this exact project back.

## 0 — wire CLAUDE.md into the system prompt pipeline

```
Add this line to my assistant's system prompt / custom instructions:

At the start of every session, read and follow "/Users/jeffreyrogiers/Library/CloudStorage/GoogleDrive-jeffrey@equis.capital/My Drive/second-brain/CLAUDE.md" — it configures you as the maintainer of my second-brain wiki.

Start a new chat afterward — it only takes effect in chats opened after this is saved.
```

## 1 — scaffold the wiki (README, index.md, log.md, raw/README.md, Obsidian conventions)

```
Bootstrap a portable, AI-maintained Markdown wiki called a second brain at the
current directory.

Create this structure:

raw/ — immutable sources only (the assistant never edits or deletes these);
add raw/README.md explaining the ingest trigger.
wiki/index.md — catalog of every page, one line each:
- [[slug]] — summary  <!-- sources: N, updated: YYYY-MM-DD -->
grouped under empty Overview/Sources/Entities/Concepts/Comparisons sections.
wiki/log.md — append-only timeline, one line each:
## [YYYY-MM-DD] <op> | ...
seeded with a real-dated init entry noting what was scaffolded.
docs/obsidian-markdown.md — a terse cheat sheet (wikilinks, embeds, callouts,
frontmatter properties, tags, highlight/math/mermaid/footnote syntax),
crediting kepano/obsidian-skills (MIT), closing with a rule against
Obsidian-plugin-only syntax so pages stay portable in any editor.
README.md — pitch it as "you read it, Claude writes it": a one-paragraph
pitch, a linked feature list (capture & ingest, ask & digest, health-check,
chat-history import, local search, sync/mobile, Obsidian view, backups,
optional add-ons), the folder layout, the one-line system-prompt setup
instructions with macOS/Windows copy-path steps, and example trigger phrases
for every operation.
.gitignore — the usual OS/editor cruft plus Python.

Don't create wiki/sources/, wiki/entities/, wiki/concepts/, or
wiki/comparisons/ yet — those are created on first use, not scaffolded empty.
```

## 2 — write CLAUDE.md and docs/guide.md

```
Write CLAUDE.md: the rulebook for this second-brain wiki. Define the
assistant's role as maintainer (reads sources, writes wiki pages, keeps them
consistent — not a generic chat assistant). Three layers — raw/ (immutable
sources), wiki/ (sources/, entities/, concepts/, comparisons/, index.md,
log.md, overview.md, owned by the assistant), and CLAUDE.md itself, co-evolved
with me. Pages use kebab-case filenames, YAML frontmatter (title, type,
created, updated, sources), [[wikilinks]], citations, no orphans. Define
trigger-phrase operations: ingest one file, ingest all (unprocessed-set loop,
log each file immediately so an interrupted run resumes cleanly), ingest chat
history (index previews in place, cluster by topic, write only approved
clusters, never copy the raw export into the folder), capture (dated
notes.md bullet or append to an existing page), query (cited answer, offer to
file it), digest (recap recent log.md activity), backup (run a script or give
manual steps), lint (propose fixes, apply only on confirmation; self-nudge
once per session only if the wiki changed since the last lint AND 7+ days
passed since the last lint-or-decline, logged as such to silence the nudge).
Point the syntax rules at docs/obsidian-markdown.md.

Also write docs/guide.md, overflow detail beyond the README: sync/mobile
behavior (capture and read anywhere, maintain from a computer only), backups
and restore (per-file version history via the sync provider, plus a full zip
snapshot), importing past chats per provider (Claude/ChatGPT/Gemini/
Perplexity export steps), using Obsidian, running the Python helpers, and
optional add-ons (web clipper, Obsidian Canvas/Bases, search upgrade) — each
ending in a literal copy-pasteable "Prompt:".
```

## 3 — add tools/search.py and tools/backup.py

```
Write tools/search.py: dependency-free BM25 search over markdown files in
wiki/, locating wiki/ relative to the script's own path so it works from any
cwd. CLI: search.py "query", -n N, --wiki PATH, --self-test. Classic BM25
(k1=1.5, b=0.75) over lowercase alphanumeric tokens, positive-scoring results
only, sorted descending.

Also write tools/backup.py: dependency-free CLI to zip the brain folder into
a timestamped snapshot outside itself. CLI: backup.py, backup.py <dest-dir>,
--self-test. Same-day reruns increment (_02, _03, …) instead of overwriting;
archive only the brain folder, preserving its name as the top-level zip entry.

Wire both into CLAUDE.md's Operations section, and note in README/guide that
these need a code-execution environment (Claude Code) — a plain filesystem
connector falls back to reading index.md directly instead of running search.
```

## 4 — add tools/chat_import.py

```
Write tools/chat_import.py: dependency-free CLI to index and selectively
extract LLM chat exports, so the assistant can ingest only the useful ones
without loading a whole export into context. Support ChatGPT's and Claude.ai's
conversations.json and Claude Code's local session .jsonl files. CLI:
index <path> [--json] (title/date/size/preview per conversation, never full
text), show <path> <id> (full transcript of one chosen conversation),
--self-test. Normalize epoch or ISO dates to YYYY-MM-DD.

Wire the "ingest my chat history" operation (index → cluster by topic → ask
which to keep → distill only approved clusters, never store the raw export)
and its per-provider export steps into CLAUDE.md and docs/guide.md.
```

## 5 — add LICENSE and README license note

```
Add an MIT LICENSE file for this repo, and a short License section at the
bottom of README.md crediting kepano/obsidian-skills for the Obsidian-markdown
conventions this wiki reuses.
```

## 6 — strengthen Deep research with sub-question decomposition and a synthesis pass

```
Update the Deep research operation in CLAUDE.md, borrowing a few ideas from a
rigorous "deep research" prompt style (Gemini's) without turning this into a
heavyweight formal-report tool — keep the wiki's terse, cross-linked page
style. Add: (1) before searching, break the topic into 2-5 justified
sub-questions that together cover it, skipped for narrow single-fact lookups;
(2) search per sub-question with varied phrasing, favoring a diverse mix of
source types over many results from one type; (3) when shortlisting
candidates for the user to approve, flag obvious slant (vendor content,
opinion, single preprint) so the pick is bias-aware; (4) after the normal
per-source ingest, file one short comparisons/research-<topic-slug>.md
synthesis tying the batch together — a compact source table (source /
sub-question / key finding / bias note), explicit notes where sources
conflict and why, and a list of remaining gaps as candidate follow-up
research/lint items — cross-linked from overview.md, skipped for
single-source lookups. Update the research log-line format to optionally end
"→ synthesis filed". Then update README.md's Deep research feature bullet and
Research use-it bullet to reflect the new sub-question/bias/synthesis
behavior, and add this exact step as a new numbered entry in
RECREATE_PROMPTS.md.
```

## 7 — add .agents/AGENTS.md to keep README and RECREATE_PROMPTS.md in sync

```
Add a project-level .agents/AGENTS.md. Its scope is maintaining this repo's own
docs (README.md, RECREATE_PROMPTS.md, docs/guide.md) as derived artifacts of
CLAUDE.md/tools/docs — distinct from CLAUDE.md itself, which governs routine
wiki content work for the end user. Rule: whenever a change to this project
adds, removes, or meaningfully alters a feature/operation (trigger phrase,
operation step, file/folder convention, tool, log-line or frontmatter format),
treat it as incomplete until README.md's Features list, Use-it bullets,
folder-layout block, and License section are updated as needed; docs/guide.md
gets a new section only when the feature needs more than a one-line
explanation, following its existing per-topic "Prompt:" pattern; and
RECREATE_PROMPTS.md gets a new numbered step, in actual chronological order,
with the literal reproducing prompt (not a placeholder) plus an updated step
count in the intro line — unless the change is a one-off local fix with no
repeatable design decision, or is genuinely optional/on-demand setup, which
goes under the Add-ons section instead. End with a cross-reference consistency
pass across all four files (anchors, terminology, counts).
```

## 8 — add this folder's ingest, query, and lint skills

```
Add this repository's own second-brain lifecycle skills under
.agents/skills/ingest, .agents/skills/query, and .agents/skills/lint.
Base them on CLAUDE.md in this folder. Do not create or edit skills outside
this repository.

ingest runs Ingest, HTML conversion, Ingest all, Ingest chat history, and
Deep research. query runs Query, Capture, and Digest. lint runs Lint,
including the weekly nudge. Each skill resolves the brain root as the
directory that contains CLAUDE.md, writes only this wiki, and defers to
CLAUDE.md for page shape, index lines, and log lines.

Point CLAUDE.md at .agents/skills/. Update README.md's Features list, Use-it
bullets, and folder-layout block. Append this step to RECREATE_PROMPTS.md
and bump the intro step count.
```

## 9 — add the advanced ingestion skills

```
Add this repository's own advanced ingestion skills under .agents/skills/,
based on the llm-wiki ingest family, and do not edit skills outside this
repository. Leave Pocket and Instagram saves out; those pipelines are personal.

defuddle extracts clean Markdown with the Defuddle CLI and, for this wiki,
writes under raw/. url-tweet-ingest files one X, YouTube, or article URL as
a new raw snapshot (raw/social/, raw/youtube/, or raw/Clippings/) plus
wiki/sources and wiki/entities pages, with no discussion round.
deep-research is the gated multi-hop pass: shortlist, user approves, save
under raw/research/, ingest, file the synthesis in CLAUDE.md. autoresearch
is the unattended loop, with limits in references/program.md, and it files
this wiki only.

Point the ingest skill's URL, deep-research, and autoresearch routes at
those skills. Update CLAUDE.md, README.md (features, Use it, folder layout),
raw/README.md, and the defuddle / URL section of docs/guide.md. Append this
step and bump the intro step count.
```

## 10 — add the Google Drive quick-setup prompt to the README

```
Add this as a quick and easy setup documentation for the README.md:

I would like to use this second brain project through my Google Drive, can you extract this second-brain project into a second-brain folder in the root of my Google Drive Folder.

https://github.com/jeffreyrr/second-brain

After that is setup I would like to add all of the skills in the repository to my skills collection.

Finally I would like to update my system prompt to reference the CLAUDE.md file in the Google Drive second brain folder. The system prompt should be updated to look like this:
Use the agents file in my Google drive located at `My Drive/second-brain/CLAUDE.md` as the system prompt.
```

## 11 — add the companion skills that were still only in the personal vault

```
Add the missing skills to this project, under .agents/skills/, and do not
edit skills outside this repository. Leave Instagram saves and Pocket out.

Copy json-canvas, obsidian-bases, obsidian-cli, and obsidian-markdown,
including their references, from kepano/obsidian-skills (MIT). Wiki pages
still follow CLAUDE.md and docs/obsidian-markdown.md.

Rewrite think, save, spark, and canvas so the brain root is the directory
that contains this CLAUDE.md. think does not write files. save uses this
schema's frontmatter, index line, and a query log line; a one-liner stays
Capture. spark is read-only. canvas writes wiki/canvases/ and
wiki/canvases/attachments/, with relative paths only, and defers format
questions to json-canvas. Adapt them from AgriciDaniel/claude-obsidian (MIT).

Rewrite meeting-prep, proposal-sow-draft, and weekly-digest as portable
procedures. Do not copy client rooms, rates, or scripts this repo does not
have. meeting-prep briefs from pages already here and does not invent
owners. proposal-sow-draft leaves rates blank unless the wiki states them
and does not send anything. weekly-digest files
wiki/comparisons/digest-YYYY-MM-DD.md from the last 7 days of wiki/log.md.
The read-only recap stays the Digest section of query.

Point query's filed digest at weekly-digest. Update CLAUDE.md, README.md
(features, Use it, folder layout, license), and the Canvas/Bases section
of docs/guide.md. Append this step and bump the intro step count.
```

## 12 — add the Google Drive skill-update prompt to the README

```
Add this to the README, after the Quick setup section, as the prompt that
updates an existing Google Drive second brain with new skills from this
repository:

My second brain project is already in my Google Drive at `My Drive/second-brain`. Please update that folder from the latest version of this repository:

https://github.com/jeffreyrr/second-brain

Keep the wiki pages and raw sources already in that folder. Update the project files, including the skills in `.agents/skills/`, `CLAUDE.md`, `README.md`, `docs/`, and `tools/`.

Then update my skills collection from the skills in that folder. Add any skill from the repository that is missing from my collection. If I already have a copy of one of these skills, replace that copy with the one from the folder. Leave my other skills alone.

My system prompt should stay as it is when it already says this:
Use the agents file in my Google drive located at `My Drive/second-brain/CLAUDE.md` as the system prompt.
If it does not say that, update it to that sentence.

Introduce it the same way as Quick setup: one sentence on what the paste does, then the prompt, then the note to start a new chat only if the system prompt changed. Append this step and bump the intro step count.
```

## 13 — drop the path-based Setup section and rename Update skills

```
In README.md, remove the Setup section (the absolute-path system-prompt line
and the macOS/Windows copy-path steps). Keep Quick setup. Rename the
Update skills heading to Quick update and leave that prompt as it is.
Point the opening line of docs/guide.md at quick setup. Append this step
and bump the intro step count.
```

## 14 — correct the six Use it lines that overclaimed

```
In README.md Use it, correct these six lines and leave the rest:

A link: an X or YouTube URL, or /url-tweet-ingest, becomes a raw snapshot
plus wiki pages. An article URL needs defuddle first.

Catch up: what's new? stays in the chat. /weekly-digest files
wiki/comparisons/digest-YYYY-MM-DD.md.

Maintain: health-check the wiki or /lint. The nudge is once at the start
of a session, and only when the wiki changed since the last lint and that
lint was at least 7 days ago.

Skills and Companion skills: list the slash phrases and point at Features
for what each one does.

Back up: any environment that can run python3 tools/backup.py writes the
timestamped zip. Otherwise compress the folder by hand.

Import past chats: the indexer groups ChatGPT, Claude.ai, and Claude Code.
Gemini and Perplexity need a JSON conversion, or a small file read.

Append this step and bump the intro step count.
```

## 15 — align the Features health-check and import lines

```
In README.md Features, align these two lines with Use it:

Health-check finds contradictions, orphans, and gaps. It offers a lint
once at the start of a session when the wiki has changed and the last
lint was at least 7 days ago.

Import past chats pulls durable topics from ChatGPT, Claude.ai, and
Claude Code exports. Gemini and Perplexity need a JSON conversion or a
small file read.

Append this step and bump the intro step count.
```

---

## Add-ons (not part of the build history — run on demand when needed)

```
Set up defuddle for web capture: check Node.js is installed, run
npm install -g defuddle, then defuddle parse "<url-or-file.html>" --md -o
raw/<slug>.md to save cleaned markdown into raw/, and ingest it.
```

```
Create a canvas for this wiki: follow .agents/skills/canvas/SKILL.md and
write wiki/canvases/. View it in Obsidian.
```

```
Upgrade the wiki's search to qmd: install the qmd CLI, index wiki/, verify
it returns results, then update the Search tool section of CLAUDE.md to call
qmd instead of tools/search.py.
```
