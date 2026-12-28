---
name: build-prototype
description: >
  Build THREE deliberately different directions (A, B, C) for ONE screen as self-contained HTML
  in docs/03-design/01-prototypes/, using only DESIGN.md tokens and the team's content, with a
  normal state and at least one other state. At least one direction must also vary the look. Adapted from starter kit v1. Use
  when the user types /build-prototype or says "prototype the X screen", "give us options",
  "ทำ prototype", "ทำ mockup".
---

# Build prototype: three directions for one screen

## Gate

Stop and name the missing step if any of these is true:

- the screen has no spec in `screen-specs/` with `Status: approved` (run `/screen-spec`; never
  approve it yourself);
- `/check-design` would not give Ready: CSS block empty, a token without a reason, or a text pair
  under 4.5:1;
- the screen has no content file.

If `sketches/` is empty, remind the team, but continue.

## Steps

1. **Which screen.** Ask if not given. One screen per run. Read its approved screen spec: the
   "must show" items, actions, states and "not on this screen" are binding for every direction. The
   order may change only when order is the agreed axis; item 1 must still be visible without scrolling.
2. **Version folder.** If no prototype exists, create `{YYYYMMDD}-01-v1/`. If versions exist, ask
   with 3 options: new version, edit the latest (แนะนำ for small changes), edit another.
3. **Agree three axes** that answer real design questions from the journey's or evidence card's pain points
   (information order, density, navigation model, what comes first). Different colours alone are
   not different directions. **At least one direction must also vary the visual identity**: for
   it, propose an alternative token set in `notes.md` with a reason for every value; the team
   accepts or rejects it, and it never overwrites `DESIGN.md`. Wait for the team's answer.
4. **Build** `A-{axis}.html`, `B-{axis}.html`, `C-{axis}.html`. Each one:
   - pastes the `:root` block and uses only those variables (or the proposed alternative set for
     the visual direction);
   - uses content verbatim; gaps show `[CONTENT NEEDED: ...]`;
   - has the normal state and the other states written in the content file (at least one; the
     lab asks for two in total, all four by the final version), switchable by a prototype bar that hides itself inside an iframe
     (`if (window.self !== window.top)`);
   - is correct at the platform width in `DESIGN.md` section 3; no sideways scroll;
   - shows every "must show" item of the spec, and item 1 without scrolling when the spec says so;
   - meets the accessibility rules (labels, focus, contrast, 44 px targets);
   - uses no emoji, no icon-in-a-circle placeholders; inline SVG or text labels only.
   - may load the team's fonts from Google Fonts; no other external request. Values with no token
     (line height, border width) are allowed if listed in `notes.md`.
5. **Measure in a browser** at the target size: text contrast (lowest pair), controls under
   44 px, sideways scroll, where the main answer of the screen sits relative to the first
   screen. Fix failures before reporting and record them. No browser: compute contrast from the CSS, list
   what was not measured, and ask the team to open the files on a phone.
6. **`notes.md`** in the folder: the axes, the FRs covered, three decisions per direction that
   the spec did not specify, any generic pattern used and why, the measurements, fixes made.
7. Report paths and suggest `/converge`. Do not pick a winner. Log.
