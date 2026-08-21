# Agent instructions — maintaining this repo's own docs

Scope: this file governs work **on the second-brain project itself** — changes to
`CLAUDE.md`, `tools/`, `docs/`, or the repo's structure. It does not apply to routine
wiki content work (ingesting sources, answering queries, linting) — that's `CLAUDE.md`'s
job, aimed at the end user of the wiki, not at whoever is developing this scaffolding.

## The rule

`README.md` and `RECREATE_PROMPTS.md` are **derived artifacts** of `CLAUDE.md` (and,
less often, `tools/` or `docs/`). Whenever a change to this project adds, removes, or
meaningfully alters a feature or operation — a new trigger phrase, a changed step in an
existing operation, a new file/folder convention, a new tool, a changed log-line or
frontmatter format — treat the change as incomplete until both derived files are updated
in the same pass. Don't wait to be asked a second time.

**Update `README.md` when:**
- A feature is added/changed/removed → update the **Features** bullet list and its
  linked anchor.
- A trigger phrase or its behavior changes → update the matching bullet under **Use it**.
- A new top-level folder or file convention is introduced → update the folder-layout
  code block.
- A new external project/license is reused → update the **License** section.

**Update `docs/guide.md` when:**
- The feature needs more than a one-line explanation (the existing pattern: each
  optional/advanced topic gets its own `##` section ending in a literal, copy-pasteable
  `**Prompt:**` block). Simple features that fit in one README bullet don't need a
  guide section — follow the existing precedent (e.g. Deep research has no guide.md
  section; chat import and backups do) rather than adding one by default.

**Update `RECREATE_PROMPTS.md` when:**
- Any change lands that isn't purely internal (i.e. it would change what a fresh agent
  produces if it recreated this repo from scratch). Append a new numbered step, in
  the order it actually happened, with the **literal prompt** that would reproduce the
  change — not a placeholder, not a summary. Keep it self-contained: someone should be
  able to run just that one prompt against the already-recreated repo and get the same
  result.
- Update the intro line's count ("Run these N against a fresh agent session…") to match
  the new step count.
- One-off, purely local fixes that don't reflect a repeatable design decision (typo
  fixes, formatting) don't need a new step — use judgment; when in doubt, add it.
- Genuinely optional/on-demand setup (not part of the base build, run only when a user
  wants it) goes under the **Add-ons** section at the bottom instead of a numbered step —
  follow the existing defuddle/Canvas/qmd examples.

## After making the edits

Do a quick consistency pass across `README.md`, `RECREATE_PROMPTS.md`, `docs/guide.md`,
and `CLAUDE.md`:
- Cross-references and anchors (`[how](#use-it)`, links to `docs/guide.md#section`)
  still resolve.
- Terminology matches (operation names, trigger phrases, file/folder names) across all
  four files — a rename in one is a rename everywhere.
- Numbered/counted references (step counts in `RECREATE_PROMPTS.md`, feature counts if
  any) are still accurate.

If a change is ambiguous about which of these files it touches, err toward updating
more rather than fewer — a stale README or an incomplete recreation-prompt history is a
worse failure mode here than a redundant edit.
