---
name: am-design-doc
description: Writes a short software design document with the user. Reads the code first, interviews the user about goals, constraints and trade-offs, then fills the doc section by section. Use when the user asks for a design doc, design document, technical design, RFC, tech spec or architecture proposal, or wants to think through how to build something before coding.
---

# Design doc

A design doc shows how a system will be built and why this design is the best one, given the goals and constraints. It is short: 1–5 pages. It is not an implementation manual.

Treat it like a proof. The reader starts with some knowledge. Each section moves them closer to "yes, this design is right". The reader is never surprised.

## Is a doc worth it?

Check first. A doc pays off when at least one is true:

- The right design is unclear, or people may disagree.
- A wrong choice is expensive to undo: language, storage, public API, data format.
- Several people or teams build or depend on it.
- It runs in production for years.
- It has security, privacy or data-loss risks.

If none is true, say so. Offer a short note instead, or to start coding.

## Process

1. **Find facts yourself.** Read the code, docs, existing designs and issues. Use sub-agents for wide searches. Never ask the user for a fact you can look up.
2. **Create the file early.** It is a Markdown file. Put it where your instructions say docs go, for example a project's `doc/` folder in an agent home. Else, where the project keeps design docs or docs. If there is no such place, ask once and suggest `doc/<name>.md`. Write the skeleton (template below) with what you already know. Mark gaps as `TODO: <what is missing>`. Tell the user the path.
3. **Interview in rounds.** The decisions are the user's. List the open decisions as a tree: each decision unblocks others. Each round, ask every decision whose prerequisites are settled. Give your recommended answer for each. Wait for answers.
4. **Fill sections after each round.** Write the parts the answers settle. If an answer changes an earlier section, update that section now. The doc must never contradict itself.
5. **Repeat** until no decision is open, or the user says to stop. Decisions still open go to "Open issues".
6. **Edit pass.** See "Final check" below.
7. **Hand over.** Give the path and a two-line summary. Status stays `draft` until the user approves.

### How to ask

If you have a tool to ask the user questions (for example `AskUserQuestion` in Claude Code), you MUST use it. Use plain text only if no such tool exists.

- Each question stands on its own: the facts, numbers, file names and trade-offs needed to decide. The user must not need to scroll back. Never point to earlier text by a label like "option B above" or "section 3".
- Give 2–4 concrete options with a one-line trade-off each. Put your pick first, marked "(Recommended)".
- Respect the tool's limits. `AskUserQuestion` takes up to 4 questions per call. Ask more in several calls in the same round.

## What goes in

Ask: what is the penalty for being wrong?

- Expensive to change later → in the doc. Examples: language, storage, data model, public API, service boundaries, sync vs async, who owns what.
- Cheap to change later → leave it out. Examples: names of internal functions, UI details, paging style, timeouts, retry counts. Don't let reviewers spend time on it.
- Settle cheap details yourself. Don't ask about them. Write one into the doc only if a goal or a risk depends on it.

Show APIs and data as short sketches: the key types, fields and calls. No full schemas, no code listings. Pseudocode only for a new algorithm.

## Template

Use only the sections that carry information. Keep their order.

```markdown
# <Short, distinct name>

Author: <name> · Date: <YYYY-MM-DD> · Status: draft | in review | approved | implemented

**Objective:** <one sentence any stakeholder understands>

## Context
<Why now. The problem, with numbers if you have them. What exists today. Earlier attempts. Links to related docs.>

## Goals
- <Outcome, not implementation. "Deploys cause no downtime", not "Add Kubernetes".>

## Non-goals
- <Things a reader could reasonably expect, that we don't do. Not negated goals like "doesn't crash".>

## Design
<Overview first, then detail. A diagram (Mermaid) if more than two parts talk to each other.
Key pieces: components and their responsibilities, data and where it lives, APIs as sketches.
One scenario: a real use, step by step, through the system.
Say which goal each choice serves and what trade-off it makes.>

## Alternatives considered
- **<Option>:** <what it is, why not. 1–3 lines.>

## Risks and concerns
<Only what applies: security (untrusted input, trust boundaries), privacy (what data, who sees it, how long), failure modes and data loss, performance targets with numbers, how we notice it's broken.>

## Plan
- **MVP:** <smallest version that proves the design, with what the user can see or test>
- **Later:** <next steps and nice-to-haves, clearly separate>

## Open issues
- **<Question>:** options <A / B>. Next step: <who decides or what to try>.

## Appendix
<Long calculations, benchmarks, raw data. The body states the result; it must make sense without the appendix.>
```

When an open issue is decided, move it into the right section and drop it from "Open issues".

## Writing rules

- Plain words, short sentences, one idea per paragraph. The reader should be able to sum up each paragraph in one sentence.
- Each statement follows from the ones before it. No facts dumped in random order.
- Answer the obvious objections before the reader asks. "Why not X?" belongs in "Alternatives considered".
- Concrete beats vague: "p95 latency under 200 ms", not "fast".
- Define terms the reader may not know, inline, the first time you use them.
- Don't show off. A design that took weeks to find should look obvious on the page.

## Final check

- [ ] Objective is one sentence. Context explains why now.
- [ ] Every goal is served by something in Design. Nothing in Design serves no goal.
- [ ] Non-goals are real choices, not negated goals.
- [ ] Every rejected alternative has a reason.
- [ ] No contradictions between sections. No `TODO` left: each gap is filled or is an open issue.
- [ ] No full schemas or code. No cheap, reversible details.
- [ ] 1–5 pages. If longer, split the problem into separate docs.
- [ ] Cut every word that doesn't change what the reader knows or decides. A first draft can usually lose 30%.
