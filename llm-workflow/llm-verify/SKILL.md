---
name: llm-verify
description: "After Claude implements a step, send the diff to external LLM for code review. Usage: /llm-verify [step number]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep"]
---

## LLM Workflow — Phase 5: Verify

After Claude executes an implementation step, have the external LLM review the actual code changes.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern.

**Special case for Codex**: If the active provider is `codex`, prefer using `codex exec review` (its built-in review mode) instead of the generic exec pattern. Pipe the diff via stdin: `cat {diff_file} | codex exec review -o {output_file}`.

### Input

Optional argument: the step number being verified. If omitted, verify all unstaged/staged changes.

### Prerequisites

Changes must exist (staged or unstaged git diff). If no changes, tell the user there's nothing to verify.

### Workflow

1. **Capture the diff**:
   ```bash
   git diff HEAD > .claude/llm-workflow/current_diff.patch
   ```
   If empty, try staged changes: `git diff --cached HEAD`. If still empty, nothing to verify.

2. **Get step context** (if step number provided): Read `.claude/llm-workflow/steps.md` and extract the relevant step's requirements.

3. **Construct the verify prompt**: Write to `.claude/llm-workflow/verify_prompt.md` containing:
   - The git diff
   - The step requirements (if available)
   - The original design from `design.md` (for broader context)
   - Instructions to:
     - Review the code changes for correctness, style, and completeness
     - Check if the implementation matches the step's requirements
     - Flag any bugs, security issues, or missing edge cases
     - Note any deviations from the design
     - Check that tests are present and meaningful
     - Tag each finding: `[BUG]`, `[STYLE]`, `[MISSING]`, `[DEVIATION]`, `[GOOD]`
     - Conclude with: PASS, PASS WITH NOTES, or NEEDS FIXES

4. **Send to external LLM**: Use the active provider's command pattern from config. Prompt file is `.claude/llm-workflow/verify_prompt.md`, output goes to `.claude/llm-workflow/verify_step_N.md` (replace N with step number or `latest`). Use a 5-minute timeout.

5. **Present results**: Display the review. If there are `[BUG]` or `[NEEDS FIXES]` items, offer to fix them immediately.

6. **Next step**:
   - If PASS: "Step verified. Move to the next step or commit."
   - If NEEDS FIXES: "I can fix these issues now — want me to address the feedback?"

### Notes

- If the diff exceeds ~50KB, summarize the changes and send the summary + key files instead of the raw diff.
- Verification results are saved per-step for audit trail.
