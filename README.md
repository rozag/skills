# skills

Agent skills in the [Agent Skills](https://agentskills.io/specification) format.

## Install

```sh
npx skills add rozag/skills                     # pick skills and agents interactively
npx skills add rozag/skills -g -a claude-code   # for Claude Code, in all your projects
```

`-g` installs for your user instead of the current project. `-a` picks the agent, for example `claude-code`, `codex` or `cursor`.

## Skills

- [am-arch-review](skills/am-arch-review/SKILL.md): reviews whether a change fits the system's design: abstractions, boundaries, coupling, simplicity. Same levels as am-code-review.
- [am-code-review](skills/am-code-review/SKILL.md): reviews a change at the code level: bugs, error handling, tests and strict code rules. Levels findings Blocker / Medium / Optional.
- [am-design-doc](skills/am-design-doc/SKILL.md): writes a short software design doc with you: reads the code, interviews you about the decisions, fills the doc section by section. Inspired by [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google), [Write an Effective Design Doc](https://refactoringenglish.com/excerpts/write-an-effective-design-doc/) and [How to Write a Design Document](https://grantslatton.com/how-to-design-document).
- [am-grill-me](skills/am-grill-me/SKILL.md): interviews you in rounds of questions to sharpen a plan or design. Runs only when you type `/am-grill-me`. Inspired by [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) from mattpocock/skills.
- [am-no-fluff](skills/am-no-fluff/SKILL.md): rewrites any text to be shorter and simpler without losing information.
- [am-plan-mode](skills/am-plan-mode/SKILL.md): writes a structured plan with risks and an approval gate before any code changes. Inspired by [plan-mode](https://github.com/espennilsen/pi/tree/main/skills/plan-mode) from espennilsen/pi.
- [am-pr](skills/am-pr/SKILL.md): writes a PR body that is fast to review: a visual summary, before/after evidence, merge danger. Inspired by [pr](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr) from mattpocock/skills and [show-me](https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me) from humanlayer/skills.
- [am-security-review](skills/am-security-review/SKILL.md): reviews a change for security defects: can a less-trusted party do something they must not, because of this change? Traces each finding from attacker input to the operation, tries to refute it, and levels it Blocker / Medium / Optional with one CWE id. Inspired by the security review skills from [Sentry](https://github.com/getsentry/skills/tree/main/skills/security-review), [Cloudflare](https://github.com/cloudflare/security-audit-skill) and [Trail of Bits](https://github.com/trailofbits/skills), and by [Anthropic's security review](https://github.com/anthropics/claude-code-security-review).
