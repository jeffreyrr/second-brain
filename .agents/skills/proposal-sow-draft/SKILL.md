---
name: proposal-sow-draft
description: >
  Draft a statement of work or proposal skeleton from a wiki page the user
  names, plus notes already in the conversation. Trigger on
  /proposal-sow-draft, "draft a SOW", "draft a proposal", or
  "price this engagement". Leave rates blank unless the wiki states them.
  Do not send anything. File the draft only when asked.
argument-hint: "<wiki page>"
---

# proposal-sow-draft

The draft is a skeleton. It is not an offer. The brain root is the directory that contains `CLAUDE.md`.

## Input

A wiki page the user names, plus opportunity notes already in the conversation. Read that page and the pages it links.

## Output

A skeleton with these sections: buyer, problem, approach, deliverables, out of scope, milestones, pricing, assumptions. Each section is filled only from the named page or from notes the user just gave. Anything else is `unknown`.

Pricing stays blank unless the wiki states a number. A number the wiki states is quoted and cited. It is not turned into a new price.

## Steps

1. Read `wiki/index.md` and the named page. If the page is missing, ask which page to use.
2. Draft the skeleton in the chat.
3. Stop. The user confirms before the draft is sent, priced, or treated as a decision.
4. File it only when the user asks. Then follow `.agents/skills/save/SKILL.md` and use `type: comparison`.

## Guardrails

- Do not invent a rate, a legal entity, a milestone date, or a contract term.
- Do not email, invoice, or update an external system from this skill.
- Liability or intellectual property gets one line: a person should review it. Do not draft that clause as if it were legal advice.
- Do not file an unconfirmed draft as a decision.
