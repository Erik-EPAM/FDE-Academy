# FDE Academy

My working repository for **EPAM FDE University**, a 10-week program on agentic, AI-native software delivery with a Salesforce focus. I'm following the **Architect Track**.

Everything here is built with coding agents (Claude Code through CodeMie / EPAM DIAL). The rule of the program applies throughout: measure time, tokens and defects, and be able to review and explain everything the agent produced. No production or client data is ever used here.

## Program

| # | Module | Status |
|---|--------|--------|
| 1 | Agent Landscape | In progress |
| 2 | Context Engineering | |
| 3 | Skills, Hooks, Subagents and Plugins | |
| 4 | Model Context Protocol (MCP) | |
| 5 | Knowledge for Agents | |
| 6 | Salesforce Agent Toolbelt | |
| 7 | AI-Native SDLC | |
| 7a | Architecture (Architect Track) | |
| 8 | Autonomy and Guardrails | |
| — | Final project (Architect Track) | |

Each week follows the same loop: pre-reading, lecture, an agent-driven assignment, and a 1:1 mentoring session.

## Repository layout

```
.
├── README.md
├── modules/          # One folder per module: notes, assignment, benchmark results
│   └── m01-agent-landscape/
└── salesforce/       # Salesforce DX project used for hands-on work (added as the course needs it)
```

## Toolchain

- **Salesforce:** Developer Edition org with Dev Hub (+ 2GP packaging) enabled, Salesforce CLI (`sf`)
- **Agent:** Claude Code via CodeMie CLI (`codemie-claude`), models served through EPAM DIAL
- **MCP servers:** `@salesforce/mcp`, `chrome-devtools-mcp`
- **Skills:** [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)
- **Runtime:** Node.js LTS, Python 3, Git

## Getting started

```bash
# Authorize your own Developer Edition org
sf org login web --alias fde-devhub --set-default --set-default-dev-hub

# Start the agent inside the repo
codemie-claude
```

## License

[Mozilla Public License 2.0](LICENSE)
