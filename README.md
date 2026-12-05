# delegate (Windows + Antigravity agy)

Claude Code skill: Claude plans and reviews, an Antigravity (`agy`) model executes.
Based on [mohamedjs/claude-skills](https://github.com/mohamedjs/claude-skills) (MIT). See LICENSE.

## Changes from the original
- Model aliases point to **Gemini 4 Hydrogen** (High/XHigh/Medium/Low), the models a current `agy` lists.
- Windows permission rules use the `regex:` form, because plain `command(git)` does not match `git status` on Windows.
- Example settings file: `examples/antigravity-settings.windows.json`.
- Python shim note: `delegate.sh` calls `python3`; on Windows point it at a real Python 3.

## Setup (Windows)
1. Install Antigravity CLI and log in once interactively (`agy`).
2. Put the skill in `%USERPROFILE%\.claude\skills\delegate`.
3. Set the agy path for each run:
   `$env:DELEGATE_AGY_BIN = "C:\Users\<you>\AppData\Local\agy\bin\agy"`
4. Copy the rules from `examples/antigravity-settings.windows.json` into
   `%USERPROFILE%\.gemini\antigravity-cli\settings.json` (only add rules you trust).
5. Run from Git Bash: `bash ~/.claude/skills/delegate/delegate.sh build flash-low docs/001-plan.md`

## Safety
- Default mode is read-only (`plan`). Do not set `DELEGATE_AGY_AUTO=1` unless you accept that the agent edits without asking.
- `git push` is blocked for the agent through git config; `gh`, `curl` and deploy CLIs are NOT blocked.
- Run `build` on a branch, never on main.

## Tested
- `ask` mode with Gemini 4 Hydrogen Low: OK.
- `build` mode on a throwaway repo: created the requested file, no commit.
- One optional command was still denied under the narrow rules; not investigated further.
