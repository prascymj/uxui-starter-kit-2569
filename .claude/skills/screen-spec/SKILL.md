---
name: screen-spec
description: >
  Draft a one-page screen spec in docs/03-design/screen-specs/<screen>.md: the user and goal,
  journey steps, FRs covered, what the screen must show in priority order with evidence, actions,
  states, what is left out, and the acceptance criteria to check. Never sets the visual style.
  The team edits and approves it before /build-prototype. Use when the user types /screen-spec or
  says "write the spec for the X screen", "screen brief", "เขียน spec หน้าจอ".
---

# Screen spec (one screen, team approves)

## Steps

1. Ask which screen if not given. One screen per run.
2. Read what exists: `user-stories.md`, `ia.md`, `feature-list.md`, `user-journey.md`, the rows in
   `backlog.md` and their spec file (optional), `evidence-card.md`, the screen's content file,
   `acceptance-criteria.md` if it exists. Do not read DESIGN.md: the spec must not depend on it.
   Stop only if there are no user stories and no backlog rows, or no evidence card. A journey kept in
   Figma or a missing backlog does not stop you: write what is missing under Open questions.
3. Fill `screen-specs/<screen-slug>.md` from `screen-specs/_template.md` with Status `draft`:
   - **Must show, in priority order**: each item with its evidence code and FR. Order by the
     journey's pain points and the evidence, not by habit. If an NFR requires something on the
     first screen, it is item 1.
   - **Not on this screen**: what you left out and where it belongs, so the screen stays focused.
   - **Generic patterns to watch**: those from CLAUDE.md likely on this kind of screen.
   - Missing content: `[CONTENT NEEDED: ...]`. Missing evidence for an item: say so; do not invent.
   - No colours, fonts, sizes, layouts or component names. If you catch yourself describing the
     look, move it to Open questions for the team.
4. Report the open questions and ask the team to edit and set `Status: approved (by name, date)`.
   Never approve it yourself.
5. Log. Suggest next: `/build-prototype <screen>` after approval.
