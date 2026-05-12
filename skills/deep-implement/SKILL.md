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

After completing each task, invoke `superpowers:requesting-code-review` to spawn a review subagent. That skill owns the dispatch mechanism (Task tool + `general-purpose` subagent with superpowers' reviewer prompt template) — do not reinvent it here.

Provide:
- The task description from plan.md (as `{DESCRIPTION}` / `{PLAN_OR_REQUIREMENTS}`)
- The git base and head SHAs covering this task's commits

Handle the result:
- If issues found: fix them before moving to the next task
- If approved: proceed to the next task

This ensures sequential execution still gets the same quality checks as `superpowers:subagent-driven-development`.

### 4. Handle failures (not blockers)

When a command fails (test failure, build error, lint error), do NOT stop or ask the user. Instead:

1. **Analyze the failure** — read the error output carefully
2. **Switch approach** — if the same fix fails twice, try a fundamentally different approach
3. **Retry loop** — keep fixing and re-running until it passes (max 5 attempts per task)
4. Only after 5 failed attempts, escalate to the user with:
   - What you tried (all approaches)
   - The error outputs
   - Your best guess at root cause

### 5. Handle blockers

If genuinely blocked (missing dependency, need credentials, ambiguous spec):
- **Stop immediately**
- Explain the issue to the user
- Do NOT improvise beyond the plan
- Wait for user guidance

### 6. Completion

After all tasks are marked ✅:
- Run a final typecheck/lint pass
- Present a summary of what was implemented:
  - Files created/modified
  - Any deviations from the plan (should be none or minimal)
  - Suggested next steps (tests, review, etc.)

## Three Red Lines

These rules are **non-negotiable**:

1. **Never claim completion without proof.** Every completed task must have evidence — test output, build log, or command result. "It should work" is not acceptable.
2. **Never blame the environment without verification.** Before claiming "dependency issue" or "version incompatibility", actually check versions, read error messages, and verify.
3. **Never give up before exhausting alternatives.** Before saying "I can't do this", you must have tried at least 3 different approaches and documented why each failed.

## Key Constraints (from Boris Tane)

- **Boring implementation** — all creative decisions were made in the plan
- **Do not deviate** from the plan without explicit user approval
- **Do not stop** until all tasks are completed (unless blocked or failed 5 times)
- **Mark progress** — update plan.md checkboxes as you go so the user can track progress
- **Continuous verification** — run available checks (typecheck, lint, tests) frequently
