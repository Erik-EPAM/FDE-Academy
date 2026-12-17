# Environment setup

What is installed and configured for this course. No secrets, usernames, emails or org IDs here. Dates and history are in `LOG.md`.

## Runtime and CLI

- Node.js LTS (v26, arm64), installed under `~/.local/node`.
- Salesforce CLI: `@salesforce/cli` (`sf`).
- Python 3 (Homebrew).
- Git, with a per-repo identity.

## Agent

- CodeMie CLI: `@codemieai/code`, SSO profile `default` against the EPAM CodeMie instance. Check with `codemie doctor`.
- Claude Code runs through the CodeMie CLI: `codemie-claude`. Models are served through EPAM DIAL.

## MCP servers

Installed globally and registered for Claude Code in local scope:

- `salesforce`: `@salesforce/mcp`
- `chrome-devtools`: `chrome-devtools-mcp`

## Skills

- forcedotcom/sf-skills, installed for Claude Code in `~/.claude/skills`.

## Salesforce org

- Developer Edition org, alias `fde-devhub`, authorized with `sf org login web`.
- Dev Hub and 2GP packaging enabled (irreversible). Allocation: 3 active and 6 daily scratch orgs.
- Agentforce Agents enabled (EinsteinCopilotSettings). Einstein GPT and Agent Platform were already on.
- Local SFDX project: `~/Documents/FDE Course/fde-course`. Its target org is set locally; the global default org is unchanged.

## Git and GitHub

- Remote: `git@github-epam:Erik-EPAM/FDE-Academy.git`.
- `github-epam` is an SSH alias in `~/.ssh/config`, using a dedicated ed25519 key for the EPAM GitHub account.
- Git identity is configured per repo, not globally.

## Config cleanup

- Stale keys were removed from `~/.sf/config.json` and `~/.sfdx/sfdx-config.json`; backups were kept next to the files.
