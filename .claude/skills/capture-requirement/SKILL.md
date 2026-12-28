---
name: capture-requirement
description: >
  Turn a raw need (from the POV, a meeting, a stakeholder document) into numbered FR/NFR in
  docs/02-requirements/01-spec/, each linked to evidence, and update backlog.md. Adapted from
  starter kit v1. Use when the user types /capture-requirement or says "write a requirement",
  "add a feature", "update the backlog", "เขียน requirement", "เพิ่มความต้องการ".
---

# Capture requirement

## Steps

1. **Context.** Read `user-stories.md` first: if a story already covers the need, say so and stop; a new
   FR links to its `US-xx`. List `01-spec/` (ignore files starting with `_`; `_template.md` is the format); grep all `FR-\d+` and `NFR-\d+` to find the next free numbers
   (IDs are unique across the project). Get today's date with `date +%Y%m%d`.
2. **Evidence first.** Read `evidence-card.md` and `pov.md`. Each new FR/NFR must cite at least
   one evidence code. If a raw need has no evidence, ask: add evidence, mark it
   `[NO EVIDENCE: assumption]` at Low priority, or drop it. Never invent a code.
3. **New file or existing file.** If the need extends an existing spec, ask with 3 options
   (append to that file (แนะนำ when same topic), new file linked by `[[wikilink]]`, replace and
   archive the old file to `00-archived/`).
4. **Clarify.** For every unclear point (scope, priority, which users), ask one question with at
   least 3 options, the recommended one first with "(แนะนำ)". Do not guess.
5. **Write the spec** `01-spec/{YYYYMMDD}-{NN}-{slug}.md` following `01-spec/_template.md`: intro, scope, FR table
   (ID | requirement | detail | priority | evidence), NFR table if needed
   (ID | area | requirement | evidence). Priority: สูง (MVP) / กลาง / ต่ำ.
   UX requirements describe what the user must be able to do or see, not the visual style.
6. **Update `backlog.md`**: add or edit only the affected rows, in the right priority table,
   status `Backlog`.
7. **Log** the files, IDs, questions asked and answers. Suggest next: `/audit-backlog` or
   `/sync-feature-journey`, then `/screen-spec` per key screen.

## Rules

- Never assume a tech stack. Never reuse an ID. Always spec + backlog + log together.
