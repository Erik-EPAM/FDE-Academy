# FDE Academy

My working repository for EPAM FDE University, a 10-week program on building Salesforce solutions with coding agents. I'm on the Architect Track.

The work here is done with Claude Code, run through the CodeMie CLI on EPAM DIAL models. The program rules I follow for every task:

- Log time, tokens and defects.
- Review everything the agent wrote and be able to explain it.
- Never use production or client data.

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
| Final | Final project (Architect Track) | |

Each week has pre-reading, a lecture, an assignment done with the agent, and a 1:1 mentoring session.

`modules/` has one folder per module with my notes and the assignment.

## Toolchain

| Area | Tools |
|------|-------|
| Salesforce | Developer Edition org with Dev Hub and 2GP packaging enabled, Salesforce CLI (`sf`) |
| Agent | Claude Code via CodeMie CLI (`codemie-claude`), models served through EPAM DIAL |
| MCP servers | `@salesforce/mcp`, `chrome-devtools-mcp` |
| Skills | [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) |
| Runtime | Node.js LTS, Python 3, Git |

## Getting started

```bash
# Authorize your own Developer Edition org
sf org login web --alias fde-devhub --set-default --set-default-dev-hub

# Start the agent inside the repo
codemie-claude
```

## License

[Mozilla Public License 2.0](LICENSE)
