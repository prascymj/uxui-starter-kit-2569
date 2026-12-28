# UX/UI Starter Kit v2 (ภาคเรียน 2/2569)

**ใช้ AI ออกแบบ โดยงานไม่ดูเป็นงาน AI / Use AI to design, without your design looking AI-made.**
วิชา UX/UI Design for Engineers สำนักวิชาเทคโนโลยีดิจิทัลประยุกต์ มหาวิทยาลัยแม่ฟ้าหลวง

## ที่มา / Where it comes from

kit นี้สร้างต่อจาก **AI-SDLC Starter Kit v1** ที่ใช้ในวิชา Intro2SE: โครงโฟลเดอร์ `docs/` แบบ Obsidian, รหัส FR/NFR, backlog, feature list แบบ MoSCoW, user journey แบบ Mermaid, acceptance criteria แบบ Given-When-Then และหลักสำคัญที่สุดของ v1 คือ **ทีมเขียน `DESIGN.md` เอง ไม่มี AI สร้างให้**

สิ่งที่เปลี่ยนจาก v1: ตัดเอกสารเทคนิค (architecture, API, DB, phase plan) ออก เพิ่มขั้นหลักฐานจากผู้ใช้ การสร้าง 3 แนวทาง การเลือกโดยอ้างหลักฐาน การตรวจรูปแบบสำเร็จรูป และ design system ที่สกัดจากงานจริง และทำงานในแชตหลักแบบ v2 เพื่อประหยัด token

This kit builds on the Intro2SE **AI-SDLC Starter Kit v1**: the Obsidian `docs/` vault, FR/NFR
IDs, backlog, MoSCoW feature list, Mermaid user journeys, Given-When-Then acceptance criteria, and
v1's key rule: **the team writes `DESIGN.md`; no AI creates it.** Technical design documents are
removed; user evidence, three directions, evidence-based choice, a generic-pattern audit and an
extracted design system are added. Skills run inline, as in v2, to keep token use low.

## ทำไม v2 ของ Intro2SE ทำให้งานเหมือนกัน / Why Intro2SE screens looked alike

| Intro2SE v2 | สิ่งที่เกิด / What happened | kit นี้ / This kit |
|---|---|---|
| มี design system สำเร็จรูป (น้ำเงิน, มุม 12px, เงา) / shipped a default look | หลายทีมใช้ตามนั้น / many teams kept it | `DESIGN.md` ว่าง ทุกค่ามีเหตุผล / empty, every value needs a reason |
| AI แต่งข้อความตัวอย่าง / AI invented sample content | headline สูตรเดียวกันทุกงาน / same headlines everywhere | ใช้ข้อความของทีมเท่านั้น / team content only |
| prototype ครั้งละแบบ / one prototype | ผลแรกของ AI กลายเป็นงาน / first output became the design | 3 แนวทาง แล้วเลือกด้วยหลักฐาน / three directions, chosen by evidence |
| ไม่มีบันทึกเหตุผล / no record of why | อธิบายไม่ได้ว่าทำไม / nobody could explain | decision log ทุกการตัดสินใจ / decision log |

## ขั้นตอน / The flow (12 skills)

| ขั้น / Stage | Skill | ผลลัพธ์ / Output |
|---|---|---|
| Empathize | `/capture-evidence` | การ์ดหลักฐานจากบันทึกจริง / evidence card from real notes |
| | `/define-pov` | ตรวจ POV, เสนอ HMW / POV check, HMW options |
| Define | `/capture-requirement` | FR/NFR ที่อ้างหลักฐาน + backlog / evidence-linked FR/NFR |
| | `/audit-backlog` | รายงานความสอดคล้อง / consistency report |
| | `/sync-feature-journey` | feature list (MoSCoW) + user journey (Mermaid, จุดติดขัด / pain points) |
| Frame | ทีมเขียน `DESIGN.md` + `content/` แล้ว `/check-design` | contrast, CSS, ความพร้อม / readiness |
| | (sketch ด้วยมือ / hand sketches, Crazy-8s) | |
| Prototype | `/screen-spec` | spec หน้าจอ: ต้องแสดงอะไร เรียงลำดับ ทีมอนุมัติ / what the screen must show, in order; team approves |
| | `/build-prototype` | 3 แนวทาง อย่างน้อย 2 สถานะ วัดผลจริง / 3 directions, at least 2 states, measured |
| | `/converge` | คะแนน, decision log, หน้าเทียบกรอบมือถือ / scores, log, comparison page |
| | `/audit-prototype` | รายงาน: จอแรก, coverage, รูปแบบสำเร็จรูป, accessibility / report |
| System | `/design-system` | component จากงานจริง + specimen / extracted components |
| Test | `/sync-test-plan` | acceptance criteria, แผนทดสอบ, test case / test plan and cases |

รันทีละขั้น ดูผล แล้วค่อยตัดสินใจขั้นต่อไป / Run one step, look, then decide the next.

## เริ่มใช้ / Quick start

1. สร้าง repository ของทีมจาก kit นี้ ตั้งเป็น **private** แล้วกรอก `README.md` / Create your team repository from this kit, keep it **private**, and fill in `README.md`.
2. เปิดด้วย coding agent (Claude Code, Codex, Cursor, Gemini CLI) ซึ่งจะอ่าน `CLAUDE.md` หรือ `AGENTS.md` เอง / Open it in your coding agent.
3. อ่าน `GUIDE.md` 1 รอบ / Read `GUIDE.md` once.
4. เริ่มจากสัมภาษณ์ ไม่ใช่สั่ง AI / Start with interviews, not prompts.

## แผนที่โฟลเดอร์ / Folder map

```
README.md                     ทีม หัวข้อ ลิงก์ / team, topic, links (your file)
CLAUDE.md                     กติกา / rules (AGENTS.md points here)
GUIDE.md                      วิธีใช้ทีละขั้น / step-by-step guide
docs/                         Obsidian vault
  00-archived/
  01-research/                heuristic-evaluation, interview-log, notes/, evidence-card, pov
  02-requirements/            01-spec/ (user-stories.md, _template.md), backlog
  03-design/                  ia, feature-list, user-journey, screen-specs/ (_template.md), DESIGN.md,
                              content/, moodboard/, sketches/, 01-prototypes/, decision-log
  04-testing/                 a11y-report, acceptance-criteria, test-plan, test-cases/, 02-test-result/
  05-retrospectives/          ai-use-statement, contribution-template
  06-log/                     หนึ่งรายการต่อการทำงานของ AI / one entry per AI action
.claude/skills/               12 skills
```

## กฎทอง / Golden rules

- **หลักฐานก่อนหน้าจอ / Evidence before screens.**
- **ทีมเป็นเจ้าของ DESIGN.md / The team owns DESIGN.md.**
- **3 แนวทาง ไม่ใช่ 1 / Three directions, not one.**
- **ทุกการเลือกมีเหตุผลใน decision log / Every kept choice has a logged reason.**
- **วัดจริง ไม่เดา / Measure, do not estimate.**
- **ใช้รหัส ไม่ใช้ชื่อ / Codes, not names (PDPA).**

สัปดาห์ไหนใช้ไฟล์ใด ดูตารางใน `GUIDE.md` / Which file in which week: see the table in `GUIDE.md`.
