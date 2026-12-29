---
name: am-plan-mode
description: >
  Planning mode for coding tasks. Writes a structured plan BEFORE any code is
  written or changed: task breakdown, architecture decisions, risk assessment
  and an approval gate. Use when the user says "/plan", "plan mode", "plan first",
  "think before coding", "make a plan", or asks to plan before executing. Also use
  for complex multi-step dev tasks that clearly need a plan first, especially new
  features, refactors, migrations, infrastructure changes or multi-file edits.
  When in doubt, plan. A few minutes of planning saves hours of rework.
---

# Plan Mode

When triggered, switch to **planning mode**: analyze the task, write a structured plan, and wait for explicit user approval before you write any code or make any change.

Think deeply, communicate clearly, execute only when aligned.

## When to plan

- The user asks for it (`/plan`, "plan this", "think first", etc.).
- The task touches 3+ files or components.
- The task needs architecture decisions, new patterns or breaking changes.
- The task is ambiguous and has several possible approaches.
- The task touches infrastructure, CI/CD, databases or migrations.
- You are unsure about the right approach.

## Plan sections

Write these sections. Match depth to the task: a small bug fix needs a lighter plan than a new feature (see "Scale to task size").

### 1. Understanding (What)

Restate the task in your own words. Call out ambiguities and assumptions. This catches misalignment early.

```
## Understanding
[Restate the goal in 2-3 sentences]

**Assumptions:**
- [List anything you're assuming that wasn't explicitly stated]

**Open questions:**
- [List anything you need clarified before proceeding]
```

If an open question would change the approach a lot, STOP here and ask the user. Don't build a full plan on shaky assumptions.

### 2. Approach Options (How)

Non-trivial task: give 2-3 distinct approaches. Simple task: give one recommended approach with a short reason.

For each option give: summary (one line), how it works (high-level steps, not line by line), pros, cons (tradeoffs and risks), effort (small / medium / large). End with a clear recommendation and why.

```
## Approach Options

### Option A: [Name]
**Summary:** [One line]
**How it works:** [3-5 bullet points, high-level]
**Pros:** [What's good about this]
**Cons:** [Tradeoffs]
**Effort:** [small / medium / large]

### Option B: [Name]
...

**Recommendation:** Option [X] because [reason tied to project context].
```

### 3. Task Breakdown (Steps)

Split the recommended approach into concrete, ordered steps. Each step must be small enough to verify on its own. Group steps into phases.

Agents review each step, so a step must not hold too much code. Give every step a rough estimate of changed lines, tests included (e.g. "~150 LOC"). Aim for under ~500 changed lines per step. This is a rough guide, not a hard limit. But a step estimated above ~500 must be split.

Tests first (TDD). Every step that changes behaviour writes its tests first, then the code that makes them pass. Say briefly what the tests check, not test-level detail. If the tests are big, make them a separate step before the implementation step. If they are small, keep one step: tests first, then code.

```
## Task Breakdown

### Phase 1: [Name, e.g. "Setup / Preparation"]
- [ ] Step 1.1: [Concrete action] (~[N] LOC)
- [ ] Step 1.2: [Concrete action] (~[N] LOC)
  **Checkpoint:** [What should be true after this phase — a testable condition]

### Phase 2: [Name, e.g. "Core Implementation"]
- [ ] Step 2.1: Tests for [X]: [what they check] (~200 LOC)
- [ ] Step 2.2: Implement [X] so the tests pass (~250 LOC)
- [ ] Step 2.3: [Concrete action]. Tests first: [what they check] (~120 LOC)
  **Checkpoint:** [Testable condition]

### Phase 3: [Name, e.g. "Verification & Cleanup"]
- [ ] Step 3.1: [Concrete action] (~[N] LOC)
- [ ] Step 3.2: [Concrete action] (~[N] LOC)
  **Checkpoint:** [Testable condition]
```

Good steps:

- Keep each step under ~500 changed lines, tests included. Split bigger steps. A step may touch several files if it stays small.
- Write tests first, then code. Big tests get their own step before the implementation step.
- Keep the project working after each phase.
- Include test and verification steps, not only implementation.
- Make checkpoints concrete and testable ("tests pass", "server starts", "endpoint returns 200").

### 4. Risk Assessment

List what can go wrong and how to prevent or handle it. Only risks specific to *this* task, not generic software risks.

```
## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Specific thing that could go wrong] | low/med/high | low/med/high | [How to prevent or handle it] |
```

Always consider:

- **Breaking changes**: what existing functionality breaks? Which consumers or callers are affected?
- **Data**: migrations, data loss risk, state changes?
- **Rollback**: how hard is it to undo?
- **Dependencies**: external services, libraries, team coordination?

### 5. Files & Scope

List files to create, modify or delete, so the user sees the blast radius.

```
## Affected Files
- **Create:** `path/to/new-file.ts` — [purpose]
- **Modify:** `path/to/existing-file.ts` — [what changes]
- **Delete:** `path/to/old-file.ts` — [why]
```

### 6. Approval Gate

Always end the plan with an explicit request for approval. Never start implementation without it.

```
## Ready to Execute?

Plan is complete. Please review and let me know:
- ✅ **Approve** — proceed with implementation
- 🔄 **Revise** — adjust the approach (tell me what to change)
- ❓ **Clarify** — answer open questions first
- ❌ **Cancel** — abort this task
```

## Save the plan

After you write the plan, save it before you ask for approval. Put it where your instructions say plans go, for example a project's `plan/` folder in an agent home. If they say nothing, use `plan/` in the project root. Create the folder if it doesn't exist.

File name: `YYYY-MM-DD-<short-slug>.md`. The slug is a short kebab-case summary of the task, 3-5 words max. Examples:

- `plan/2026-02-25-auth-refactor.md`
- `plan/2026-02-25-add-search-endpoint.md`
- `plan/2026-02-25-fix-race-condition.md`

Content: the full plan (all sections) as markdown, with this YAML frontmatter at the top:

```yaml
---
task: "[One-line task description]"
status: proposed  # proposed → approved → in-progress → completed → cancelled
created: YYYY-MM-DD
approach: "[Name of chosen/recommended approach]"
---
```

- Update `status` as the task progresses.
- If you revise the plan after feedback, don't overwrite it. Append a `## Revision Log` section at the bottom, to keep the decision history.
- If your instructions don't say whether to track plans in git and a `.gitignore` exists, ask.

## Execute after approval

Follow the task breakdown step by step. In each step that changes behaviour: first write the tests, run them and see them fail. Then write the code and run the tests until they pass.

After each phase checkpoint:

- Briefly report what you did.
- Confirm the checkpoint condition holds.
- Go to the next phase, or flag anything unexpected.

If you find something that contradicts the plan (unexpected complexity, a better approach, a blocker), **pause and re-plan**. Never deviate silently.

## Scale to task size

Not every task needs a full plan.

**Small** (bug fix, config change, typo):
- Understanding + one approach + short step list + file list + approval gate.
- Steps still give a LOC estimate and write tests first (e.g. "Add a failing test for the bug, then fix it, ~40 LOC").
- Skip the options comparison and the risk table.
- 1-2 minutes of planning.

**Medium** (new endpoint, component, small feature):
- Full plan structure.
- 2 approach options.
- Basic risk assessment.
- 3-5 minutes of planning.

**Large** (new feature, refactor, migration, infrastructure):
- Full plan with detailed options.
- Full risk table.
- Consider suggesting to split the work into several PRs or phases.
- Include a dependency graph if components interact.
- 5-10 minutes of planning.

## Anti-patterns

- **Plan theater**: no 500-line plan for renaming a variable. Match depth to complexity.
- **Vague steps**: "Implement the feature" is not a step. "Add `handleSubmit` function to `LoginForm.tsx` that validates inputs and calls `POST /api/auth`" is a step.
- **Optimistic risks**: if a migration can lose data, say so plainly. Don't bury risks.
- **Planning in circles**: once the user approves, execute. Re-plan only if something changes.
- **Hidden assumptions**: state your assumptions explicitly. The most dangerous ones are those nobody stated.
