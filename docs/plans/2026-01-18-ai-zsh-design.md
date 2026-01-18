# AI Zsh Design

Date: 2026-01-18

## Goals
- Convert natural language prefixed with `#` into shell commands using Gemini.
- Allow users to accept with Enter or reject with Esc/Ctrl+C.
- Avoid AI usage when input is `# ` (hash + space); treat it as a comment.
- Ship a bundled helper binary and a zsh plugin with an interactive installer.

## Architecture
- Zsh plugin defines a ZLE widget bound to Enter. It inspects the buffer:
  - If it starts with `# `, it passes through (comment).
  - If it starts with `#` (no space), it calls `ai-zsh` helper.
- Helper is a Bun-bundled executable placed in `~/.local/bin/ai-zsh` by the installer.
- Helper reads config from `~/.config/ai-zsh/config.toml` and calls `@google/genai` with a system prompt.
- Helper returns a single-line command plus safety classification (none/potential/definite).
- Zsh plugin replaces the buffer with the command and asks for confirmation. Esc/Ctrl+C restores original input.

## Data Flow
1) User types `#list all files here, hidden ones too` and presses Enter.
2) Zsh plugin strips `#` and sends prompt to `ai-zsh` helper.
3) Helper calls Gemini (default `gemini-2.5-flash-lite`) with systemInstruction and user prompt.
4) Helper normalizes output (single line; rejects multi-command if disallowed) and classifies safety.
5) Zsh plugin shows the command in the buffer and asks for Enter (accept) or Esc/Ctrl+C (reject).

## Safety
- Two warning tiers: definitely destructive and potentially destructive.
- Default regex lists in config; user can customize.
- If safety level is not none, plugin shows a warning prompt and requires explicit confirmation.

## Config
Location: `~/.config/ai-zsh/config.toml`
- api_key
- model (default: `gemini-2.5-flash-lite`)
- system_prompt (customizable)
- allow_multi_command (default false)
- safety.definite_patterns
- safety.potential_patterns

## Installer
- Interactive `scripts/install.sh` downloads precompiled binary from repo `dist/`.
- Installs to `~/.local/bin/ai-zsh` and ensures PATH.
- Writes/updates config file.
- Installs Oh My Zsh plugin by copying/symlinking plugin file into `~/.oh-my-zsh/custom/plugins/ai-zsh/`.
- Idempotent and re-runnable.

## Error Handling
- Missing API key or API errors return clear errors from helper.
- Plugin shows `# ERROR:` messages and restores original buffer on cancel.
- Empty or invalid model output restores original buffer.

## Testing
- Helper unit tests: safety classifier, response normalization.
- Plugin manual checklist documented in README.
- Installer smoke tests for URL mapping and permissions.
