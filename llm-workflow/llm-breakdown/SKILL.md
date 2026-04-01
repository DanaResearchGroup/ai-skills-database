---
name: llm-breakdown
description: "Have Gemini break the refined design into bite-sized implementation steps for Claude. Usage: /llm-breakdown"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write"]
---

## LLM Adversarial Workflow — Phase 4: Breakdown

Have Gemini divide the finalized design into step-by-step implementation tasks.

### Prerequisites

`.claude/llm-workflow/design.md` must exist. If not, tell the user to run `/llm-design` first.

### Workflow

1. **Read the design**: Read `.claude/llm-workflow/design.md`.

2. **Construct the breakdown prompt**: Write to `.claude/llm-workflow/breakdown_prompt.md` containing:
   - The full design document
   - Instructions for Gemini to:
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

3. **Send to Gemini**:
   ```bash
   cat .claude/llm-workflow/breakdown_prompt.md | gemini -p "Respond to the breakdown request above. Create clear, sequential implementation steps." -o text 2>&1 | tee .claude/llm-workflow/steps.md
   ```
   Use a 5-minute timeout.

4. **Present results**: Display the steps to the user as a numbered list with brief descriptions. Show the full detail of Step 1 so they can start immediately.

5. **Next step**: Tell the user:
   - "Give me a step number to execute (e.g., 'do step 1')"
   - "After each step, run `/llm-verify` to have Gemini review the implementation"
   - The steps are saved in `.claude/llm-workflow/steps.md` for reference

### Notes

- If the design is large, Gemini may produce many steps. That's fine — smaller steps are better than large ones.
- The user can always modify or reorder steps manually by editing `.claude/llm-workflow/steps.md`.
