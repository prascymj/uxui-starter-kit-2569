---
name: sync-feature-journey
description: >
  Build or update docs/03-design/feature-list.md (features with MoSCoW) and user-journey.md
  (journeys with Mermaid diagrams, pain points and evidence) from backlog.md. Adapted from
  starter kit v1. Use when the user types /sync-feature-journey or says "make the feature list",
  "map the user journey", "ทำ user journey", "ทำ feature list".
---

# Sync feature list and user journeys

## Steps

1. Read `user-stories.md`, and `backlog.md` with the spec rows it links to if it has any. Read `evidence-card.md` and `pov.md`.
2. **Feature list.** Group FR/NFR into features that mean something to users. Summary table first
   (# | feature | one line | MoSCoW | IDs | users | evidence), then one heading per feature.
   MoSCoW from priority: สูง = Must have, กลาง = Should have, ต่ำ = Could have (stories already state it); a feature takes
   the highest priority among its IDs. Never set Won't have without asking.
   If unsure where an ID belongs, ask with 3 options, recommended first.
3. **Journeys.** One journey per role or situation. Each has a `flowchart TD` Mermaid block
   (labels in `["..."]`, FR code in each node, decision nodes `{"...?"}` for optional steps) and
   a step table: action, thinking or feeling, pain point, FR, evidence. The diagram and table
   match exactly.
   - "Thinking or feeling" and "pain point" come only from evidence codes. If there is none,
     write `[NEEDS INTERVIEW]`. Never imagine a user's feelings.
4. Edit, do not rewrite, when files have content. Keep what the team wrote.
5. **New needs found.** If a journey needs something that has no FR, finish the rest, then list
   it under `## NEEDS_NEW_REQUIREMENT` in your report and suggest `/capture-requirement`.
6. Log. Suggest next: `/screen-spec` for each key screen; the team writes `DESIGN.md` and content, then `/check-design`.

## Rules

- Never edit `backlog.md` or `01-spec/` here.
