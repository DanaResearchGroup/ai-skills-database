---
name: llm-design
description: "Send codebase context and requirements to external LLM for implementation design. Usage: /llm-design <feature requirements>"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep", "Agent"]
---

## LLM Workflow — Phase 1: Design

Send codebase context and feature requirements to the external LLM for an implementation plan.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern.

### Input

The user's arguments after `/llm-design` are the **feature requirements**. If no arguments are provided, ask the user what they want designed.

### Workflow

1. **Create workspace**: `mkdir -p .claude/llm-workflow`

2. **Get codebase summary**:
   - **If `.claude/llm-workflow/summary.md` exists**: Read it and tell the user you're using the existing summary. Mention they can regenerate it with `/llm-summarize` if needed.
   - **If no summary exists (fallback)**: Auto-generate one focused on the requirements. Include relevant file paths, architecture patterns, data flows, and constraints. Write it to `.claude/llm-workflow/summary.md` and note to the user that it was auto-generated.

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
- For best results, run `/llm-summarize <focus>` first so you can review the context before it gets sent out.
