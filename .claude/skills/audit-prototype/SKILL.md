---
name: audit-prototype
description: >
  Report-only audit of ONE screen (HTML file, URL or screenshot): coverage of its FRs and
  acceptance criteria, generic patterns, invented content, token violations and measured
  accessibility. Works on an existing system's screen too (to audit a "before"). Use when the
  user types /audit-prototype or says "audit this screen", "does this look AI-generated",
  "ตรวจหน้าจอ", "ตรวจ prototype".
---

# Audit prototype (report only)

## Steps

1. Ask which screen if not given. Open it in a browser at the target size from `DESIGN.md`
   (for an existing system without DESIGN.md, ask for the size; default 390 x 844).
2. **Measure, do not estimate**, and report each with the exact location:
   - **First screen**: what is visible without scrolling; where the screen's main answer or
     action starts (px) against the viewport height.
   - **Coverage**: each "must show" item of the screen spec (in its order), each FR for this
     screen and each acceptance criterion it can be checked against: covered / partly / missing.
   - **Generic patterns** (CLAUDE.md list): for each found, a justification in the decision log
     (`justified, log #n`) or `justify or replace`.
   - **Content**: text not in `03-design/content/` (likely invented), placeholders, leftovers.
   - **Tokens**: hard-coded values not in `DESIGN.md`.
   - **Accessibility**: lowest text contrast (computed from rendered colours), controls under
     44 px (count), missing labels, missing focus style, text under 16 px, missing states,
     sideways scroll.
3. List what the screen does well and should keep.
4. Summary: counts per group and the three findings that most stop the screen from serving its
   user. Do not edit the screen. Do not judge whether a human or an AI made it.
