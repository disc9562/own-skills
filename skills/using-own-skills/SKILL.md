---
name: using-own-skills
description: Session context for own-skills plugin - lists deep-research, deep-plan, deep-implement skills and their trigger conditions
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
