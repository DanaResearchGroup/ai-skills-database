---
name: llm-review
description: "Send the current design to external LLM with adversarial reviewer persona. Usage: /llm-review [optional focus areas]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write"]
---

## LLM Workflow — Phase 2: Review

Have the external LLM critically review the design from Phase 1.

### Provider Setup

**Before calling the external LLM**, read `.claude/llm-workflow/config.md` to determine the active provider and its CLI command pattern.

### Input

Optional arguments after `/llm-review` are **focus areas** (e.g., "security", "performance", "schema design"). If none provided, do a general review.

### Prerequisite

`.claude/llm-workflow/design.md` must exist. If it doesn't, tell the user to run `/llm-design` first.

### Workflow

1. **Read the design**: Read `.claude/llm-workflow/design.md`.

2. **Construct the review prompt**: Write to `.claude/llm-workflow/review_prompt.md` containing:
   - The full design document
   - A reviewer persona prompt. **Critical framing**: tell the LLM it is reviewing *another AI's generated design plan* — this triggers more critical analysis than reviewing "a design". The prompt should:
     - Ask for a point-by-point review with numbered items
     - Request each point be tagged: `[CRITICAL]`, `[IMPORTANT]`, or `[SUGGESTION]`
     - Ask it to evaluate: correctness, completeness, edge cases, security, performance, consistency with the codebase conventions described in the design
     - If the user provided focus areas, emphasize those
     - Tell it to also note what the design got RIGHT — not just problems
     - Ask it to conclude with a verdict: APPROVE, NEEDS REVISION, or RETHINK

3. **Send to external LLM**: Use the active provider's command pattern from config. Prompt file is `.claude/llm-workflow/review_prompt.md`, output goes to `.claude/llm-workflow/review.md`. Use a 5-minute timeout.

4. **Initialize iteration counter**: Write `1` to `.claude/llm-workflow/iteration.txt` (or increment if it exists).

5. **Present results**: Display the review to the user. Format the numbered points clearly so the user can easily reference them by number in `/llm-refine`.

6. **Next step**: Tell the user:
   - To accept specific points: `/llm-refine keep 1,3,5`
   - To accept all: `/llm-refine all`
   - To skip refinement and go straight to breakdown: `/llm-breakdown`

### Notes

- The "review another AI's design" framing is deliberate — it produces more critical, honest feedback.
- Don't editorialize on the review — present it as-is so the user can form their own judgment.
