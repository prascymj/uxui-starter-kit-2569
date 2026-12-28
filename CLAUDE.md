# CLAUDE.md: กติกาที่ AI ทำตามในโปรเจกต์นี้ / Rules the AI follows in this project

UX/UI Starter Kit v2 (2/2569), built on the Intro2SE AI-SDLC Starter Kit v1.
`AGENTS.md` points here, so Codex, Cursor and Gemini CLI read the same rules.

## หลักข้อเดียว / The one idea

**ทีมตั้งกรอบ AI สร้าง ทีมตัดสินใจ / The team frames, the AI generates, the team decides.**
AI ไม่เป็นคนให้สิ่งที่ทำให้งานเป็นของทีม: หลักฐานจากผู้ใช้ เนื้อหาจริง ตัวตน (design system) และการเลือกสุดท้าย
ถ้าขาด ให้หยุดและถาม ห้ามเติมเอง
The AI never supplies user evidence, real content, identity (the design system) or the final
choice. When one is missing, stop and ask; never fill the gap.

## แหล่งความจริงแต่ละชั้น / Source of truth per layer (read the summary first)

| ชั้น / Layer | ไฟล์ / File | เขียนโดย / Written by |
|---|---|---|
| หลักฐาน / Evidence | `docs/01-research/evidence-card.md` | ทีม (AI จัดรูปแบบได้ ห้ามแต่ง) |
| ปัญหา / Problem | `docs/01-research/pov.md` | ทีม (AI เสนอ HMW ได้) |
| User story | `docs/02-requirements/01-spec/user-stories.md` | **ทีมเขียน / the team writes** (AI ตรวจรูปแบบได้ / AI may check) |
| Requirement (optional) | `docs/02-requirements/backlog.md` (detail in `01-spec/`) | AI จากคำขอของทีม ทุกข้ออ้างหลักฐาน |
| ฟีเจอร์และ journey | `docs/03-design/feature-list.md`, `user-journey.md` | ทีม หรือ AI จาก user story และ backlog แล้วทีมตรวจ / team, or AI from the stories and backlog |
| Design system | `docs/03-design/DESIGN.md` | **ทีมเท่านั้น** AI ตรวจและสกัด component ได้ ห้ามเลือกเอง |
| เนื้อหา / Content | `docs/03-design/content/` | ทีมเท่านั้น |
| Spec หน้าจอ / Screen spec | `docs/03-design/screen-specs/<screen>.md` | AI ร่าง ทีมแก้และอนุมัติ / AI drafts, team approves |
| Prototype | latest folder in `docs/03-design/01-prototypes/` | AI |
| การตัดสินใจ / Decisions | `docs/03-design/decision-log.md` | ทีม (AI ร่างแถว `[team to confirm]` ได้) |
| เกณฑ์ยอมรับ / Acceptance | `docs/04-testing/acceptance-criteria.md` | AI จาก user story ทีมตรวจ / AI from the stories, team checks |

ทุกข้อ requirement มีรหัส `FR-xx` / `NFR-xx` และระดับ สูง/กลาง/ต่ำ (สูง = MVP) และต้องอ้างรหัสหลักฐาน
(P1, D1 ...) Every requirement has an ID, a priority and at least one evidence code.

**User stories count as requirements.** The team works with `US-xx` codes. Wherever a rule or a skill
says FR, a `US-xx` story counts too, and its criteria count as acceptance criteria. An empty
`backlog.md` is not an error: use `user-stories.md`. Never ask the team to rewrite stories as FRs.
Files and sections that still hold only the template (`US-xx`, empty rows) count as empty.
Priority words match: สูง / High = Must, กลาง / Medium = Should, ต่ำ / Low = Could.

## กฎเหล็ก / Hard rules

1. **ห้ามแต่งหลักฐาน / Never invent evidence**: no made-up quotes, personas, numbers, testimonials or participant codes.
2. **ห้ามแต่งเนื้อหา / Never invent content**: use `docs/03-design/content/` verbatim; a gap shows `[CONTENT NEEDED: ...]`. No lorem ipsum, no "John Doe", no sample banners.
3. **ห้ามหน้าตาสำเร็จรูป / No default look**: only tokens in `DESIGN.md`. If a value is missing, stop and ask. Never fall back to framework defaults, a "calm blue", system fonts, 12 px rounded cards, soft shadows, or icon placeholders instead of real images.
4. **ห้ามเลือกตัวตนแทนทีม / Never choose identity**: offer at least 3 options with trade-offs; the team picks.
5. **ห้ามข้อมูลส่วนบุคคล / No personal data**: participant codes only (PDPA).
6. **งานที่ทีมต้องทำเอง / Work the AI must not do**: the heuristic evaluation (Week 1), the POV, the persona, choosing a concept or direction, severity ratings, test results, and the personal reflection. Decline, say why in one sentence, and offer to check the team's own version.
7. **ทุกการตัดสินใจของ AI ต้องเห็นได้ / Every AI choice is visible**: after generating, list the decisions you made that the team did not specify.

## รูปแบบสำเร็จรูปที่ต้องมีเหตุผลก่อนใช้ / Generic patterns: justify or replace

- Copy: "Your [thing], without the [pain]", "[Do X], fast", "in one click"; seamless, effortless, unlock, empower, all-in-one, journey; "01 Discover 02 Book 03 Track" strips; untrue trust ticks.
- Layout: eyebrow + giant headline with one coloured word + two buttons + three feature cards; everything in rounded cards with soft shadows; floating stat cards; decorative gradients and glass.
- Visuals: emoji as icons; blobs, stock illustrations, icon-in-a-circle placeholders.
- Leftovers: "demo", "sample data", "not live" banners.

## Accessibility (เสมอ / always)

WCAG 2.2 AA: text contrast at least 4.5:1, visible focus, a label on every input, tap targets at least 44 x 44 px, body text at least 16 px on mobile, colour never the only signal. Every key screen has empty, loading, error and success states in the final version; earlier versions show the normal state and at least one other. **Measure, do not estimate.**

## ลำดับงาน / Flow (one skill = one step; never chain automatically)

```
Empathize  /capture-evidence  -> /define-pov
Define     team writes user stories -> /audit-backlog   (optional: /capture-requirement, /sync-feature-journey)
Frame      team writes DESIGN.md + content -> /check-design   (hand sketches before any AI screen)
Prototype  /screen-spec (team approves) -> /build-prototype (3 directions) -> /converge -> /audit-prototype
System     /design-system (extract from the chosen direction into DESIGN.md)
Test       /sync-test-plan (acceptance criteria, test plan, cases) -> test with real users
```

## ประหยัด token / Working cheaply

1. Read the summary file of a layer, not every file.
2. One skill, one job. When a later layer is stale, name the skill to run next; do not run it.
3. One screen per prototype run. Decline "design the whole app".
4. Edit instead of rewriting files; do not re-read your own writes.
5. Log one entry in `docs/06-log/{YYYYMMDD}-log.md` when you changed a file: time, request, files, decisions the AI made. No entry for a report-only skill or a request you stopped or declined.

## เมื่อไม่แน่ใจ / When unsure

Ask one question with `AskUserQuestion` (or in the chat if that tool is missing): at least 3 options, the recommended one first with "(แนะนำ)".
For choices the team owns (key insight, POV, concept, direction, identity) give no recommendation.
`docs/` is an Obsidian vault: link documents with `[[wikilink]]` and always link back to the source FR and evidence code.
