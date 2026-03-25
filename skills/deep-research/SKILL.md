---
name: deep-research
description: "Deep-read relevant codebase and produce a comprehensive research.md. Use when starting a new feature/task, exploring unfamiliar code, or investigating bugs."
---

# Deep Research

Deep-read relevant codebase areas and write a comprehensive research document. This is Phase 1 of the deep workflow.

**Announce at start:** "Using deep-research to explore the codebase in depth."

## Process

### 1. Scope the research
Ask the user ONE question: what area, module, or topic to research.

### 2. Check for existing research.md
If `research.md` exists in project root:
- Show its first few lines and last modified context
- Ask: "research.md already exists. Overwrite, append, or skip?"

### 3. Deep-read the code

Read the relevant code **deeply**. This means:
- Read full implementations, not just signatures or type definitions
- Trace data flow from entry points through to storage/output
- Check error handling paths and edge cases
- Look at tests to understand expected behavior
- Examine configuration, environment variables, and dependencies
- Note existing patterns, conventions, and architectural decisions

**Depth language (from Boris Tane):** Read "deeply", understand "intricacies", go through "everything". If you catch yourself skimming at the function-signature level — stop and read the implementation.

### 4. Write research.md

Write findings to `research.md` in project root with this structure:

```markdown
# Research: [Topic]

## Overview
[What this area does, in 2-3 sentences]

## Key Components
[List each file/module with its responsibility]

## Data Flow
[How data moves through the system — entry points, transformations, storage]

## Dependencies
[External libraries, services, APIs this code depends on]

## Existing Patterns
[Conventions, abstractions, naming patterns used in this area]

## Potential Issues
[Bugs, tech debt, fragile areas, missing error handling]

## Notes
[Anything else relevant — performance characteristics, security considerations, etc.]
```

### 5. Present summary
Give the user a brief (5-10 line) summary of key findings.

## HARD GATE

**Do NOT proceed to planning or implementation.**

Tell the user:
> "research.md is ready for review. When you're satisfied, invoke `deep-plan` to start planning."
