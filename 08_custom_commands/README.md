# 08 — Custom Commands

This step shows how to create reusable slash commands.

## What you’ll learn
- Commands defined via `.opencode/command/*.md`
- Frontmatter fields like `description`, `agent`, `model`
- Template features like `$ARGUMENTS`, `@file` references, and `!\`command\`` injection

## Try it
- Start OpenCode in this folder
- Run `/review-readme` to get a quick README review
- Run `/explain-file README.md` and see `$ARGUMENTS` substitution

## Workshop script (5–8 min)
1. Open `.opencode/command/review-readme.md` and show the frontmatter.
2. In OpenCode, run `/review-readme`.
3. Open `.opencode/command/explain-file.md` and show `$ARGUMENTS`.
4. Run `/explain-file README.md`.

## Expected outcome
- Participants see how commands package common prompts into reusable workflows.

## Files
- `.opencode/command/review-readme.md`
- `.opencode/command/explain-file.md`
