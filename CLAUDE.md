# FDE Academy: project memory

## Context

- Program: EPAM FDE University, 10 weeks, building Salesforce solutions with coding agents.
- Track: Architect Track (includes module 7a and the final project).
- Owner: Erik. Every task is a learning exercise, so the work must stay explainable.
- Toolchain:
  - Claude Code, started with the CodeMie CLI command `codemie-claude`, on EPAM DIAL models.
  - Salesforce CLI `sf`.
  - Salesforce org: Developer Edition, alias `fde-devhub`, with Dev Hub, 2GP packaging and Agentforce enabled.
  - MCP servers: `salesforce` (`@salesforce/mcp`) and `chrome-devtools` (`chrome-devtools-mcp`).
  - Salesforce skills: forcedotcom/sf-skills.
- Setup details are in `docs/setup.md`. History of what was done is in `LOG.md`.

## Repo layout

- `README.md`: course overview, program status table, toolchain.
- `CLAUDE.md`: this file.
- `LOG.md`: worklog of every change to the repo, the org and the local setup.
- `modules/<id>-<name>/`: one folder per module (m01 to m08, m07a). Each has `README.md`, `notes.md`, `assignment.md`, `metrics.md`.
- `final-project/`: Architect Track final project.
- `docs/`: `setup.md` (environment), `decisions/` (ADRs), references.
- `.obsidian/`: Obsidian vault config. The repo root is Erik's Obsidian vault, so notes he edits there are these same files. Do not edit `.obsidian/`.
- `.claude/settings.json`: shared project permissions. `.claude/commands/`: slash commands (`/log`).

## Rules (non-negotiable)

1. Never use production or client data.
2. Use only the `fde-devhub` Developer Edition org, or scratch orgs created from it.
3. Never touch other orgs, accounts or folders unrelated to the course (for example client work).
4. Never change the global `sf` default org. Set a target org per project or pass `--target-org`.
5. Measure and log time, tokens and defects for every task (in the module's `metrics.md`).
6. Erik reviews all agent output and must be able to explain it. Keep changes small and explain them.
7. No secrets in the repo: no `.env`, keys, tokens or auth files. Do not read them either.

## Worklog rule

Every agent session that changes anything (repo files, org settings, local config, installs) MUST append an entry to `LOG.md` before finishing. Use the `/log` command or follow the format in `LOG.md`.

- Get date and time with: `TZ=America/Argentina/Buenos_Aires date '+%Y-%m-%d %H:%M'`
- Timezone is America/Argentina/Buenos_Aires.
- One `## YYYY-MM-DD` heading per day. Newest entries at the bottom of each day.
- Log what was done, what was touched (files, org settings, configs), commits, and time/tokens/defects when known.
- Do not put secrets, usernames, emails or org IDs in the log.

## Per-module workflow

1. Read the module `README.md`.
2. Take notes in `notes.md` (pre-reading, lecture, mentoring).
3. Do the assignment with the agent and describe it in `assignment.md` (task, approach, result, what I learned).
4. Record each task in `metrics.md`: Date | Task | Time (min) | Tokens | Defects found | Notes.
5. Update the status table in the root `README.md`.
6. Add a `LOG.md` entry.

## Git

- Work on `main`. Make small commits with clear messages. Only commit when Erik asks.
- Remote uses the SSH alias `github-epam`: `git@github-epam:Erik-EPAM/FDE-Academy.git`.
- Git identity is set per repo. Do not change global git config.
- Never push without Erik's explicit request.
