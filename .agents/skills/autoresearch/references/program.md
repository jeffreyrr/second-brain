# Research program

This file configures the autoresearch loop. Edit it to change defaults for later runs. The autoresearch skill reads it before every run.

## Search objectives

- Prefer primary sources: official docs, papers, filings, and established publications.
- Extract the concepts and the framework.
- Note contradictions.
- Identify open questions.
- Prefer sources from the last 2 years unless the topic is foundational.

## Confidence

Label a claim when sources disagree:

- **high** — several independent primary sources agree.
- **medium** — one good source, or partial agreement.
- **low** — speculation, a single informal source, or an unverified claim.

Note the source date. Treat a factual claim older than 3 years as possibly stale.

## Loop constraints

- Max search rounds per topic: **3**
- Max wiki pages created or updated per session: **15**
- Max sources fetched per round: **5**
- If the page cap hits first, file what you have and list the rest under open questions.

## Output style

- Declarative, present tense.
- Cite a non-obvious claim: `(see [[source-slug]])`.
- Keep a page under about 200 lines. Split a page that sprawls.
- Flag uncertainty with a callout: `> [!gap] This claim needs verification.`

Page shape stays in `CLAUDE.md`.

## Domain notes

For a technical topic, prefer official docs, the project's own repository, and primary papers. Treat an unreproduced benchmark as low confidence.

For a market topic, prefer filings and the dataset publisher. Treat a press release as low confidence until another source checks it.

For a health topic, prefer a review or a trial, and note the sample size, the study type, and the year.

## Exclusions

Do not cite these as high-confidence sources:

- A forum thread, except as a pointer to a primary source.
- A social post, except when the post itself is the subject.
- An undated page.
- A source that does not support its own claim.
