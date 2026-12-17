---
title: Building effective agents
source: https://www.anthropic.com/research/building-effective-agents
author: Erik Schluntz and Barry Zhang (Anthropic)
type: article
module: m01
tags: [reading, m01]
---

# Building effective agents

Source: https://www.anthropic.com/research/building-effective-agents (December 2024; the page notes some tooling has changed since)

## Key ideas

- **Workflows vs agents.** Both are "agentic systems". Workflows run LLMs and tools through predefined code paths. Agents let the LLM decide its own steps and tool use.
- **Building block: the augmented LLM.** An LLM with retrieval, tools and memory.
- **Workflow patterns:**
  - *Prompt chaining*: a sequence of calls with checks between steps.
  - *Routing*: classify the input and send it to a specialised prompt or model.
  - *Parallelization*: split into parallel subtasks (sectioning) or run the same task several times and vote.
  - *Orchestrator-workers*: a central LLM breaks the task down, delegates, and merges results.
  - *Evaluator-optimizer*: one LLM generates, another critiques, loop until criteria are met.
- **Start simple.** Often one good LLM call is enough. Use workflows for well-defined, predictable tasks; use agents for open-ended tasks where steps can't be hardcoded, in trusted environments, with sandbox testing and guardrails, because they cost more and errors compound.
- **Frameworks.** They speed up setup but can hide prompts and responses and add needless complexity. Start with the API directly, and understand what a framework does underneath.
- **Three principles.** Simplicity, transparency (show the agent's planning), and a carefully designed agent-computer interface (ACI).
- **Tool design matters as much as prompts.** Document tools like you would for a junior developer, with examples and edge cases; test many inputs; mistake-proof tools ("poka-yoke"). Example: requiring absolute file paths fixed the model's errors with relative paths.

## Why it matters for the FDE course

- Gives the vocabulary for the Module 1 agent comparison: classify each tool as more workflow-like or more agent-like.
- Subagents in Claude Code are the orchestrator-workers pattern; reviews and tests are evaluator-optimizer (Modules 3 and 7).
- The ACI advice applies directly to MCP tools and skills (Module 4) and to guardrails for autonomy (Module 8).

## Related

- [[react-paper]]: the reason-act loop an agent runs.
- [[how-claude-code-works]]: a concrete coding agent and its harness.
