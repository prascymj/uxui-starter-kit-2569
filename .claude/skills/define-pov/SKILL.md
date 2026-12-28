---
name: define-pov
description: >
  Check the team's POV statement against the evidence card and suggest How-Might-We wordings in
  docs/01-research/pov.md. Never writes the POV for the team. Use when the user types /define-pov
  or says "define the problem", "write HMW", "point of view", "ตั้งโจทย์", "เขียน POV".
---

# Define: POV and HMW

## Steps

1. Read `evidence-card.md`. If it has no evidence, stop and say what is missing. If the key insight is
   not chosen yet, still do step 2 when the team has a POV, then ask them to choose and stop before step 4.
2. If the team wrote a POV, check each part: does it cite a code? List claims with no evidence.
   Do not rewrite it in your words.
3. If there is no POV, show the template and ask the team to write the first version. Stop here.
4. Add 5 to 8 HMW wordings that differ in scope (narrow, broad, reversed, emotional,
   constraint-based) with Source = `AI`. The team marks which to keep and why.
5. Log one entry. Suggest next: the team writes `user-stories.md`, then `/audit-backlog`.
