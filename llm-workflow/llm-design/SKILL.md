---
name: llm-design
description: "Summarize codebase state and send to Gemini CLI for implementation design. Usage: /llm-design <feature requirements>"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep", "Agent"]
---

## LLM Adversarial Workflow — Phase 1: Design

Summarize the codebase and have Gemini produce an implementation plan.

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
   - Instructions asking Gemini to produce:
     1. High-level approach and rationale
     2. Files to create or modify (with specific changes)
     3. Data flow and interface changes
     4. Edge cases and error handling strategy
     5. Testing approach
   - Tell Gemini to be specific, reference actual file paths, and think step-by-step.

4. **Send to Gemini**:
   ```bash
   cat .claude/llm-workflow/design_prompt.md | gemini -p "Respond to the design request above. Be specific and actionable." -o text 2>&1 | tee .claude/llm-workflow/design.md
   ```
   Use a 5-minute timeout for this command.

5. **Present results**: Read `.claude/llm-workflow/design.md` and present it to the user with a brief assessment of the plan's strengths and any gaps you notice.

6. **Next step**: Tell the user they can run `/llm-review` to get an adversarial review of this design.

### Notes

- If Gemini fails or times out, show the error and suggest the user check `gemini --version` or try a shorter summary.
- The summary should be thorough but focused — don't dump the entire codebase, focus on what's relevant to the requirements.
