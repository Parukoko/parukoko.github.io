# parukoko.github.io

Personal portfolio of Tanachaya Thum-ariya. Plain HTML, no build step.

## วิธีขึ้น GitHub Pages

1. สร้าง repo ใหม่บน GitHub ชื่อ `parukoko.github.io` (ต้องตรงกับ username) แบบ Public
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (ลากวางบนหน้าเว็บ GitHub ได้เลย รวม `.nojekyll` และโฟลเดอร์ `fonts`)
3. ไปที่ Settings → Pages → Source เลือก `Deploy from a branch`, branch `main`, โฟลเดอร์ `/ (root)` แล้วกด Save
4. รอ 1–2 นาที เว็บจะขึ้นที่ https://parukoko.github.io

ถ้าใช้คำสั่ง git:

```
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/parukoko/parukoko.github.io.git
git push -u origin main
```

## แก้ข้อมูล

ข้อความทั้งหมดอยู่ใน `index.html`
- ประสบการณ์: `const jobs`
- โปรเจกต์: `const projects`
- การนำเสนอ: `const talks`
- คำแปลภาษาไทยของข้อความคงที่: `const TH`

เปลี่ยนเรซูเม่: แทนที่ `resume.pdf` และ `resume.webp` (ภาพตัวอย่าง)

## ฟอนต์

IBM Plex Sans Thai โดย IBM ใช้สัญญาอนุญาต SIL Open Font License 1.1 (ไฟล์ fonts/OFL-IBMPlexSansThai.txt) ใช้ได้ทั้งงานส่วนตัวและงานเชิงพาณิชย์
