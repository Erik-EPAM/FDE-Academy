---
description: Append an entry for this session to LOG.md
---

Add an entry to `LOG.md` for the work done in this session.

1. Get the current time: `TZ=America/Argentina/Buenos_Aires date '+%Y-%m-%d %H:%M'`.
2. If there is no `## YYYY-MM-DD` heading for today, add one at the end of the file.
3. Append at the bottom of today's section, following the format at the top of `LOG.md`:
   - `### HH:MM - short title`
   - What: what was done.
   - Touched: files, org settings, local config, installs.
   - Commit: hash and message, if any.
   - Time / tokens / defects: if known.
4. No secrets, usernames, emails or org IDs.

Extra context from the user: $ARGUMENTS
