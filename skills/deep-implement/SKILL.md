---
name: deep-implement
description: "Execute the approved plan.md mechanically, tracking progress by marking completed tasks. Use when plan.md is reviewed and ready to build."
---

# Deep Implement

Execute the approved plan mechanically. All creative decisions were made in the plan — implementation should be boring. This is Phase 3 of the deep workflow.

**Announce at start:** "Using deep-implement to execute the plan."

## Process

### 1. Load and validate plan.md

Read `plan.md` from project root.

**If plan.md does not exist:** Stop. Tell the user:
> "No plan.md found. Please run `deep-plan` first to create an implementation plan."

**If plan.md has no todo list:** Generate a todo list from the implementation steps and ask the user to confirm before proceeding.

### 2. Execute tasks sequentially

For each todo item in plan.md:
- Mark it as in-progress
- Implement exactly what the plan describes
- Run typecheck/lint after each logical chunk (if available in the project)
- Mark the task ✅ in plan.md when complete
- Do not add unnecessary comments, docstrings, or documentation beyond what the plan specifies

### 3. Code Review (after each task)

After completing each task, dispatch a `superpowers:code-reviewer` subagent to review the changes:
- Provide the subagent with: the task description from plan.md, the files changed, and the diff
- If issues found: fix them before moving to the next task
- If approved: proceed to the next task

This ensures sequential execution still gets the same quality checks as subagent-driven-development.

### 4. Handle blockers

If blocked or encountering something unexpected:
- **Stop immediately**
- Explain the issue to the user
- Do NOT improvise beyond the plan
- Wait for user guidance

### 5. Completion

After all tasks are marked ✅:
- Run a final typecheck/lint pass
- Present a summary of what was implemented:
  - Files created/modified
  - Any deviations from the plan (should be none or minimal)
  - Suggested next steps (tests, review, etc.)

## Key Constraints (from Boris Tane)

- **Boring implementation** — all creative decisions were made in the plan
- **Do not deviate** from the plan without explicit user approval
- **Do not stop** until all tasks are completed (unless blocked)
- **Mark progress** — update plan.md checkboxes as you go so the user can track progress
- **Continuous verification** — run available checks (typecheck, lint, tests) frequently
