# แม่แบบ requirement spec / Requirement spec template

ไฟล์นี้เป็นแม่แบบ ไม่ใช่ spec จริง `/capture-requirement` สร้างไฟล์ใหม่ชื่อ `YYYYMMDD-NN-<slug>.md` ตามรูปแบบนี้ (ไฟล์ที่ขึ้นต้นด้วย `_` ไม่ถูกนับเป็น spec)
This is a template, not a spec. `/capture-requirement` creates `YYYYMMDD-NN-<slug>.md` in this
format. Files starting with `_` are not counted as specs. `FR-xx` below are placeholders.

---

# Requirement: [ชื่อเรื่อง / title]

## บทนำ / Introduction

[ปัญหาและผู้ใช้ 2 ถึง 3 บรรทัด อ้าง [[pov]] / the problem and users in 2 or 3 lines, link the POV]

## ขอบเขต / Scope

- ในขอบเขต / In:
- นอกขอบเขต / Out:

## Functional requirements

บอกว่าผู้ใช้ต้อง **ทำอะไรได้หรือเห็นอะไร** ไม่ใช่หน้าตา (สี ฟอนต์ layout อยู่ใน DESIGN.md และ screen spec)
Say what the user must be able to do or see, not how it looks.

| รหัส / ID | ความต้องการ / Requirement | รายละเอียด / Detail | ระดับ / Priority | หลักฐาน / Evidence |
|---|---|---|---|---|
| FR-xx | [ผู้ใช้ทำหรือเห็นอะไร] | [เงื่อนไข ค่าเริ่มต้น ข้อยกเว้น] | สูง / กลาง / ต่ำ | P_, D_, A_ |

## Non-functional requirements

| รหัส / ID | ด้าน / Area | ความต้องการ (วัดได้) / Requirement (measurable) | หลักฐาน / Evidence |
|---|---|---|---|
| NFR-xx | เช่น ลำดับข้อมูล, accessibility, ความเป็นส่วนตัว, ภาษา | เช่น "เห็นโดยไม่ต้องเลื่อนที่จอ 390 x 844" | |

## ตัวอย่างข้อที่ดีและไม่ดี / Good and weak examples

| ไม่ดี / Weak | ดี / Good | ทำไม / Why |
|---|---|---|
| ระบบต้องใช้งานง่าย / The system must be easy to use | ผู้ใช้หาที่นั่งว่างได้ภายใน 30 วินาทีโดยไม่ต้องช่วย (P2, P4) / finds a free seat within 30 s unaided | วัดได้และอ้างหลักฐาน / measurable, cites evidence |
| หน้าแรกมีปุ่มสีน้ำเงินใหญ่ / A big blue button on home | ผู้ใช้เริ่มจองได้จากหน้าแรกในขั้นตอนเดียว (P1) / can start a booking in one step | requirement ไม่กำหนดหน้าตา / no visual style in a requirement |
| มีแดชบอร์ดสรุปทุกอย่าง / A dashboard with everything | ผู้บริหารเห็นจำนวนเหตุของเดือนที่เลือกเทียบเดือนก่อน (D3) / sees the month's count vs last month | เจาะจงว่าเห็นอะไร / says exactly what is seen |
