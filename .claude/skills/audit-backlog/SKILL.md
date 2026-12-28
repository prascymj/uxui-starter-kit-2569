---
name: audit-backlog
description: >
  Report-only check that backlog.md matches every file in docs/02-requirements/01-spec/ and that
  every US/FR/NFR cites real evidence codes. Use when the user types /audit-backlog or says
  "check the backlog", "ตรวจ backlog".
---

# Audit backlog (report only)

## Steps

1. If `backlog.md` has no rows, audit `user-stories.md` only: story form, evidence code present and
   found in the evidence card or notes, at least one testable criterion, not everything Must. Then stop.
   Otherwise grep all IDs in `01-spec/` (ignore files starting with `_`) and in `backlog.md`.
2. Report in one table: missing from backlog, in backlog but not in any spec (orphan), title or
   priority different, evidence code missing, evidence code not found in `evidence-card.md` or `notes/`.
3. Recommend the fix for each row (usually `/capture-requirement`). Do not edit any file.
4. Ask before treating an orphan as deleted: 3 options (restore to spec, archive, keep and mark).
