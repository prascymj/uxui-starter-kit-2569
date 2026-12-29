# Screen spec template

One file per screen, named `<screen-slug>.md`. Drafted by `/screen-spec`, edited and approved by the team.
`/build-prototype` refuses to run until Status is `approved`.

A screen spec says **what the screen must answer and what matters more**. It never sets the look (color, font, and size are in DESIGN.md),
so the three directions can still differ.

---

# Screen: [screen name]

- **Status**: draft / approved (by ____ on ____)
- **User and goal**: [who] wants to [do what] so that they can [decide or finish what]
- **Journey steps**: [[user-journey]] Journey _ steps _ to _
- **Requirements covered**: FR-__, NFR-__
- **Evidence this screen answers**: P_, D_, A_
- **Structure from sketch**: `sketches/____` (or "none yet")
- **Content file**: [[content/____]]

## Must show, in priority order

Item 1 must be visible without scrolling (if there is an NFR about the first screen).

| # | What | Why (evidence) | FR |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## User actions

| Action | Result | FR |
|---|---|---|
| | | |

## States (the text is in the content file)

- Empty:
- Loading:
- Error:
- Success:

## Not on this screen

- [what is left out on purpose, and where it goes]

## Generic patterns to watch here

- [from the list in CLAUDE.md: the ones that often appear on this kind of screen]

## Acceptance criteria to check

[[acceptance-criteria]]: FR-__ AC-_, NFR-__ AC-_

## Open questions

-
