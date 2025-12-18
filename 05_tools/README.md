# 05 — Tools

This step introduces the built-in tools and how to enable/disable them.

## What you’ll learn
- What tools are (bash/edit/write/read/grep/glob/list/webfetch, etc.)
- Tools are enabled by default
- Disabling tools globally with `tools` in `opencode.json`

## Try it
- Start OpenCode in this folder
- Ask it to create a new file; observe that `write` is disabled
- Ask it to edit `sample.txt`; observe `edit` still works
- Ask it to search for a file pattern; observe `glob` still works

## Workshop script (5–8 min)
1. Open `.opencode/opencode.json` and point out `tools.write: false`.
2. In OpenCode, ask: “Create `new-file.txt` with one line.”
3. Ask: “Edit @sample.txt and append a line: ‘Edited successfully.’”
4. Ask: “List all files named README.md in this repo.”

## Expected outcome
- Participants see the difference between disabling a tool (`write`) vs still allowing others (`edit`, `glob`).

## Files
- `.opencode/opencode.json`
