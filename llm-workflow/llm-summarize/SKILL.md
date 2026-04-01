---
name: llm-summarize
description: "Summarize the codebase from a specific perspective for use in LLM workflow. Usage: /llm-summarize <focus area or question>"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep", "Agent"]
---

## LLM Workflow — Phase 0: Summarize

Produce a focused codebase summary from the user's point of view. This summary becomes the context that external LLMs work with in later phases.

### Input

The user's arguments after `/llm-summarize` describe the **focus area** — what aspect of the codebase they care about. Examples:
- `/llm-summarize species upload pipeline`
- `/llm-summarize how conformer groups relate to calculations`
- `/llm-summarize the API layer and what endpoints exist`

If no arguments are provided, ask the user what perspective they want.

### Workflow

1. **Create workspace**: `mkdir -p .claude/llm-workflow`

2. **Analyze the codebase** from the user's perspective. Include:
   - Relevant file paths, their roles, and key interfaces
   - Current architecture patterns and conventions in play
   - Data flows and relationships that matter
   - Constraints from `CLAUDE.md`, schema rules, or design docs
   - Current state: what exists, what's incomplete, what's planned

3. **Write summary** to `.claude/llm-workflow/summary.md`. Structure it clearly with sections so both the user and external LLMs can parse it easily.

4. **Present to user**: Display the summary so they can review it. Highlight anything surprising or noteworthy you found.

5. **Next step**: Tell the user:
   - Review and edit `.claude/llm-workflow/summary.md` if anything needs correction
   - Run `/llm-design <requirements>` to send this context to the external LLM for design

### Notes

- This is Claude-only — no external LLM is called. The value is producing a focused, inspectable context document.
- Be thorough but focused. Don't dump everything — filter for what's relevant to the user's stated perspective.
- If a previous `summary.md` exists, overwrite it (the user is starting fresh).
