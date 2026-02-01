# Plan Mode

This command has two modes based on arguments:

## Mode 1: Create a Plan (no arguments)

If `$ARGUMENTS` is empty, create a new plan file.

1. Create (or open if it exists) a file called `PLAN.md` in the current working directory.
2. If the file doesn't exist, scaffold it with this template:

```markdown
# Plan: [title]

## Goal
What are we trying to accomplish? One sentence.

## Context
What does someone need to know to understand this plan? Link to relevant docs, specs, or prior discussions.

## Steps

### Step 1: [name]
- What: [what to do]
- Why: [rationale]
- Acceptance: [how to know it's done]

### Step 2: [name]
- What: [what to do]
- Why: [rationale]
- Acceptance: [how to know it's done]

## Open Questions
- [ ] [anything unresolved that might change the plan]

## Out of Scope
- [what we're explicitly NOT doing]
```

3. Tell me the file has been created and suggest I edit it in my editor. Don't fill in the template — that's my job.

## Mode 2: Execute a Plan (file path as argument)

If `$ARGUMENTS` contains a file path (e.g., `PLAN.md`, `docs/migration-plan.md`), switch to execution mode.

### Execution Protocol

1. **Read the plan file** and display a brief summary: the goal and the list of step names. Don't repeat the full contents — I wrote it, I know what's in it.

2. **For each step, in order:**
   a. State which step you're about to execute and what it involves in one sentence.
   b. **Ask for explicit permission** before doing anything: "Ready to execute step N. Proceed?"
   c. Wait for my approval. I might say:
      - "go" / "yes" / "y" → execute the step
      - "skip" → move to the next step
      - "modify: [instructions]" → adjust the step before executing
      - "stop" → halt execution entirely
   d. After executing, give a brief summary of what changed (diff-level, not full files).
   e. Ask if I want to continue to the next step.

3. **Never execute two steps without checking in between them.** Even if the steps seem trivial or closely related.

4. **If a step is ambiguous**, ask for clarification before executing. Don't guess.

5. **If a step fails or produces unexpected results**, stop immediately and explain what happened. Don't try to auto-recover or move to the next step.

6. **When all steps are complete**, summarize what was done and flag any open questions from the plan that are still unresolved.

$ARGUMENTS