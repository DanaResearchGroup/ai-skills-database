---
name: llm-breakdown
description: "Have external LLM break the refined design into bite-sized implementation steps. Usage: /llm-breakdown"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write"]
---

## LLM Workflow — Phase 4: Breakdown

Have the external LLM divide the finalized design into step-by-step implementation tasks.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern.

### Prerequisites

`.claude/llm-workflow/design.md` must exist. If not, tell the user to run `/llm-design` first.

### Workflow

1. **Read the design**: Read `.claude/llm-workflow/design.md`.

2. **Construct the breakdown prompt**: Write to `.claude/llm-workflow/breakdown_prompt.md` containing:
   - The full design document
   - Instructions to:
     - Break the design into small, sequential implementation steps
     - Each step should be completable in a single Claude Code session
     - Number each step clearly (Step 1, Step 2, etc.)
     - For each step, specify:
       - **Goal**: What this step accomplishes
       - **Files**: Which files to create or modify
       - **Details**: Specific implementation instructions
       - **Tests**: What tests to write or run for this step
       - **Verification**: How to verify the step is complete
     - Order steps so each builds on the previous (dependencies flow forward)
     - Explicitly request comprehensive unit and functional tests for each step
     - Keep steps small enough that errors are easy to isolate

3. **Send to external LLM**: Use the active provider's command pattern from config. Prompt file is `.claude/llm-workflow/breakdown_prompt.md`, output goes to `.claude/llm-workflow/steps.md`. Use a 5-minute timeout.

4. **Present results**: Display the steps to the user as a numbered list with brief descriptions. Show the full detail of Step 1 so they can start immediately.

5. **Next step**: Tell the user:
   - "Give me a step number to execute (e.g., 'do step 1')"
   - "After each step, run `/llm-verify` to have the external LLM review the implementation"
   - The steps are saved in `.claude/llm-workflow/steps.md` for reference

### Notes

- If the design is large, many steps is fine — smaller steps are better than large ones.
- The user can always modify or reorder steps manually by editing `.claude/llm-workflow/steps.md`.
