---
name: capture-evidence
description: >
  Check the team's evidence cards against their own notes (docs/01-research/notes/) and fill the
  quotes, counts and open questions in docs/01-research/evidence-card.md. Never invents quotes, numbers, personas or codes. Use when
  the user types /capture-evidence or says "summarize our interviews", "make the evidence card",
  "สรุปผลสัมภาษณ์", "ทำการ์ดหลักฐาน".
---

# Capture evidence (Empathize)

## Steps

1. List `docs/01-research/notes/`. If it is empty, stop: tell the team the card needs real notes
   first. Never offer to generate example users or personas.
2. Read the notes the user names (or all of them if few). Also read `interview-log.md`.
3. Update `evidence-card.md` (Edit, do not rewrite what the team wrote):
   - Cards: never add or reword cards. Check the team's cards against the notes and report those
     with no source. If there are no cards yet, ask the team to write them first (Week 3 lab).
   - Quotes: exact words from the notes with the code; never paraphrase inside quote marks.
   - Numbers: count only what the notes support, naming the codes ("4 of 5: P1 P2 P4 P5").
   - Key insight: offer 2 or 3 candidates, each with codes, marked `[team to choose]`.
   - Still unknown: questions the notes cannot answer, marked `[NEEDS INTERVIEW]`.
4. Report what was extracted, which notes are thin, and any personal data found in the notes
   (names, phone numbers) that the team must remove. Do not copy it.
5. Append one entry to `docs/06-log/{YYYYMMDD}-log.md` (date from `date +%Y%m%d`).

## Rules

- Nothing on the card that is not in the notes. Documents (`D`) and audits of an existing system
  (`A`) are allowed as evidence, but say in the report that they do not replace interviews.
- Next step to suggest (do not run): `/define-pov`.
