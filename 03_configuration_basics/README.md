# 03 — Configuration Basics

This step introduces `opencode.json` / `opencode.jsonc` and how config is loaded.

## What you’ll learn
- JSON vs JSONC format support
- Config locations and precedence (global vs project)
- Config deep-merge behavior across locations

## Try it
- Open `.opencode/opencode.jsonc` and tweak a value
- Restart OpenCode and observe the change

## Workshop script (5–7 min)
1. Open `.opencode/opencode.jsonc` and point out:
   - `$schema`
   - JSONC comments
   - A couple of simple keys (like `tui.scroll_speed`)
2. Change `tui.scroll_speed` to `1` or `3`.
3. Restart OpenCode in this folder and show that config took effect.
4. Mention config merging: global config + project config are deep-merged.

## Expected outcome
- Participants understand where config lives and that JSONC is supported.

## Files
- `.opencode/opencode.jsonc`
