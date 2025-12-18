# 07 — Agents

This step introduces OpenCode agents: primary agents (Build/Plan) and subagents.

## What you’ll learn
- Primary agents: **Build** vs **Plan** (switch with **Tab**)
- Subagents: invoke with `@mention` (eg `@explore`, `@general`)
- Defining a simple custom agent in `.opencode/agent/*.md`

## Try it
- Start OpenCode here and switch to Plan agent (Tab)
- Ask for a plan; verify it doesn’t modify files
- Run: `@explore find all README files in this repo`

## Workshop script (7–10 min)
1. Start in Build agent and ask: “Explain the difference between Build and Plan.”
2. Switch to Plan agent (Tab) and ask: “Make a plan to improve the root README.”
3. Switch back to Build and decide whether to execute the plan.
4. Invoke a subagent: `@explore find any files named AGENTS.md`.
5. Invoke the custom agent: `@review review @README.md for clarity`.

## Expected outcome
- Participants understand primary vs subagents and how to call them.

## Files
- `.opencode/agent/review.md`
