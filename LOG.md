# Worklog

Record of everything done for this course: repo changes, org changes, local config, installs. Every agent session that changes anything must add an entry before finishing (see `CLAUDE.md`).

- Times are America/Argentina/Buenos_Aires. Get the time with `TZ=America/Argentina/Buenos_Aires date '+%Y-%m-%d %H:%M'`.
- One `## YYYY-MM-DD` heading per day. Newest entries at the bottom of each day.
- No secrets, usernames, emails or org IDs.

Entry format:

```
## YYYY-MM-DD
### HH:MM - short title
- What: ...
- Touched: ...
- Commit: ... (if any)
- Time / tokens / defects: ... (if known)
```

## 2026-12-11

### 11:10 - Node.js and Salesforce CLI
- What: Installed Node.js LTS v26 (arm64) and Salesforce CLI.
- Touched: `~/.local/node` (Node.js), `@salesforce/cli` (global npm package).

### 11:45 - CodeMie CLI
- What: Installed and configured CodeMie CLI. SSO profile "default" against codemie.lab.epam.com. `codemie doctor` is OK. Claude Code runs via `codemie-claude`.
- Touched: `@codemieai/code` (global npm package), CodeMie CLI config (SSO profile).

### 11:46 - MCP servers
- What: Installed MCP servers `@salesforce/mcp` and `chrome-devtools-mcp` globally and registered them for Claude Code (local scope). Python 3 (Homebrew) confirmed.
- Touched: global npm packages, Claude Code local MCP config.

### 12:22 - Salesforce skills
- What: Installed forcedotcom/sf-skills (Salesforce skills) for Claude Code.
- Touched: `~/.claude/skills`.

## 2026-12-17

### 09:24 - Initial commit
- What: Repo created from the GitHub template (LICENSE, .gitignore).
- Touched: `LICENSE`, `.gitignore`.
- Commit: 60f4015 Initial commit.

### 09:34 - SFDX project
- What: Created SFDX project `~/Documents/FDE Course/fde-course`. Target org set locally; global default unchanged.
- Touched: `~/Documents/FDE Course/fde-course`.

### 09:35 - Developer Edition org authorized
- What: Authorized the Developer Edition org with alias `fde-devhub`.
- Touched: local `sf` auth store (org alias `fde-devhub`).

### 09:3x (approx) - Dev Hub, 2GP and Agentforce enabled
- What: Enabled Dev Hub and 2GP packaging on `fde-devhub` (irreversible; allocation 3 active / 6 daily scratch orgs). Enabled Agentforce Agents (EinsteinCopilotSettings). Einstein GPT and Agent Platform were already on.
- Touched: org settings of `fde-devhub` (Dev Hub, 2GP packaging, EinsteinCopilotSettings).

### 09:40 - sf config cleanup
- What: Removed stale/malformed keys (`org-instance-url`, `instanceUrl`, `org-aliases`) from `~/.sf/config.json` and `~/.sfdx/sfdx-config.json`.
- Touched: `~/.sf/config.json`, `~/.sfdx/sfdx-config.json`. Backups: `*.bak-20261217`.

### 09:44 - SSH key and git remote
- What: Created SSH key `~/.ssh/id_ed25519_epam` and `~/.ssh/config` alias `github-epam` for the EPAM GitHub account. Set repo remote to `git@github-epam:Erik-EPAM/FDE-Academy.git`. Set per-repo git identity.
- Touched: `~/.ssh/id_ed25519_epam` (+ `.pub`), `~/.ssh/config`, repo `.git/config`.

### 09:45 - Course README and module 1 folder
- What: Added course README and `modules/m01-agent-landscape/`.
- Touched: `README.md`, `modules/m01-agent-landscape/README.md`.
- Commit: 2f9c363 Add course README and module 1 folder.

### 09:48 - README rewrite
- What: Rewrote README in plainer language.
- Touched: `README.md`.
- Commit: ddaba78 Rewrite README in plainer language.

### 09:55 - Claude Code project structure
- What: Turned the repo into a Claude Code project: project memory, worklog, module and docs folders with templates, README layout section, `.gitignore` entries, project settings and `/log` command. Heavy lifting done by CodeMie (`codemie-claude --task`); `.claude/` files written by the reviewing session because CodeMie's session could not write there.
- Touched (created): `CLAUDE.md`, `LOG.md`, `docs/README.md`, `docs/setup.md`, `docs/decisions/README.md`, `final-project/README.md`; in each of `modules/m01-agent-landscape`, `m02-context-engineering`, `m03-skills-hooks-subagents-plugins`, `m04-mcp`, `m05-knowledge-for-agents`, `m06-salesforce-agent-toolbelt`, `m07-ai-native-sdlc`, `m07a-architecture`, `m08-autonomy-guardrails`: `notes.md`, `assignment.md`, `metrics.md`; and `README.md` in m02 to m08 and m07a.
- Touched (changed): `README.md` (repo layout section, pointer to CLAUDE.md and LOG.md), `.gitignore` (`.claude/settings.local.json`, `.DS_Store`), `modules/m01-agent-landscape/README.md` (improved).
- Touched (created): `.claude/settings.json` (permissions), `.claude/commands/log.md` (`/log` command).
- Commit: "Set up Claude Code project structure and worklog" on main.
- Time / tokens / defects: ~5 min. Defects: CodeMie could not write `.claude/` (permission guard) and briefly overwrote `.gitignore`, restored before commit.

### 10:22 - Repo root as Obsidian vault
- What: Made the repo root the Obsidian vault so CLAUDE.md, LOG.md, modules/ and docs/ are visible and editable in Obsidian. Moved `.obsidian/` from the nested `FDE - ACADEMNY/` vault to the root and removed that folder (it only had Obsidian's default `Welcome.md`). Ignored Obsidian per-device state in `.gitignore`. Noted the vault in `CLAUDE.md`.
- Touched: `.obsidian/` (moved), `FDE - ACADEMNY/` (removed), `.gitignore`, `CLAUDE.md`, `LOG.md`.
- Commit: "Make repo root the Obsidian vault" on main.
- Time / tokens / defects: ~3 min. Defects: none.

### 11:03 - Module 1 readings in the wiki
- What: Added one Obsidian note per Module 1 reading (Claude Code docs "How Claude Code works", the ReAct paper, Anthropic's "Building effective agents"), each with source, key ideas, course relevance and wikilinks. Linked them from the m01 README and the pre-reading section of notes.md. Tried CodeMie first (`codemie-claude --task`) but it could not fetch or write because the FDE-Academy workspace is not yet trusted in Claude Code; the session wrote the notes instead.
- Touched: `modules/m01-agent-landscape/readings/` (3 notes, created), `modules/m01-agent-landscape/README.md`, `modules/m01-agent-landscape/notes.md`, `LOG.md`.
- Commit: "Add Module 1 readings to the wiki" on main.
- Time / tokens / defects: ~6 min. Defects: CodeMie blocked by workspace trust (no files written).
