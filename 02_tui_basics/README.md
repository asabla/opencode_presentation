# 02 — TUI Basics

This step focuses on everyday interaction patterns in the OpenCode TUI.

## What you’ll learn
- Referencing files using `@` (fuzzy search + automatic inclusion)
- Running shell commands using `!` (tool result is added to the conversation)
- Core slash commands: `/help`, `/init`, `/undo`, `/redo`, `/sessions`, `/models`

## Try it
- Start OpenCode in this folder: `opencode`
- Ask: “What is in @README.md and how would you improve it?”
- Run: `!ls` and ask OpenCode to describe the output
- Make a small change request, then demonstrate `/undo` and `/redo`

## Workshop script (7–10 min)
1. Start OpenCode in `02_tui_basics`.
2. Show file reference: type `@README.md` in a question like: “Summarize @README.md in 2 bullets.”
3. Show bash tool: run `!ls` then ask: “Which files look most relevant to a new user?”
4. Ask for a tiny edit (eg “Add a new bullet under ‘What you’ll learn’”).
5. Demonstrate `/undo`, then `/redo`.

## Expected outcome
- Participants learn `@` file inclusion, `!` shell execution, and safe iteration via undo/redo.

## Notes
- `/undo` and `/redo` rely on Git history, so the repo should be a Git repo.
