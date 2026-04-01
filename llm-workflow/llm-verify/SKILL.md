---
name: llm-verify
description: "After Claude implements a step, send the diff to Gemini for code review. Usage: /llm-verify [step number]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Glob", "Grep"]
---

## LLM Adversarial Workflow — Phase 5: Verify

After Claude executes an implementation step, have Gemini review the actual code changes.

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
   - Instructions for Gemini to:
     - Review the code changes for correctness, style, and completeness
     - Check if the implementation matches the step's requirements
     - Flag any bugs, security issues, or missing edge cases
     - Note any deviations from the design
     - Check that tests are present and meaningful
     - Tag each finding: `[BUG]`, `[STYLE]`, `[MISSING]`, `[DEVIATION]`, `[GOOD]`
     - Conclude with: PASS, PASS WITH NOTES, or NEEDS FIXES

4. **Send to Gemini**:
   ```bash
   cat .claude/llm-workflow/verify_prompt.md | gemini -p "Respond to the code review request above. Be specific — reference file names and line numbers." -o text 2>&1 | tee .claude/llm-workflow/verify_step_N.md
   ```
   Use a 5-minute timeout. Replace `N` with the step number (or `latest` if no step specified).

5. **Present results**: Display Gemini's review. If there are `[BUG]` or `[NEEDS FIXES]` items, offer to fix them immediately.

6. **Next step**:
   - If PASS: "Step verified. Move to the next step or commit."
   - If NEEDS FIXES: "I can fix these issues now — want me to address Gemini's feedback?"

### Notes

- The diff may be large. If it exceeds ~50KB, summarize the changes and send the summary + key files instead of the raw diff.
- Verification results are saved per-step for audit trail.
