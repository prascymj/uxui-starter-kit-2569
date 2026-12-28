---
name: check-design
description: >
  Check that DESIGN.md (identity, tokens with reasons, constraints) and the content files are
  complete before any screen is generated; compute contrast and write the CSS block. Never
  chooses identity or tokens. Use when the user types /check-design or says "check our design
  system", "are we ready to prototype", "make our CSS", "ตรวจ DESIGN.md".
---

# Check DESIGN.md before prototyping

As in starter kit v1, no skill creates `DESIGN.md`: the visual identity is the team's decision.

## Steps

1. **Completeness table** (report): identity (tone words, never-say, mood board, signature),
   every token row (value **and** reason), constraints. Then list the content files that exist and which
   states they cover. Missing content is a note, not a failure: in Week 8 the team has none yet, and
   `/build-prototype` checks the one screen it builds. Mark complete / partial / empty.
2. **If the team is stuck on one item and asks for help**, offer at least 3 contrasting options
   for that item only, each tied to an evidence code, each with one trade-off. Do not write any
   choice into the file until the team picks.
3. **Build the CSS** only when every token row has a value and a reason: write the `:root` block
   (font stacks: the team's font, then the generic `sans-serif` or `serif` only as a loading fallback),
   compute contrast for every text and background pair and fill the column. Any text pair under
   4.5:1: flag it and propose the nearest passing value of the same hue; the team decides.
   Check that both fonts are known to include Thai (the list in `DESIGN.md`); if unsure, ask the team to test.
4. Report the table and one of two results. **Ready**: every token has a value and a reason, the CSS
   block is written, all text pairs reach 4.5:1 and `--color-border` reaches 3:1, and tone words and
   platform are filled. **Not ready**: list what blocks. Empty mood board, never-say list, signature or
   content is a reminder, not a block. Text colours are `text`, `muted`, `on-primary` (on primary), and
   `success`, `warning`, `danger` when used for text; check them on both bg and surface.
   Also point out any reason whose evidence code does not support it. Log.

## Rules

- A token without a reason is not complete. Do not add components here (that is `/design-system`).
- Remind the team to sketch the key screen by hand (Crazy-8s, photos in `03-design/sketches/`)
  before the first `/build-prototype`.
