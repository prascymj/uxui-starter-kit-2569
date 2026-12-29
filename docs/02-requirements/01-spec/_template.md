# Requirement spec template

This is a template, not a spec. `/capture-requirement` creates `YYYYMMDD-NN-<slug>.md` in this
format. Files starting with `_` are not counted as specs. `FR-xx` below are placeholders.

---

# Requirement: [title]

## Introduction

[The problem and the users in 2 or 3 lines. Link the POV: [[pov]]]

## Scope

- In:
- Out:

## Functional requirements

Say what the user must be able to **do or see**, not how it looks (color, font, and layout belong in DESIGN.md and the screen spec).

| ID | Requirement | Detail | Priority | Evidence |
|---|---|---|---|---|
| FR-xx | [what the user does or sees] | [conditions, defaults, exceptions] | High / Medium / Low | P_, D_, A_ |

## Non-functional requirements

| ID | Area | Requirement (measurable) | Evidence |
|---|---|---|---|
| NFR-xx | e.g. information order, accessibility, privacy, language | e.g. "visible without scrolling at 390 x 844" | |

## Good and weak examples

| Weak | Good | Why |
|---|---|---|
| The system must be easy to use | The user finds a free seat within 30 seconds without help (P2, P4) | Measurable, and cites evidence |
| The home page has a big blue button | The user can start a booking from the home page in one step (P1) | A requirement does not set the visual style |
| A dashboard that shows everything | The manager sees the number of incidents in the chosen month compared with the month before (D3) | Says exactly what is seen |
