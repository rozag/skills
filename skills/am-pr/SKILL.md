---
name: am-pr
description: "Use when writing a PR body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Write the PR body with this template:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

No preambles. Keep prose brief. If the repo has a `GLOSSARY.md`, use its terms.

### Summary

Pick the smallest view that makes the key point clear.

- Logic or an algorithm: pseudocode.

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Runtime control flow: a call tree.

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- UI structure: a component tree. Include state and module boundaries that matter.

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- File responsibility or a broad refactor: a shallow file tree.

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Component interaction, control flow or data flow: Mermaid.

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- What changes, when the surrounding shape already exists: `diff`. Match the diff shape to the topic.

Component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

File layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

Call tree or call stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

State or control flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- The whole block: when most of it is new, when cut context would hide ownership or order, or when the user needs a target shape to copy.

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Put each visual next to the short text it supports. Keep only the calls, files, props, states and boundaries needed to answer the user's current question or to resolve the current discussion point.

Use one visual or several. You will rarely need all of them. Use your judgement. Don't overwhelm the user.

### Evidence

Concrete proof that the change works. Show before and after.

- Best: screenshots, when the environment supports them and the change is visual.
- Next best: execution-based evidence, like test results and console output. Show the exact test that failed before and passes now, in pseudocode.

### Merge Danger

**Door:** one-way or two-way. You can walk back through a two-way door, not through a one-way door. A PR that is cheap to roll back is lower risk. Destructive actions and hard-to-reverse decisions are one-way doors.

**Blast radius:** the possible impact or scope of the PR's changes. Consider all possibilities, for example layout shift, breakage for consumers, mobile responsiveness.

Based on `pr` from https://github.com/mattpocock/skills (MIT). The Summary section is from `show-me` in https://github.com/humanlayer/skills (MIT).
