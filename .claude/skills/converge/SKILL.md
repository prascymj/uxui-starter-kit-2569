---
name: converge
description: >
  Help the team compare the directions against the evidence, record the choice in the decision
  log, and build a side-by-side phone-frame comparison page. The team scores and decides. Use
  when the user types /converge or says "compare the directions", "which one", "update the
  decision log", "เทียบแนวทาง", "เลือกแบบ".
---

# Converge: compare against evidence, team decides

## Steps

1. If `01-prototypes/` has no directions (and the team gives no Figma link or images), stop and suggest
   `/build-prototype`. Read the version's `notes.md` if there is one, the screen spec, `evidence-card.md` and the journey steps the screen serves.
2. **Empty scoring table** in chat: rows = the screen spec's "must show" items, evidence
   codes, pain points and High FRs for this screen; columns = directions. The team scores 0 to 2 per cell. Never pre-fill scores. If asked
   for your view, give it separately, labelled as the AI's opinion.
3. **Ties**: if the top directions tie, say what evidence would break the tie and add it to
   `[NEEDS INTERVIEW]` or the test plan. Do not break it with taste.
4. **Decision log**: after the team decides, draft rows (element, AI proposed or before, team
   decided, evidence) with Member `[team to confirm]`. List AI-made decisions from `notes.md`
   still to accept or reject.
5. **Comparison page** `compare.html` in the version folder: the original screen (if any) and
   every direction in phone frames side by side at the target size, each with where the main
   answer sits, the key changes with decision log numbers, and the score. Plain frames, no
   decorative device mock-ups.
6. Log. Suggest next: hand edits, then `/audit-prototype`; after the final choice, `/design-system`.
