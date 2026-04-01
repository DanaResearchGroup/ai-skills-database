---
name: llm-config
description: "View or switch the active LLM provider for the workflow skills. Usage: /llm-config [gemini|codex] or /llm-config to show current"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Edit"]
---

## LLM Workflow — Provider Configuration

View or switch which external LLM CLI the workflow skills use.

### Input

- No arguments: show current config and available providers
- Provider name (e.g., `gemini`, `codex`): switch to that provider

### Workflow

1. **Read config**: Read `.claude/llm-workflow/config.md`.

2. **If no arguments**: Display the active provider and list all available providers with their status. Check each CLI is actually installed (`which <cli>`).

3. **If provider specified**:
   - Verify the provider is defined in the config file
   - Verify the CLI is installed (`which <cli>`)
   - Update the "Active Provider" line in `.claude/llm-workflow/config.md`
   - Confirm the switch

4. **Adding a new provider**: If the user asks to add a provider not in the config, ask them for:
   - CLI command name
   - How to pass a prompt non-interactively (stdin, flag, file?)
   - How to capture output (stdout, `-o` flag, file?)
   - Then add a new section to the config file following the existing format.

### Notes

- The config lives at `.claude/llm-workflow/config.md`
- All `/llm-*` skills read this config to determine which CLI to call
- Switching providers mid-workflow is fine — artifacts in `.claude/llm-workflow/` are plain text, not provider-specific
