---
title: How Claude Code works
source: https://code.claude.com/docs/en/how-claude-code-works
author: Anthropic (Claude Code docs)
type: docs
module: m01
tags: [reading, m01]
---

# How Claude Code works

Source: https://code.claude.com/docs/en/how-claude-code-works

## Key ideas

- **Agentic loop.** Claude works in cycles: gather context, take action, verify the result. Simple questions need one pass; a bug fix may loop many times. You can interrupt and redirect at any point.
- **Model + harness.** The model reasons, tools act. Claude Code is the harness that gives the model tools (files, search, shell/git, web, code intelligence) and decides what the model sees. Skills, MCP servers, hooks and subagents extend it.
- **Project access.** It reads the repo, runs commands, sees git state, and loads `CLAUDE.md`, auto memory and configured extensions at the start.
- **Context window is the scarce resource.** History, files, command output, `CLAUDE.md` and skills all fill it. Near the limit it auto-compacts into a summary and early details can be lost, so lasting rules belong in `CLAUDE.md`. Useful commands: `/context`, `/compact`, `/init`. Skills load on demand; subagents work in their own context and return only a summary.
- **Permissions and checkpoints.** Modes: manual (ask), accept edits, plan, auto (a classifier blocks risky actions). Pre-approve commands in `.claude/settings.json`. Checkpoints let you rewind file edits (Esc twice), but not remote effects like deploys or database changes.
- **Sessions.** Each conversation is saved locally per directory; `--continue`/`--resume` reuse it, `--fork-session` branches it, a new session starts with a fresh context. Git worktrees allow parallel sessions.
- **Where it runs.** Terminal, desktop app, IDE extensions, web, CI; locally, in the cloud, or via Remote Control.
- **Working style.** Delegate the goal and context, not step-by-step instructions, and steer with corrections.

## Why it matters for the FDE course

- This is the tool we drive through `codemie-claude`, so the loop, context and permission model explain most of its behaviour (and failures) in the course tasks.
- Context management is the bridge to Module 2 (context engineering): `CLAUDE.md`, memory and subagents are the levers.
- Checkpoints do not undo Salesforce deploys: org changes need their own safety (scratch orgs, `--target-org`, dry runs).

## Related

- [[react-paper]]: the research pattern behind the reason-act-observe loop.
- [[building-effective-agents]]: when to use an agent like this vs a fixed workflow.
