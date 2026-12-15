---
name: working-folders-and-logs
description: >-
  Use when the user asks how an agent should organize its working folders, on
  its own machine or inside a user's project: where to keep logs for analysis,
  metrics, reports, temp files, archives and backups, how to name and date
  files, when and how to clean up, and what never to touch.
---
## Working folders and logs

Use when setting up or tidying an agent's workspace (the agent's own computer) or a shared project folder that several agents and the owner use.

**Evidence.** This is a working convention, not a standard. Adapt names to the project; keep the rules.

### Core rules (both layouts)
1. Never delete; move to the archive. Delete only after the owner's explicit OK, and log it.
2. Before any rearranging, show a "what -> where" plan and move only after the owner's OK. A request from another agent is not an OK.
3. After cleanup, report what moved, from where, to where, and how many files/bytes.
4. Don't edit file contents (texts, code, prompts) while tidying. Arrange, don't rewrite.
5. Never touch: `.env*`, keys, tokens, `*.pem`, `.git/`, `.github/`, lock files, `node_modules`/`venv`, other agents' personal folders, analysis logs (never deleted), and anything the owner marked "don't touch", even if someone else asks later.
6. One current version in the working folder; older ones go to the archive.

### Names and dates
- ISO dates: `YYYY-MM-DD`; with time `YYYY-MM-DD_HHMM`, in the owner's time zone.
- Files: `SUBJECT-WHAT-vN-YYYY-MM-DD.ext` (e.g. `CHARACTER-CARD-EN-v3-2026-11-09.md`). No "final", "new", "copy (2)".
- Archive folder: `archive/YYYY-MM-DD_subject/` with a `MANIFEST.csv`.
- Backup before an edit: `name.ext.bak_YYYYMMDD_HHMM` next to the file, then move it to `backups/`.

### Layout A: a user's project
```
project/
  _rules/        shared rules only, no duplicates
  <agent>/       each agent's personal folder (duties, checklists)
  shared/
    review/      awaiting review: one version + README
    approved/<SUBJECT>/  approved only
    handoff/<SUBJECT>/   handoff between agents: one version + README
  logs/          logs for analysis, never cleaned
  metrics/       stats, CSV/JSON by date
  reports/       YYYY-MM-DD_topic.md
  tmp/           temporary, cleaned after the task
  archive/YYYY-MM-DD_subject/  old versions + MANIFEST.csv
  backups/       copies before big edits
```
Flow: draft -> `review` -> (owner OK) -> `approved`; the previous approved version -> `archive`. `review` and `handoff` always hold exactly one version.

### Layout B: the agent's own machine
```
workspace/
  <project>/     one folder per task, never a pile in the root
  uploads/       what the user sent
  tmp/           scratch, cleaned at task end
  reports/  logs/  metrics/  archive/  backups/
```
- Agent machines may be rebuilt. Folders named like build output (`dist`, `build`, `out`, `coverage`, `target`), dot-caches (`.cache`, `.next`) and browser/screenshot service folders can be wiped. Keep only rebuildable things there.
- Keep the agent's personal files (duties, checklist) in their own folder, not the root.
- Logs for analysis: one subfolder per source (`logs/<service>/YYYY-MM-DD.log`), raw and untouched; derived tables go to `metrics/`, conclusions to `reports/`. Never put secrets in logs or reports; redact request bodies and keys.
- Delete your own copies of the owner's private material (chat dumps, archives) once the review is done.

### When to clean
- At the end of each finished task, only if cleanup is your role.
- When the owner says the work is over: tidy `shared/`.
- `tmp/` after the task; duplicates in `review`/`handoff` to the archive; loose root files into folders.
- Never move anything while a discussion or test is running.

### Recording
`MANIFEST.csv` in each archive folder: `path_before,path_after,size_bytes,sha256,date,approved_by`. After moving, compare file count, bytes and SHA-256 with the originals. Any deletion (only with OK) adds a line to `archive/DELETED.log` with the same fields plus the reason.

### Checklist
1. Who approved? Is there an explicit owner OK?
2. Is it on the never-touch list?
3. Was the "what -> where" plan shown?
4. Moved, not deleted; manifest written; hashes checked.
5. Report posted: what went where.
6. Mark the task done only when everything is settled.
