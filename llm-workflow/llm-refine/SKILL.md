---
name: llm-refine
description: "Filter review feedback and have external LLM refine the design. Usage: /llm-refine <keep 1,3,5 | all | none>"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Edit"]
---

## LLM Workflow — Phase 3: Refine

Take the user's filtered review feedback and have the external LLM refine the design.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern.

### Input

Arguments after `/llm-refine` specify which review points to incorporate:
- `keep 1,3,5` — incorporate only these numbered review points
- `all` — incorporate all review feedback
- `none` — skip refinement, keep current design as-is

The user may also add free-text notes after the point selection (e.g., `/llm-refine keep 1,3 but ignore the performance concern in point 3`).

### Prerequisites

- `.claude/llm-workflow/design.md` must exist
- `.claude/llm-workflow/review.md` must exist
- `.claude/llm-workflow/iteration.txt` must exist

If any are missing, tell the user which phase to run first.

### Workflow

1. **Check iteration count**: Read `.claude/llm-workflow/iteration.txt`. If the count is >= 2, warn the user: "You've already refined twice. Diminishing returns after 2 iterations. Proceed anyway? (y/n)". If they say no, suggest `/llm-breakdown`.

2. **If `none`**: Skip refinement, tell the user the current design stands, suggest `/llm-breakdown`.

3. **Filter feedback**: Read the review and extract only the points the user wants to keep. If `all`, use the entire review.

4. **Construct refinement prompt**: Write to `.claude/llm-workflow/refine_prompt.md` containing:
   - The current design from `design.md`
   - The filtered review feedback
   - Any user notes
   - Instructions to:
     - Address each selected review point
     - Produce an updated, complete design (not a diff)
     - Note what was changed and why
     - Preserve parts of the design that weren't criticized

5. **Send to external LLM**: Use the active provider's command pattern from config. Prompt file is `.claude/llm-workflow/refine_prompt.md`, output goes to `.claude/llm-workflow/design.md` (overwrites previous). Use a 5-minute timeout.

6. **Increment iteration**: Update `.claude/llm-workflow/iteration.txt`.

7. **Present results**: Show the refined design and highlight what changed.

8. **Next step**: Based on iteration count:
   - If < 2: "Run `/llm-review` for another review round, or `/llm-breakdown` to proceed."
   - If >= 2: "Design has been refined twice. Recommend proceeding with `/llm-breakdown`."
