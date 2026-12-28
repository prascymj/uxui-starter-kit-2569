---
name: design-system
description: >
  After a direction is chosen, extract the components it actually uses into DESIGN.md section 4
  (purpose, tokens, states, measured contrast, snippet, do and don't, reason) and build a
  specimen page. Never invents components ahead of screens. Use when the user types
  /design-system or says "document our components", "build the design system", "ทำ design system".
---

# Design system: extract, do not invent

## Gate

Stop if no direction has been chosen in the decision log, or if `DESIGN.md` tokens are incomplete.

## Steps

1. Read the chosen direction's HTML and `notes.md`, `DESIGN.md`, and the decision log.
2. List the parts used more than once or certain to be reused (for example an answer block, a
   figure with comparison, a table, a notice, a select). Ask the team to confirm the list.
   Only parts that exist on a real screen are allowed.
3. For each component write in `DESIGN.md` section 4: name and purpose; tokens used; every state
   (default, focus, disabled, error, and data states like empty); contrast measured in the
   browser; an HTML and CSS snippet; do and don't (one line each); reason = decision log row or
   evidence code.
4. Build `docs/03-design/design-system.html`: every component in every state, using only the
   tokens, with the contrast values printed beside them. This is the specimen the team submits
   and can recreate as Figma components.
5. When a later screen needs a new component, add it here with its reason; never add a
   component "for later".
6. Log. Suggest next: `/sync-test-plan`.
