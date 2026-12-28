# แม่แบบ spec หน้าจอ / Screen spec template

หนึ่งไฟล์ต่อหนึ่งหน้าจอ ชื่อ `<screen-slug>.md` ร่างโดย `/screen-spec` แล้วทีมแก้และอนุมัติ `/build-prototype` จะไม่ทำงานจนกว่า Status เป็น `approved`
One file per screen. Drafted by `/screen-spec`, edited and approved by the team.
`/build-prototype` refuses to run until Status is `approved`.

spec หน้าจอบอกว่า **หน้าจอนี้ต้องตอบอะไร และอะไรสำคัญกว่าอะไร** ไม่บอกหน้าตา (สี ฟอนต์ ขนาด อยู่ใน DESIGN.md) เพื่อให้ 3 แนวทางต่างกันได้จริง
A screen spec says what the screen must answer and what matters more. It never sets the look,
so the three directions can still differ.

---

# Screen: [ชื่อหน้าจอ / screen name]

- **สถานะ / Status**: draft / approved (โดย / by ____ วันที่ / on ____)
- **ผู้ใช้และเป้าหมาย / User and goal**: [ใคร] ต้องการ [ทำอะไร] เพื่อ [ตัดสินใจหรือทำงานอะไร]
- **ขั้นใน journey / Journey steps**: [[user-journey]] Journey _ ขั้น _ ถึง _
- **FR ที่ครอบคลุม / Requirements covered**: FR-__, NFR-__
- **หลักฐานที่หน้าจอนี้ต้องตอบ / Evidence this screen answers**: P_, D_, A_
- **โครงจาก sketch / Structure from sketch**: `sketches/____` (หรือ "ยังไม่มี / none yet")
- **เนื้อหา / Content file**: [[content/____]]

## สิ่งที่ต้องแสดง เรียงตามความสำคัญ / Must show, in priority order

ข้อ 1 ต้องเห็นได้โดยไม่ต้องเลื่อน (ถ้ามี NFR เรื่องจอแรก) / Item 1 must be visible without scrolling.

| ลำดับ / # | สิ่งที่ต้องแสดง / What | ทำไม (หลักฐาน) / Why (evidence) | FR |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## การกระทำของผู้ใช้ / User actions

| การกระทำ / Action | ผลที่เกิด / Result | FR |
|---|---|---|
| | | |

## สถานะ / States (ข้อความอยู่ในไฟล์ content / text in the content file)

- ว่างหรือไม่มีข้อมูล / Empty:
- กำลังโหลด / Loading:
- ผิดพลาด / Error:
- สำเร็จ / Success:

## ไม่อยู่ในหน้าจอนี้ / Not on this screen

- [สิ่งที่ตั้งใจไม่ใส่ และย้ายไปไว้ที่ไหน / what is left out on purpose, and where it goes]

## รูปแบบที่ต้องระวังในหน้าจอแบบนี้ / Generic patterns to watch here

- [จากรายการใน CLAUDE.md ที่มักเกิดกับหน้าจอประเภทนี้ / from the CLAUDE.md list]

## เกณฑ์ที่ใช้ตรวจ / Acceptance criteria to check

[[acceptance-criteria]]: FR-__ AC-_, NFR-__ AC-_

## คำถามที่ยังเปิด / Open questions

-
