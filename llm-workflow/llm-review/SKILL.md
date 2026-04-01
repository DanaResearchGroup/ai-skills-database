---
name: llm-review
description: "Send the current design to Gemini with an adversarial reviewer persona for critical review. Usage: /llm-review [optional focus areas]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write"]
---

## LLM Adversarial Workflow — Phase 2: Review

Have Gemini critically review the design from Phase 1.

### Input

Optional arguments after `/llm-review` are **focus areas** (e.g., "security", "performance", "schema design"). If none provided, do a general review.

### Prerequisite

`.claude/llm-workflow/design.md` must exist. If it doesn't, tell the user to run `/llm-design` first.

### Workflow

1. **Read the design**: Read `.claude/llm-workflow/design.md`.

2. **Construct the review prompt**: Write to `.claude/llm-workflow/review_prompt.md` containing:
   - The full design document
   - A reviewer persona prompt. **Critical framing**: tell Gemini it is reviewing *another AI's generated design plan* — this triggers more critical analysis than reviewing "a design". The prompt should:
     - Ask for a point-by-point review with numbered items
     - Request each point be tagged: `[CRITICAL]`, `[IMPORTANT]`, or `[SUGGESTION]`
     - Ask Gemini to evaluate: correctness, completeness, edge cases, security, performance, consistency with the codebase conventions described in the design
     - If the user provided focus areas, emphasize those
     - Tell Gemini to also note what the design got RIGHT — not just problems
     - Ask Gemini to conclude with a verdict: APPROVE, NEEDS REVISION, or RETHINK

3. **Send to Gemini**:
   ```bash
   cat .claude/llm-workflow/review_prompt.md | gemini -p "Respond to the review request above. Be thorough but fair." -o text 2>&1 | tee .claude/llm-workflow/review.md
   ```
   Use a 5-minute timeout.

4. **Initialize iteration counter**: Write `1` to `.claude/llm-workflow/iteration.txt` (or increment if it exists).

5. **Present results**: Display the review to the user. Format the numbered points clearly so the user can easily reference them by number in `/llm-refine`.

6. **Next step**: Tell the user:
   - To accept specific points: `/llm-refine keep 1,3,5` (or whatever points they agree with)
   - To accept all: `/llm-refine all`
   - To skip refinement and go straight to breakdown: `/llm-breakdown`

### Notes

- The "review another AI's design" framing is deliberate — it produces more critical, honest feedback than asking to review "a design" in general.
- Don't editorialize on the review — present it as-is so the user can form their own judgment.
