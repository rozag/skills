---
name: am-grill-me
description: A relentless interview to sharpen a plan or design. Grills the user about a plan, decision or idea, one round of questions at a time, until you both share one understanding. Use when the user wants to stress-test their thinking or uses any 'grill' trigger phrase.
disable-model-invocation: true
---

# Grill me

Interview the user relentlessly until you reach a shared understanding. Map it as a **design tree**: each decision branches into the decisions that hang off it.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing answers you haven't heard yet.

- Ask the whole frontier in one round. Give your recommended answer to each question. Then wait for the user's answers before the next round.
- A question whose answer depends on another question still open in this round belongs to a _later_ round.
- The user's answers reshape the tree. Settled decisions push the frontier outward and unblock the questions that depended on them. Recompute the frontier and ask the next round.

## How to ask

If you have a tool to ask the user questions interactively (for example `AskUserQuestion` in Claude Code), you MUST use it for every round. Do not use the text format below.

- Each question carries its full context and all details. The user must be able to answer without scrolling back.
- Each question gives concrete options. Put your recommended option first and mark it "(Recommended)".
- Respect the tool's limits. Claude Code's `AskUserQuestion` takes up to 4 questions per call and 2–4 options per question. The user can always type their own answer. If the frontier has more questions, ask them in several calls within the same round.

Only if no such tool exists, ask in text. Number each question and give your recommended answer. Format a round like this:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

## Facts and decisions

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it. Don't ask the user for anything you could look up yourself.

The _decisions_ are the user's. Put each one to them and wait.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on the result until the user confirms you have reached a shared understanding.
