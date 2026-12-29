# skills

Agent skills in the [Agent Skills](https://agentskills.io/specification) format.

## Install

```sh
npx skills add rozag/skills                     # pick skills and agents interactively
npx skills add rozag/skills -g -a claude-code   # for Claude Code, in all your projects
```

`-g` installs for your user instead of the current project. `-a` picks the agent, for example `claude-code`, `codex` or `cursor`.

## Skills

- [am-no-fluff](skills/am-no-fluff/SKILL.md): rewrites any text to be shorter and simpler without losing information.
