# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A **Claude Code plugin**, not an application. It packages three skills that implement Boris Tane's research → plan → implement methodology (merged with Superpowers brainstorming). There is no source code to compile, no test suite, and no linter — the deliverable is the markdown files and one bash hook themselves.

## Local install / reload (the only "build")

After editing any skill or hook, the plugin must be reloaded in Claude Code for changes to take effect:

```bash
# Option A — load directly from this directory, one-shot
claude --plugin-dir ./own_skills

# Option B — register as a local marketplace
/plugin marketplace add ./own_skills
/plugin install own-skills@own-skills
```

Then restart Claude Code or run `/clear` to re-trigger the SessionStart hook.

## Architecture

The plugin has three moving parts that work together:

### 1. Plugin manifest (`.claude-plugin/`)

- `plugin.json` — name, version, author (consumed when installed)
- `marketplace.json` — turns this directory into a local marketplace so `source: "./"` resolves correctly for `/plugin marketplace add ./`

### 2. Skills (`skills/<skill-name>/SKILL.md`)

Each skill is a single `SKILL.md` with YAML frontmatter (`name`, `description`) followed by the skill body. The `description` is what Claude sees when deciding whether to invoke the skill, so it must clearly state **when** to use it.

Four skills exist, with a deliberate division of roles:

| Skill | Role |
|-------|------|
| `using-own-skills` | Session-context bundle. Loaded automatically by the SessionStart hook — injects **(a)** 12 Karpathy-derived behavioral rules that apply to every task, and **(b)** the index for the three workflow skills below. Edit this file to change session-wide behavioral defaults or to add/rename/remove a workflow skill. |
| `deep-research` | Phase 1. Deep-reads code, writes `research.md` to the **consumer** project root. |
| `deep-plan` | Phase 2. Socratic brainstorming → `plan.md` → annotation loop. Reads `research.md` if present. |
| `deep-implement` | Phase 3. Mechanically executes `plan.md` with built-in retry (max 5) and "Three Red Lines" discipline. |

The phases are connected by **hard gates** — each skill ends by telling the user to explicitly invoke the next skill rather than auto-advancing. Preserve this property when editing skill bodies; removing the gate breaks the workflow's review checkpoints.

### 3. SessionStart hook (`hooks/`)

- `hooks/hooks.json` — registers the hook for `startup|clear|compact` matchers
- `hooks/session-start` — bash script that reads `skills/using-own-skills/SKILL.md`, JSON-escapes it, and emits it as `additionalContext`

This is how the workflow index reaches every fresh session without the user having to type anything. Implications for edits:

- The hook resolves paths via `${CLAUDE_PLUGIN_ROOT}` (set by Claude Code when the plugin is installed). Do not hardcode absolute paths.
- The hook does its own JSON escaping with bash parameter expansion — if you edit it, the four substitutions (`\` → `\\`, `"` → `\"`, `\n`, `\r`, `\t`) must happen in that order. `\\` must be first or it will double-escape the others.
- Anything you want injected on every session must live in `using-own-skills/SKILL.md` — the hook only reads that one file.

## Authoring conventions (load-bearing — don't break these)

These are conventions the existing skills already follow. Match them when editing or adding skills:

- **Announce at start.** Each skill body opens with an `**Announce at start:**` line. Claude is expected to say it when invoking the skill, so users can see which skill activated.
- **Outputs go to the consumer project root**, not into this repo. `research.md` and `plan.md` are created in the user's working directory, not under `skills/`.
- **Annotation loop format** in `deep-plan` recognizes `<!-- NOTE: ... -->` and `> NOTE: ...` markers. If you change one, change the documentation in both `deep-plan/SKILL.md` and `README.md`.
- **Deep-implement's "Three Red Lines"** (no completion without proof, no blaming environment without verification, no giving up before 3 alternatives) are the failure-handling contract that distinguishes this skill from a plain task runner. Don't weaken them when editing.
- **Coexistence with Superpowers** is intentional — `deep-plan` recommends `superpowers:subagent-driven-development` as the preferred executor and `deep-implement` as the sequential fallback. Keep that recommendation; this plugin is meant to compose with Superpowers, not replace it.

## Verifying a change

There is no automated test. To verify changes:

1. Reload the plugin (see "Local install / reload" above).
2. Open a fresh session; confirm the SessionStart hook injected the `using-own-skills` content (check that the three skills are listed in context).
3. Invoke the changed skill via `Skill("own-skills:<name>")` and walk through its flow against a throwaway scratch directory.
