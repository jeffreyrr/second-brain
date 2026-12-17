---
name: think
description: >
  Apply the 10-principle thinking loop
  (OBSERVE-OBSERVE-LISTEN-THINK-CONNECT-CONNECT-FEEL-ACCEPT-CREATE-GROW)
  to a non-trivial problem. Trigger on /think, "think this through",
  "10-principle review", "deep think", "walk this through", or
  "am I thinking about this right". This skill does not write files.
argument-hint: "<problem>"
---

# think

A discipline for a decision that is new or hard to undo. Walk the ten stages in order on the first pass, then loop back when new information shows up. The brain root is the directory that contains `CLAUDE.md`. This skill does not create or edit files. If a lesson should be kept, hand it to `.agents/skills/save/SKILL.md` after stage 10.

Source: adapted from the `think` skill in [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) (MIT).

## The 10 principles

### 1. OBSERVE (external)

Look at the inputs before solving. Read the code, the pages, the log, and the user's words. Do not jump from the first symptom to a fix.

### 2. OBSERVE (internal)

Name the bias before scoring: ownership, ship-it, familiarity, anchoring. Noting it contains it.

### 3. LISTEN

Use the user's exact phrasing. Read the failure message before guessing the failure mode. A missing voice is data.

### 4. THINK

Break the problem into constraints, invariants, and blast radius. Name alternatives. Name the cheapest experiment that would prove the current idea wrong.

### 5. CONNECT (lateral)

Ask where the same pattern shows up nearby, and which unrelated domain already solved a similar shape.

### 6. CONNECT (system)

Check callers, conventions, and docs that a local change can break.

### 7. FEEL

Ask how this lands for the person who hits it the first time: names, errors, and the moment they are in.

### 8. ACCEPT

Keep the honest verdict. Do not raise a score or soften a constraint to please anyone. Release sunk cost.

### 9. CREATE

Produce the smallest artifact that carries the decision. If the inputs are not enough, return to an earlier stage.

### 10. GROW

Say what worked, what to do differently, and where the lesson should live so it does not have to be derived again. In this wiki, that home is a page via `save`, or the Lint operation in `CLAUDE.md` when the lesson is about the wiki as a whole.

## When to use it

Use it for an architectural choice, an ambiguous request, an audit, a post-mortem, or a "should this ship" moment.

Skip it for a one-line fix, a lookup, or a decision that has already moved through these stages.

## Stage prompts

Answer these before the next stage.

1. OBSERVE (external): What are the raw inputs? What was read in full, skimmed, or assumed? What is surprising before interpretation?
2. OBSERVE (internal): What outcome is hoped for? What would a fresh reader question? Does the confidence match the evidence?
3. LISTEN: Quote the request. What was not said? Whose voice is missing?
4. THINK: What are the first principles? What alternative is still unexamined? What experiment would disprove this?
5. CONNECT (lateral): Where else does this pattern exist? What metaphor makes the choice clear?
6. CONNECT (system): What must change upstream or downstream? What new failure does integration add?
7. FEEL: How does this land in use? Does intuition disagree with the data?
8. ACCEPT: What is the honest tier? What sunk cost should be released?
9. CREATE: What is the smallest artifact? Is it time to ship, or to loop back?
10. GROW: What worked? What changes next time? Where is the lesson stored?

## Anti-patterns

- Skipping internal observation, then answering with unexamined confidence.
- Padding a verdict.
- Shipping with no note of what the next cycle should learn.
- Staying in analysis and never producing the artifact.
- Writing all ten stages for a one-line fix.

## After the loop

- Keep a durable insight with `.agents/skills/save/SKILL.md`.
- When the question needs sources outside the wiki, `.agents/skills/autoresearch/SKILL.md` or `.agents/skills/deep-research/SKILL.md` is the search step. `deep-research` waits for approval. `autoresearch` does not.
