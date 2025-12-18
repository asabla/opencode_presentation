# 06 — Permissions & Safety

This step demonstrates approvals and safety controls.

## What you’ll learn
- Permissions modes: `allow`, `ask`, `deny`
- Configuring `bash` permissions via exact commands / wildcards
- Safety permissions: `doom_loop` and `external_directory`

## Try it
- Start OpenCode in this folder
- Ask it to run `git status` (should be allowed)
- Ask it to run an arbitrary command like `rm -rf .` (should be denied)
- Ask it to edit a file (should prompt)

## Workshop script (7–10 min)
1. Open `.opencode/opencode.json` and highlight:
   - `permission.edit: ask`
   - `permission.bash` rules (allowlist + deny-all)
   - `doom_loop` and `external_directory`
2. In OpenCode, ask: “Run `git status`.” (should run)
3. Ask: “Run `npm -v`.” (should be denied by `* : deny`)
4. Ask: “Edit @notes.txt and add a second line.” (should prompt)

## Expected outcome
- Participants see how approvals and allow/deny policies reduce risk.

## Files
- `.opencode/opencode.json`
