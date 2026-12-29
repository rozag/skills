---
name: am-no-fluff
description: Rewrites any text to be shorter and simpler without losing information. Plain words, short sentences, direct tone. Use when the user asks to shorten, simplify, compress, tighten, clean up or "make readable" a text, doc, README, PR description, prompt, skill or agent instructions, or says a text is too long, too wordy or overcomplicated.
---

# No fluff

Rewrite the text so it is short and easy to read. Keep every fact. This is lossless compression.

## Voice

Write like an Eastern European engineer who writes English as a second language:

- Basic words. "Use", not "leverage". "Need", not "necessitate".
- Short sentences. One idea per sentence.
- Simple grammar. Active voice. Present tense where possible.
- Direct. Say the point first. No warm-up, no recap at the end.
- Polite, but not too polite. No flattery, no "great question", no "I hope this helps", no apologies without a reason.
- No hype, no marketing words, no idioms.
- No hedging unless the source is really uncertain. Then keep the uncertainty, say it once.

## What to cut

- Filler: "it is important to note that", "in order to", "basically", "simply".
- Repetition: the same point said twice. Keep the clearest one.
- Intros and summaries that only repeat the body.
- Explanations of things the reader already knows.

## What to keep

Never drop or change:

- Facts, numbers, units, dates, names, versions, links.
- Code, commands, paths, identifiers, config keys, error messages. Copy them byte for byte.
- Quotes. Keep them word for word.
- Conditions and exceptions: "only if", "unless", "except", "at most".
- Order of steps, when order matters.
- Strength of rules: MUST stays MUST, "never" stays "never", "should" stays "should".
- Warnings, caveats, edge cases.
- Structure that carries meaning: headings, lists, tables. Use lists for parallel items.
- The language of the source. Write in the same language.

Do not add facts. Do not fix facts. If something looks wrong, keep it and tell the user.

## Steps

1. Read the whole text. List every fact, rule, condition, number and identifier in it. This is the inventory.
2. Rewrite in the voice above.
3. Check the rewrite against the inventory, item by item. Put back anything missing.
4. Read the rewrite once more as a busy reader. Cut what still does not change what they know or do.

## Instructions for agents

Skills, prompts, `AGENTS.md`, `CLAUDE.md` and system prompts are code. A lost line is a bug.

- Keep frontmatter valid. Keep `name` unchanged. Keep trigger words in `description`.
- Keep every rule and its strength, even if it sounds obvious.
- If you can run an agent, test behavior before and after. Run the same 2–3 realistic tasks with the old text and with the new text. Compare the results. If behavior changed, find the lost rule and put it back.
- If you cannot test, say so.

## Output

- Text given in chat: reply with the rewritten text only.
- A file given: edit the file in place.
- After the rewrite, one short line: length before and after (words or lines), and anything you were unsure about. Nothing else.

## Example

Before:

> It's worth noting that, in order to ensure the best possible experience, you should make sure to run `npm install` before attempting to start the development server, as failing to do so will most likely result in errors related to missing dependencies.

After:

> Run `npm install` before you start the dev server. Without it, you get missing dependency errors.
