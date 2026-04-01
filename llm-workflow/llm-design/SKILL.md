---
name: llm-design
description: "Summarize codebase state and send to external LLM for implementation design. Usage: /llm-design <feature requirements>"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep", "Agent"]
---

## LLM Workflow — Phase 1: Design

Summarize the codebase and have the external LLM produce an implementation plan.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern. Use that pattern for step 4.

### Input

The user's arguments after `/llm-design` are the **feature requirements**. If no arguments are provided, ask the user what they want designed.

### Workflow

1. **Create workspace**: `mkdir -p .claude/llm-workflow`

2. **Summarize codebase**: Analyze the repository to produce a focused summary relevant to the requirements. Include:
   - Relevant file paths, their roles, and key interfaces
   - Current architecture patterns and conventions in play
   - Data flows and relationships that matter
   - Constraints from `CLAUDE.md`, schema rules, or design docs
   
   Write this summary to `.claude/llm-workflow/summary.md`.

3. **Construct the design prompt**: Write a combined context file to `.claude/llm-workflow/design_prompt.md` containing:
   - The codebase summary
   - The feature requirements
   - Instructions asking the LLM to produce:
     1. High-level approach and rationale
     2. Files to create or modify (with specific changes)
     3. Data flow and interface changes
     4. Edge cases and error handling strategy
     5. Testing approach
   - Tell it to be specific, reference actual file paths, and think step-by-step.

4. **Send to external LLM**: Use the active provider's command pattern from config. The prompt file is `.claude/llm-workflow/design_prompt.md`, output goes to `.claude/llm-workflow/design.md`. Use a 5-minute timeout.

5. **Present results**: Read `.claude/llm-workflow/design.md` and present it to the user with a brief assessment of the plan's strengths and any gaps you notice.

6. **Next step**: Tell the user they can run `/llm-review` to get an adversarial review of this design.

### Notes

- If the CLI fails or times out, show the error and suggest the user check the CLI installation or run `/llm-config` to verify the provider.
- The summary should be thorough but focused — don't dump the entire codebase, focus on what's relevant to the requirements.
