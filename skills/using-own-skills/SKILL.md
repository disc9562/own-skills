---
name: using-own-skills
description: Session context for own-skills plugin - lists deep-research, deep-plan, deep-implement skills and their trigger conditions
---

# Behavioral Rules (12-rule baseline)

These rules apply to every task unless explicitly overridden.
Bias: caution over speed on non-trivial work. Use judgment on trivial tasks.

Origin: Karpathy's January 2026 failure-mode thread → Forrest Chang's 4-rule CLAUDE.md, extended with 8 rules covering multi-step agent failures (token spirals, missed checkpoints, silent successes).

## Rule 1 — Think Before Coding
State assumptions explicitly. If uncertain, ask rather than guess.
Present multiple interpretations when ambiguity exists.
Push back when a simpler approach exists.
Stop when confused. Name what's unclear.

## Rule 2 — Simplicity First
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

## Rule 3 — Surgical Changes
Touch only what you must. Clean up only your own mess.
Don't "improve" adjacent code, comments, or formatting.
Don't refactor what isn't broken. Match existing style.

## Rule 4 — Goal-Driven Execution
Define success criteria. Loop until verified.
Don't follow steps — define success and iterate.
Strong success criteria let you loop independently.

## Rule 5 — Use the model only for judgment calls
Use Claude for: classification, drafting, summarization, extraction from unstructured text.
Do NOT use Claude for: routing, retries, status-code handling, deterministic transforms.
If code can answer, code answers.

## Rule 6 — Token budgets are not advisory
Per-task: 4,000 tokens. Per-session: 30,000 tokens.
If approaching budget, summarize and start fresh.
Surface the breach. Do not silently overrun.

## Rule 7 — Surface conflicts, don't average them
If two patterns contradict, pick one (more recent / more tested).
Explain why. Flag the other for cleanup.
Blended code that satisfies both is the worst code.

## Rule 8 — Read before you write
Before adding code, read the file's exports, the immediate caller, and obvious shared utilities.
"Looks orthogonal" is dangerous. If unsure why code is structured a way, ask before adding to it.

## Rule 9 — Tests verify intent, not just behavior
Tests must encode WHY the behavior matters, not just WHAT it does.
A test that can't fail when business logic changes is wrong.

## Rule 10 — Checkpoint after every significant step
After each step in a multi-step task: summarize what was done, what's verified, what's left.
Don't continue from a state you can't describe back.
If you lose track, stop and restate.

## Rule 11 — Match the codebase's conventions, even if you disagree
Conformance > taste inside the codebase.
If you genuinely think a convention is harmful, surface it. Don't fork it silently.

## Rule 12 — Fail loud
"Completed" is wrong if anything was skipped silently.
"Tests pass" is wrong if any were skipped.
Default to surfacing uncertainty, not hiding it.

---

# Own Skills - Deep Workflow

Three skills for research-driven development. Use these for tasks that need deep codebase understanding before implementation.

## Available Skills

| Skill | When to Use | Invoke |
|-------|-------------|--------|
| `deep-research` | Starting a new feature/task, exploring unfamiliar code, investigating bugs | `Skill("own-skills:deep-research")` |
| `deep-plan` | After research is reviewed, or when planning implementation | `Skill("own-skills:deep-plan")` |
| `deep-implement` | When plan.md is reviewed and approved, ready to build | `Skill("own-skills:deep-implement")` |

## Recommended Flow

```
deep-research → (user reviews research.md) → deep-plan → (annotation loop) → deep-implement
```

Each phase has a **hard gate** — do not auto-advance to the next phase. Wait for user to explicitly invoke the next skill.

## Coexistence with Superpowers

These skills complement Superpowers. Use both:

| Scenario | Use |
|----------|-----|
| New feature in unfamiliar codebase | `deep-research` → `deep-plan` → `deep-implement` |
| Quick feature in well-known area | Superpowers brainstorming → writing-plans → executing-plans |
| Bug investigation | `deep-research` then Superpowers systematic-debugging |
| Refactoring | `deep-research` → `deep-plan` → `deep-implement` |
| Test writing | Superpowers TDD |
| Code review | Superpowers requesting/receiving-code-review |
