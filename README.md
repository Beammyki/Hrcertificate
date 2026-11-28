# ระบบออกเกียรติบัตร Pegasus Next

> เว็บหน้าเดียวสำหรับกรอกชื่อผู้รับ ดูตัวอย่างเกียรติบัตร และบันทึกเป็น PDF

## ทำงานอย่างไร

1. เปิด `index.html` ใน browser
2. แก้ชื่อในช่องกรอก แล้ว JavaScript อัปเดตข้อความบนตัวอย่างเกียรติบัตรทันที
3. กดปุ่มดาวน์โหลดเพื่อให้ `html2pdf.js` แปลงส่วนเกียรติบัตรเป็น PDF

## Tech Stack

- HTML/CSS/JavaScript — ฟอร์มและ template อยู่ในไฟล์เดียว ไม่ต้องมี framework หรือ backend
- `html2pdf.js` ผ่าน CDN — สร้าง PDF จาก element ที่ browser render อยู่
- ภาพใน `images/` และ HTML — ใช้เป็นกราฟิกประกอบ certificate

การใช้ client-side PDF ทำให้ไม่ต้องส่งชื่อไป server แต่มีข้อแลกเปลี่ยนเรื่องฟอนต์/การจัดหน้าและการโหลด CDN ต้องตรวจไฟล์ PDF ใน browser จริงก่อนพิมพ์

## วิธีใช้งาน

```bash
git clone https://github.com/Beammyki/Hrcertificate.git
cd Hrcertificate
python -m http.server 8000
```

เปิด `http://localhost:8000` ใน browser ตรวจตัวอย่าง แล้วดาวน์โหลด PDF ต้องมีอินเทอร์เน็ตเพื่อโหลดไลบรารีจาก CDN ไม่มี npm install, build script หรือ test suite ใน repo นี้

## Deploy

โฮสต์ `index.html` และ `images/` เป็น static website บน Cloudflare Pages หรือบริการอื่น หน้าเว็บไม่ต้องมี Node server หรือ database

## จุดแข็งและข้อจำกัด

**จุดแข็ง**
- เปลี่ยนชื่อแล้วเห็นผลทันทีและดาวน์โหลด PDF ได้จากหน้าเดียว
- ใช้งานง่ายโดยไม่ต้องติดตั้งระบบหลังบ้าน

**ข้อจำกัด**
- source มีชื่อเริ่มต้นที่กรอกไว้ล่วงหน้า ควรล้างหรือเปลี่ยนเป็น placeholder ก่อนใช้งาน/เผยแพร่เพื่อไม่ให้สร้างเอกสารผิดคน
- การจัดหน้า PDF ขึ้นกับ browser และฟอนต์ที่โหลดจาก CDN
- ไม่มีระบบเก็บรายชื่อหรือทดสอบอัตโนมัติ; ตรวจภาษาไทย ขนาดหน้า และผลลัพธ์ PDF ก่อนใช้จริง

## ไฟล์สำคัญ

- `index.html` — form, certificate template และ PDF generation
- `images/` — ภาพประกอบ
