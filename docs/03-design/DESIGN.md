# Design system (DESIGN.md)

**ทีมเป็นคนเขียนไฟล์นี้ ไม่มี skill ใดสร้างให้** (หลักเดียวกับ starter kit v1) ไฟล์นี้เริ่มว่างโดยตั้งใจ
kit ของ Intro2SE v2 มีค่าเริ่มต้นสำเร็จรูปมาให้ (น้ำเงิน, ฟอนต์ระบบ, มุมโค้ง 12px, เงา) และหลายทีมใช้ตามนั้น งานจึงหน้าตาเหมือนกัน
**The team writes this file; no skill creates it** (the v1 rule). It starts empty on purpose.

- `/check-design` ตรวจความครบ คำนวณ contrast และเขียน CSS จากตาราง / checks completeness, computes contrast, writes the CSS
- `/design-system` เพิ่ม component ในส่วนที่ 4 หลังเลือกแนวทางแล้วเท่านั้น / adds components to section 4, only after a direction is chosen
- ทุกค่าต้องมีเหตุผลที่อ้างผู้ใช้ บริบท หรือหลักฐาน "สวยดี" ไม่ใช่เหตุผล / every value needs a reason; "looks nice" is not one

## 1. ตัวตน / Identity

- ชื่อผลิตภัณฑ์ / Product name:
- คำคุณศัพท์ 3 คำของโทน / Three tone words: 1. ____ 2. ____ 3. ____
- ทำไมโทนนี้เหมาะกับผู้ใช้ (อ้างหลักฐาน) / Why (cite evidence):
- คำที่เราไม่พูด / We never say:
  -
- Mood board (`moodboard/`, ประมาณ 6 ภาพ / about 6 images):

| ไฟล์ / File | แสดงอะไร / Shows | ทำไมเข้ากับผู้ใช้ / Why it fits |
|---|---|---|
| | | |

- องค์ประกอบเอกลักษณ์ / Signature element: อะไร / what, ใช้ที่ไหน / where, ทำไมเป็นของเรา / why ours
- สิ่งที่ตั้งใจไม่ใช้ / Deliberately avoided:
  -

## 2. Tokens

| Token | ค่า / Value | เหตุผล / Reason | Contrast (`/check-design`) |
|---|---|---|---|
| `--color-primary` | | | |
| `--color-on-primary` | | | on primary: |
| `--color-secondary` | | | |
| `--color-bg` | | | |
| `--color-surface` | | | |
| `--color-border` | | | non-text only |
| `--color-text` | | | on bg: |
| `--color-muted` | | | on bg: |
| `--color-success` | | | |
| `--color-warning` | | | |
| `--color-danger` | | | |
| `--font-heading` | | ต้องรองรับภาษาไทย / must support Thai | |
| `--font-body` | | ต้องรองรับภาษาไทย / must support Thai | |
| type scale | | | |
| spacing scale | | | |
| `--radius` | | | |
| `--shadow` | | หรือ "none" พร้อมเหตุผล / or "none" with a reason | |

ฟอนต์ไทยที่ควรพิจารณา / Thai fonts to consider: Noto Sans Thai, IBM Plex Sans Thai, Sarabun, Prompt, Kanit, Anuphan, Bai Jamjuree, Chakra Petch.

```css
:root {
  /* /check-design writes this block from the table above */
}
```

## 3. ข้อจำกัดและ accessibility / Constraints and accessibility

- แพลตฟอร์มและขนาดจอ / Platform and size: (เช่น มือถือ 390 x 844 / e.g. mobile 390 x 844), เพราะ / because:
- ภาษาของหน้าจอ / Interface language:
- WCAG 2.2 AA: contrast 4.5:1, focus, labels, tap 44 x 44 px, text 16 px, colour not the only signal
- ทุกหน้าจอหลักมี 4 สถานะ / Every key screen: empty, loading, error, success
- ข้อจำกัดจากการศึกษา / Limits from research:
  -

## 4. Components (เพิ่มโดย `/design-system` / added by `/design-system`)

ว่างจนกว่าจะเลือกแนวทางใน `/converge` แต่ละ component มี: หน้าที่, token ที่ใช้, สถานะ, contrast ที่วัดได้, โค้ดตัวอย่าง, ใช้และห้ามใช้, เหตุผล (แถวใน decision log หรือรหัสหลักฐาน)
Empty until a direction is chosen. Each component: purpose, tokens, states, measured contrast, snippet, do and don't, reason (decision log row or evidence code).
