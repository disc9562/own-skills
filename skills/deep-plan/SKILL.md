---
name: deep-plan
description: "Brainstorm design, produce plan.md with code snippets, and iterate via annotation loop. Use after research is complete or when planning implementation."
---

# Deep Plan

Brainstorm the design collaboratively, produce a detailed plan.md, then iterate through an annotation loop until the user approves. This is Phase 2 of the deep workflow.

**Announce at start:** "Using deep-plan to brainstorm and create an implementation plan."

## Process

### Phase A — Context Loading

1. Read `research.md` if it exists in project root. Use it as foundation for understanding.
   - If it does not exist, that is fine — proceed with brainstorming based on user input and codebase exploration.
2. Read `plan.md` if it exists — the user may be resuming an annotation cycle.
   - If resuming, skip to Phase D (annotation loop).

### Phase B — Brainstorm (Socratic exploration)

3. **Ask clarifying questions one at a time.**
   - Prefer multiple choice questions when possible
   - Only one question per message
   - Focus on: purpose, constraints, success criteria, scope boundaries

4. **Propose 2-3 approaches** with trade-offs.
   - Lead with your recommended option and explain why
   - Include: architecture implications, complexity, maintenance burden

5. **Get user approval** on the chosen approach before writing the plan.

### Phase C — Write Plan

6. Write `plan.md` to project root with this structure:

```markdown
# Plan: [Feature/Task Name]

## Problem Statement
[What we're solving and why]

## Chosen Approach
[The selected approach and rationale]

## Implementation Steps

### Step 1: [Description]
**Files:** `path/to/file.py`
[Detailed description with code snippets showing the actual changes]

### Step 2: [Description]
...

## Affected Files
[Complete list of files that will be created or modified]

## Trade-offs & Decisions
[Key decisions made during brainstorming and why]

## Todo List
- [ ] [Task 1: granular, actionable item]
- [ ] [Task 2: ...]
- [ ] ...
```

**Requirements for the plan:**
- Include actual code snippets, not "add validation here"
- Show exact file paths
- Each todo item should be independently completable
- The plan should be detailed enough that implementation is mechanical

### Phase D — Annotation Loop

7. Tell the user:
   > "plan.md is ready for review. You can:
   > - **Edit the file directly** — add notes using `<!-- NOTE: your feedback -->` or `> NOTE: your feedback` format
   > - **Tell me in chat** — describe what to change
   >
   > When ready, tell me to update the plan."

8. When the user signals to update:
   - Re-read `plan.md`
   - Scan for `<!-- NOTE:` and `> NOTE:` patterns
   - If inline notes found: address each one, remove the note markers, update plan.md
   - If verbal feedback given: incorporate changes, update plan.md
   - Present a summary of what changed

9. Repeat until user says the plan is approved.

## HARD GATE

**Do NOT implement any code.**

When the user approves the plan, tell them:
> "plan.md is finalized. Ready to execute?
> - **Recommended:** invoke `superpowers:subagent-driven-development` (parallel execution + two-stage code review)
> - **Alternative:** invoke `deep-implement` (sequential execution, for tasks with strict dependencies)"
