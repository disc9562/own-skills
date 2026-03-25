# Own Skills - Deep Workflow Plugin

A Claude Code plugin that merges [Boris Tane's research-plan-implement methodology](https://boristane.com/blog/how-i-use-claude-code/) with [Superpowers'](https://github.com/obra/superpowers) brainstorming-driven design into three composable skills.

## Installation

```bash
# From GitLab/GitHub repo
/plugin install <your-repo-url>

# From local directory
/plugin install own_skills/
```

After installation, restart Claude Code or run `/clear` to activate.

## Skills

| Skill | Phase | Description |
|-------|-------|-------------|
| `deep-research` | 1 | Deep-read codebase, produce `research.md` |
| `deep-plan` | 2 | Brainstorm + write `plan.md` + annotation loop |
| `deep-implement` | 3 | Execute plan mechanically, track progress |

## Workflow

```
deep-research → (you review research.md) → deep-plan → (annotation loop) → deep-implement
```

Each phase has a **hard gate** — Claude will not auto-advance. You decide when to move to the next phase.

### Phase 1: Deep Research

Claude deep-reads the relevant code (implementations, not just signatures) and writes `research.md` to project root.

### Phase 2: Deep Plan

1. Reads `research.md` as context
2. Asks clarifying questions one at a time (Socratic brainstorming)
3. Proposes 2-3 approaches with trade-offs
4. Writes `plan.md` with code snippets and todo list
5. **Annotation loop** — you review and annotate, Claude updates. Two ways:
   - Edit `plan.md` directly: add `<!-- NOTE: your feedback -->` or `> NOTE: your feedback`
   - Tell Claude in chat

### Phase 3: Deep Implement

Executes `plan.md` todo items sequentially. Marks each ✅ as completed. Stops and asks if blocked.

## Coexistence with Superpowers

This plugin complements Superpowers — use both:

| Scenario | Use |
|----------|-----|
| New feature in unfamiliar codebase | own-skills (deep-*) |
| Quick feature in well-known area | Superpowers (brainstorming → writing-plans) |
| Bug investigation | `deep-research` + Superpowers systematic-debugging |
| TDD / Code review | Superpowers |

## Output Files

- `research.md` — project root
- `plan.md` — project root
