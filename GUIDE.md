# วิธีใช้ UX/UI Starter Kit / How to use the kit

อ่านครั้งเดียวก่อนเริ่ม ทุกขั้นบอกว่า AI ช่วยอะไร และทีมต้องตัดสินใจอะไร
Read once before you start. Each step says what the AI does and what the team decides.

---

## หลักคิด: ทำไมงาน AI ดูเหมือนกัน / Why AI output looks alike

ทุกจุดที่ทีมไม่ได้ตัดสินใจ AI จะเติมด้วยคำตอบที่พบบ่อยที่สุด ทุกทีมที่เว้นช่องเดียวกันจึงได้คำตอบเดียวกัน วิธีแก้คือไม่เหลือช่องว่างในสิ่งที่ทำให้งานเป็นของทีม
Wherever you do not decide, the AI fills in the most common answer. Leave no gaps in what makes
the design yours.

| สิ่งที่ทำให้งานเป็นของทีม / What makes it yours | ใครทำ / Who | อยู่ที่ไหน / Where |
|---|---|---|
| สิ่งที่ผู้ใช้พูดและทำ / What users said and did | ทีม / team | `01-research/evidence-card.md` |
| ข้อความบนหน้าจอ / Words on the screen | ทีม / team | `03-design/content/` |
| โทน สี ฟอนต์ เอกลักษณ์ / Tone, look, signature | ทีม / team | `03-design/DESIGN.md` |
| แบบไหนถูก และเพราะอะไร / Which option and why | ทีม / team | `03-design/decision-log.md` |
| ทางเลือก layout, โค้ด, การตรวจ / Options, code, checks | AI | `01-prototypes/`, รายงาน / reports |

---

## สัปดาห์ไหนใช้อะไร / What to use in each week

คู่มือแลบ (อาจารย์แจกแยก) เป็นหลัก kit เป็นตัวช่วย ถ้าคำสั่งใช้ไม่ได้ ให้กรอกไฟล์เองหรือทำใน Figma ไม่เสียคะแนน
The lab guide (given separately) comes first. If a command does not work, fill in the file yourself or use Figma. You do not lose points.

| Week | ทีมทำเอง / The team does | ไฟล์ / File | AI ช่วยได้หลังจากนั้น / AI may help after that |
|---|---|---|---|
| 1 | Team, topic, heuristic evaluation | `README.md`, `01-research/heuristic-evaluation.md` | (none) |
| 2 | Interview guide, consent, interviews | `01-research/interview-log.md`, `notes/P1.md` | Find leading questions |
| 3 | Evidence cards, persona, journey today (Figma) | `01-research/evidence-card.md` | `/capture-evidence` |
| 4 | POV, HMW, user stories, feature list | `01-research/pov.md`, `02-requirements/01-spec/user-stories.md`, `03-design/feature-list.md` | `/define-pov`, `/audit-backlog` |
| 5 | Card sort, sitemap, tree test | `03-design/ia.md` | Summarize real results |
| 6 | Hand sketches, concept, wireframes | `03-design/sketches/`, `decision-log.md` | Other layouts, after the concept is chosen |
| 7 to 8 | Mood board, `DESIGN.md` sections 1 to 3 | `03-design/moodboard/`, `DESIGN.md` | `/check-design` |
| 9 | Real text for the key screen, three bets, choice | `03-design/content/`, `screen-specs/`, `01-prototypes/` | `/screen-spec`, `/build-prototype`, `/converge` |
| 10 | Accessibility and ethics tests | `04-testing/a11y-report.md` | `/audit-prototype` (not a replacement for your own tests) |
| 11 | Component inventory, two components | `03-design/DESIGN.md` section 4 | `/design-system` |
| 12 to 14 | Test plan, 5 real testers, findings | `04-testing/test-plan.md`, `02-test-result/` | `/sync-test-plan` |
| 15 | Contribution file, AI-use statement | `05-retrospectives/` | (none for the reflection) |

`/capture-requirement`, `/sync-feature-journey` และ backlog ใช้หรือไม่ก็ได้ วิชานี้ใช้ user story รหัส US เป็นหลัก
`/capture-requirement`, `/sync-feature-journey`, and the backlog are optional. This course uses user stories (US codes).

---

## 1. Empathize: `/capture-evidence`, `/define-pov`

สัมภาษณ์และสังเกตผู้ใช้จริงก่อนเปิด AI เพื่อทำหน้าจอ บันทึกใน `interview-log.md` และ `notes/P1.md` ...
Interview and observe real people first. Then:

```
/capture-evidence
```

ทีมเขียนการ์ดเองก่อน แล้ว AI ตรวจกับบันทึก เติมคำพูดตรงพร้อมรหัส ตัวเลขที่นับได้ และข้อค้นพบ 2 ถึง 3 ข้อให้ทีมเลือก ถ้าไม่มีบันทึก skill จะหยุด ไม่สร้างผู้ใช้สมมติ
You write the cards first. The AI checks them against the notes and adds exact quotes with codes, counts, 2 or 3 candidate insights for you to choose. No notes, no card.

ทีมเขียน POV เอง แล้ว `/define-pov` จะตรวจว่าอ้างหลักฐานครบไหม และเสนอ HMW
Write your POV, then `/define-pov` checks it and suggests HMW wordings.

## 2. Define: `/capture-requirement`, `/audit-backlog`, `/sync-feature-journey`

```
/capture-requirement นักศึกษาต้องเห็นที่นั่งว่างใกล้ตัวโดยไม่ต้องเดินหา (P2, P4)
```

ได้ FR/NFR ที่มีรหัส ระดับความสำคัญ และรหัสหลักฐาน ข้อไหนไม่มีหลักฐาน AI จะถาม ไม่แต่งให้
Numbered requirements with priority and evidence. No evidence, it asks.

```
/sync-feature-journey
```

ได้ feature list แบบ MoSCoW และ user journey พร้อมแผนภาพ Mermaid ช่อง "คิดหรือรู้สึก" และ "จุดติดขัด" มาจากหลักฐานเท่านั้น ถ้าไม่มีจะเขียนว่า `[NEEDS INTERVIEW]`
A MoSCoW feature list and Mermaid journeys. Feelings and pain points come only from evidence.

## 3. Frame: ทีมเขียน DESIGN.md แล้ว `/check-design`

ขั้นนี้กำหนดว่างานจะเป็นของทีมแค่ไหน ทำด้วยกันทั้งทีม
This step decides how distinctive your work will be. Do it together.

- **content/**: ข้อความจริงทุกหน้าจอทุกสถานะ ในภาษาของผู้ใช้ / real text for every screen and state
- **DESIGN.md ส่วนที่ 1**: โทน 3 คำพร้อมเหตุผล, คำที่ไม่พูด, mood board ที่ถ่ายเอง, องค์ประกอบเอกลักษณ์ / identity
- **DESIGN.md ส่วนที่ 2**: ทุก token มีค่าและเหตุผล / every token with a value and a reason
- **DESIGN.md ส่วนที่ 3**: แพลตฟอร์ม, WCAG 2.2 AA, 4 สถานะ, ข้อจำกัดจากการศึกษา / constraints

```
/check-design
```

รายงานส่วนที่ขาด คำนวณ contrast เขียน CSS ถ้าติดเรื่องไหน AI เสนอ 3 ทางเลือกให้ทีมเลือก
Reports gaps, computes contrast, writes the CSS. Stuck? It offers three options; you pick.

**แล้ว sketch ด้วยมือ** (Crazy-8s) ถ่ายรูปเก็บใน `03-design/sketches/` ก่อนสั่ง AI ทำหน้าจอแรก
**Then sketch by hand** before the first AI screen.

## 4. Prototype: `/screen-spec`, `/build-prototype`, `/converge`, `/audit-prototype`

```
/screen-spec หน้าค้นหาที่นั่ง
```

ได้ spec หน้าจอ 1 หน้า: ผู้ใช้และเป้าหมาย ขั้นใน journey FR ที่ครอบคลุม **สิ่งที่ต้องแสดงเรียงตามความสำคัญพร้อมหลักฐาน** การกระทำ สถานะ และสิ่งที่ไม่อยู่ในหน้าจอนี้ ไม่มีเรื่องหน้าตา ทีมแก้แล้วเปลี่ยนเป็น `Status: approved` ก่อน AI ถึงจะสร้างหน้าจอได้
A one-page screen spec: what the screen must show, in priority order, with evidence; no visual
style. The team edits it and sets `Status: approved`; only then can the AI build screens.

```
/build-prototype หน้าค้นหาที่นั่ง
```

AI ถามว่า 3 แนวทางควรต่างกันอย่างไร ต้องต่างกันที่คำถามเชิงออกแบบ (อะไรมาก่อน ความหนาแน่น การนำทาง) และอย่างน้อย 1 แนวทางต้องลองหน้าตาที่ต่างออกไปด้วย สีต่างกันอย่างเดียวไม่นับ
The AI asks how A, B, C should differ: real design questions, and at least one direction also
tries a different look. Colour alone is not a direction.

ได้ไฟล์ A, B, C มีสถานะปกติและสถานะอื่นที่มีข้อความแล้ว (แลบ 9 ขอ 2 สถานะ ฉบับสุดท้ายครบ 4) ผลการวัดจริง (contrast, ขนาดปุ่ม, ตำแหน่งคำตอบ) และ `notes.md` ที่บอกว่า AI ตัดสินใจเองตรงไหน
You get A, B, C with the normal state and the other states you wrote text for (2 in Lab 9, all 4 in the final version), real measurements, and the decisions the AI made itself.

```
/converge
```

ทีมให้คะแนนเทียบหลักฐาน 0 ถึง 2 แล้วเลือก AI ร่างแถว decision log และทำหน้าเทียบกรอบมือถือ `compare.html` ถ้าเสมอกัน ให้หาหลักฐานเพิ่ม ไม่ใช่เลือกตามความชอบ
You score against evidence and choose. A tie means more evidence, not taste.

แก้ด้วยมือ แล้ว `/audit-prototype` (รายงานอย่างเดียว ใช้กับหน้าจอระบบเดิมได้ด้วย)
Edit by hand, then `/audit-prototype` (report only; works on an existing system's screen too).

## 5. System: `/design-system`

หลังเลือกแนวทางแล้วเท่านั้น AI สกัด component ที่ใช้จริงลงใน `DESIGN.md` ส่วนที่ 4 พร้อมสถานะ contrast ที่วัดได้ และเหตุผล แล้วทำหน้า `design-system.html` ไว้ส่งงานและนำไปทำ component ใน Figma ต่อได้
Only after a direction is chosen. Components that exist on real screens, with states, measured
contrast and reasons, plus a specimen page.

## 6. Test: `/sync-test-plan`

ได้ acceptance criteria แบบ Given-When-Then ที่วัดได้ แผนทดสอบ และ test case แล้วทดสอบกับผู้ใช้จริง ใส่บันทึกใน `04-testing/02-test-result/` แล้วรันอีกครั้งเพื่อสรุปผล AI ไม่จำลองผู้ใช้
Measurable Given-When-Then criteria, a test plan and cases. Test with real users; the AI never
simulates them.

## 7. ส่งงาน / Submit

- decision log (จำนวนขั้นต่ำตามที่อาจารย์กำหนด / minimum set by the instructor)
- `05-retrospectives/ai-use-statement.md`
- `06-log/` เป็นบันทึกการใช้ AI / as your AI log

---

## ประหยัด token / Keeping token cost low

- สั่งงานให้ครบในข้อความเดียว / Give the whole request in one message.
- ทีละหน้าจอ / One screen per run.
- ตรวจทีละหน้าจอ ไม่สั่งตรวจทั้งโปรเจกต์ / Audit one screen at a time.
- เริ่ม session ใหม่ทุกขั้น ไฟล์คือความจำ ไม่ใช่แชต / New session per step; the files are the memory.
