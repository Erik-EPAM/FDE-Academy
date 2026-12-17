---
title: "ReAct: Synergizing Reasoning and Acting in Language Models"
source: https://arxiv.org/abs/2210.03629
author: Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao
type: paper
module: m01
tags: [reading, m01]
---

# ReAct: Synergizing Reasoning and Acting in Language Models

Source: https://arxiv.org/abs/2210.03629 (2022, ICLR camera-ready v3 in 2023). Summary based on the abstract.

## Key ideas

- **Interleave thinking and doing.** Instead of reasoning only (chain-of-thought) or acting only (generating action plans), the model alternates: a reasoning step, an action, an observation from the environment, then reasoning again.
- **Reasoning helps acting.** The thoughts let the model make, track and update a plan, and recover when something unexpected happens.
- **Acting helps reasoning.** Actions fetch outside information (for example a Wikipedia API), which grounds the answer and cuts hallucination and error build-up compared with chain-of-thought alone.
- **Few-shot, no fine-tuning.** It works with only one or two in-context examples in the prompt.
- **Results.** Tested on HotpotQA and FEVER (question answering and fact checking) and on ALFWorld and WebShop (interactive tasks), where it beat imitation and reinforcement learning baselines by 34 and 10 points of absolute success rate.
- **Interpretability.** The reasoning traces make the agent's trajectory easier for humans to read and trust.

## Why it matters for the FDE course

- ReAct is the pattern under almost every coding agent: Claude Code's gather context, act, verify loop is a reason-act-observe cycle with real tools.
- Reading the agent's reasoning and tool calls is how we review and explain its output (course rule: Erik must be able to explain every change).
- The grounding idea applies to Salesforce: let the agent query the org (`sf`, Salesforce MCP) instead of guessing metadata.

## Related

- [[how-claude-code-works]]: a production agent built on this loop.
- [[building-effective-agents]]: practical guidance on agents vs workflows.
