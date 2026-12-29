# skills

Agent skills in the [Agent Skills](https://agentskills.io/specification) format. Users install them with `npx skills add rozag/skills` ([vercel-labs/skills](https://github.com/vercel-labs/skills)).

## Layout

- One skill per folder: `skills/<name>/SKILL.md`. The CLI finds skills there.
- Every skill name starts with `am-` (Alexey Mileev), so it doesn't clash with other installed skills.
- Skills are isolated. A skill never loads, calls or needs another skill. Copy the content in instead.
- Frontmatter needs `name` and `description`.
  - `name`: lowercase letters, digits and hyphens. It must match the folder name.
  - `description`: at most 1024 characters. Say what the skill does and when to use it. Agents see only this when they decide to load the skill.
- Keep `SKILL.md` under 500 lines. Put long material in `references/` and say when to read it.
- List each skill in `README.md`, sorted by skill name.

## Vendoring a skill

- Copy the upstream skill into `skills/am-<name>/` and flatten its dependencies into it.
- Shorten it with `am-no-fluff`. Behavior must stay the same.
- Copy only what the skill needs, usually just `SKILL.md`. No license, credits or agent-specific files.
- Credit the source in the skill's `README.md` line: "Inspired by [name](link) from owner/repo."

## Testing a skill

- Copy the skill into `<tmp>/.claude/skills/`. Run `claude -p "<plain request>"` there, without naming the skill.
- Check that it triggers: add `--output-format stream-json --verbose`, then grep the output for `"name":"Skill"`.
- If the skill rewrites agent instructions, run the same task with the old and the new text. Compare the results.
