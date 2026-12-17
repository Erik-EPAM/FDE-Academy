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

Project rules for the agent are in [CLAUDE.md](CLAUDE.md). Everything I and the agent change is recorded in [LOG.md](LOG.md).

## Repo layout

| Path | What is there |
|------|---------------|
| `CLAUDE.md` | Project memory and rules for Claude Code |
| `LOG.md` | Worklog of every change to the repo, the org and the local setup |
| `modules/` | One folder per module: `README.md`, `notes.md`, `assignment.md`, `metrics.md` |
| `final-project/` | Architect Track final project |
| `docs/` | Environment setup, architecture decisions (ADRs), references |
| `.claude/` | Claude Code project settings and slash commands |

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
