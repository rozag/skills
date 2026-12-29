# skills

Agent skills in the [Agent Skills](https://agentskills.io/specification) format. Users install them with `npx skills add rozag/skills` ([vercel-labs/skills](https://github.com/vercel-labs/skills)).

## Layout

- One skill per folder: `skills/<name>/SKILL.md`. The CLI finds skills there.
- Frontmatter needs `name` and `description`.
  - `name`: lowercase letters, digits and hyphens. It must match the folder name.
  - `description`: at most 1024 characters. Say what the skill does and when to use it. Agents see only this when they decide to load the skill.
- Keep `SKILL.md` under 500 lines. Put long material in `references/` and say when to read it.
- List each skill in `README.md`.

## Testing a skill

- Copy the skill into `<tmp>/.claude/skills/`. Run `claude -p "<plain request>"` there, without naming the skill.
- Check that it triggers: add `--output-format stream-json --verbose`, then grep the output for `"name":"Skill"`.
- If the skill rewrites agent instructions, run the same task with the old and the new text. Compare the results.
