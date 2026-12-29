# skills

My agent skills. They follow the [Agent Skills](https://agentskills.io/specification) format.

## Install

```sh
npx skills add rozag/skills                       # pick skills interactively
npx skills add rozag/skills --list                # list skills, install nothing
npx skills add rozag/skills --skill am-no-fluff # install one skill
```

Add `-g` to install for your user, not the project.

## Skills

- [am-no-fluff](skills/am-no-fluff/SKILL.md): rewrites any text to be shorter and simpler without losing information.

## Add a skill

Create `skills/<name>/SKILL.md`. The `name` in its frontmatter must match the folder name.
