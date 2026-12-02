# Design Contract — สัญญาดีไซน์สำหรับสั่ง AI

ใช้คู่กับ `design-playbook.html` และ `tokens.json`
เป้าหมาย: ล็อกการตัดสินใจเรื่องสี ตัวอักษร ระยะ และสิ่งที่ห้าม ก่อนปล่อยให้ AI สร้างหน้า

## วิธีใช้ใน 4 ขั้น

1. เลือก 1 ทิศทางจากแปดแบบใน `design-playbook.html` (บทที่ 02)
2. คัดลอกบล็อก “สัญญาดีไซน์” ด้านล่าง แล้วแทนค่าใน `[ ]`
3. วางเป็นข้อความแรกก่อนคำสั่งงานทุกครั้ง หรือใส่ใน system prompt ของโปรเจกต์
4. ตรวจงานด้วย 20 ข้อท้ายไฟล์นี้ ก่อนส่งให้คนอื่นดู

---

## สัญญาดีไซน์ (คัดลอกทั้งบล็อก)

```text
บทบาท: คุณคือ senior product designer และ frontend engineer ที่ทำงานกับทีมไทย
งาน: ออกแบบและสร้าง [ชื่อหน้า] สำหรับ [ผลิตภัณฑ์] ให้ [กลุ่มผู้ใช้]
เป้าหมาย: ผู้ใช้ต้องทำ [สิ่งเดียว] ได้สำเร็จภายใน [เวลา/จำนวนคลิก]

ทิศทาง: [ชื่อทิศทาง] — [บุคลิก 3 คำ]
ล็อกโทเคนต่อไปนี้ ห้ามเปลี่ยนโดยไม่อธิบายเหตุผล:
  --bg: [hex]        --surface: [hex]
  --ink: [hex]       --ink-2: [hex]
  --muted: [hex]     --line: [hex]
  --accent: [hex]    --on-accent: [hex]
  display: [ฟอนต์ + น้ำหนัก]
  body: [ฟอนต์ + น้ำหนัก]
  radius: [ค่า] · border: [ค่า] · shadow: [ค่า]

กฎโครงสร้าง:
- กริด 12 คอลัมน์ จัดซ้ายเป็นหลัก ไม่จัดกลางทั้งหน้า
- หนึ่งหน้าจอมีปุ่ม primary เดียว
- ลำดับชั้นสามระดับชัด: หัวข้อ เนื้อหา ข้อความรอง
- ระยะห่างตามสเกล 4/8 และแยกจังหวะในกลุ่ม ระหว่างกลุ่ม และระหว่าง section
- ภาษาไทย line-height 1.65-1.8 และไม่ใช้ uppercase หรือ letter-spacing กับคำไทย

ห้าม:
- gradient ม่วง-ฟ้า, blob เบลอ, glassmorphism
- อิโมจิแทนไอคอน และไอคอนคนละชุด
- ข้อความ lorem ipsum หรือข้อความปลอม
- hero จัดกลาง การ์ดสามใบเท่ากันทุก section
- hover เด้ง scale และ animation ที่ไม่จำเป็น
- ตัวอักษรเนื้อหาต่ำกว่า 14px บนมือถือ
- สี hex นอกโทเคนที่ให้ไป

ข้อความ: ภาษาไทย ใช้ข้อความจริงที่สมจริง ตัวเลขต้องมีที่มาหรือติดป้ายว่าตัวอย่าง

ผลลัพธ์ตามลำดับ:
1. สรุปการตัดสินใจ 5 ข้อที่เลือก และเหตุผลสั้น ๆ
2. โครงหน้าเป็นข้อ ๆ ก่อนเขียนโค้ด
3. โค้ดที่รันได้ในสแตก [HTML/CSS หรือ React/Next.js]
4. รายการสิ่งที่ยังไม่ทำและเหตุผล
5. checklist ว่าผ่านข้อใดใน 20 ข้อ

เกณฑ์ผ่าน: อ่านรู้เรื่องเมื่อถอดสีออก, คอนทราสต์ 4.5:1, ใช้งานด้วยคีย์บอร์ดได้, ไม่มีข้อความปลอม
```

---

## 12 ข้อห้ามที่ต้องแนบไปด้วยทุกครั้ง

1. พื้นหลัง gradient ม่วง-ฟ้า หรือวงกลมเบลอ
2. การ์ดมุมโค้ง 16-24px พร้อมเงานุ่มทุกใบ
3. ฟอนต์เดียว (Inter/Sarabun) น้ำหนัก 400 กับ 700 ทั้งหน้า
4. Hero จัดกลางพร้อมปุ่มคู่และภาพลอย
5. อิโมจิหรือไอคอนคนละชุดแทนไอคอนจริง
6. คำโฆษณาลอย ๆ เช่น โซลูชันครบวงจร ล้ำสมัย พลิกโฉม
7. ระยะห่าง 24px เท่ากันหมดทุกจุด
8. ข้อความสีเทาอ่อนบนขาวทั้งหน้า
9. ปุ่ม primary หลายปุ่มแย่งกันเด่นในหน้าเดียว
10. การ์ดสามใบขนาดเท่ากันทุก section
11. Hover เด้ง scale 1.05 ทุกองค์ประกอบ
12. ข้อความ lorem ipsum หรือ placeholder ค้างในงานส่ง

---

## โทเคนแปดทิศทาง

```css
/* 01 Editorial Ink */
[data-theme="editorial"]{
  --t-bg:#F7F4EC; --t-surface:#FFFCF5;
  --t-ink:#14110F; --t-ink2:#3B3730;
  --t-muted:#6E665C; --t-line:#DDD5C5;
  --t-accent:#A8342A; --t-accent2:#1F4E46; --t-on:#FFF8F0;
  --t-radius:2px; --t-bw:1px; --t-shadow:none;
  --t-display:"Fraunces","Noto Serif Thai",Georgia,serif;
  --t-body:"IBM Plex Sans Thai",system-ui,sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:600; --t-track:-.012em;
}

/* 02 Swiss Signal */
[data-theme="swiss"]{
  --t-bg:#FFFFFF; --t-surface:#F6F6F6;
  --t-ink:#0A0A0A; --t-ink2:#2E2E2E;
  --t-muted:#6B6B6B; --t-line:#E2E2E2;
  --t-accent:#D91E14; --t-accent2:#111111; --t-on:#FFFFFF;
  --t-radius:0px; --t-bw:1px; --t-shadow:none;
  --t-display:"Archivo","IBM Plex Sans Thai",Helvetica,sans-serif;
  --t-body:"IBM Plex Sans Thai","Archivo",Helvetica,sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:700; --t-track:-.03em;
}

/* 03 Hard Edge — accent เป็นพื้นเท่านั้น ใช้ #2447FF สำหรับข้อความ */
[data-theme="brutalist"]{
  --t-bg:#F2EFE4; --t-surface:#FFFFFF;
  --t-ink:#111111; --t-ink2:#222222;
  --t-muted:#5A5A5A; --t-line:#111111;
  --t-accent:#E3FF3F; --t-accent2:#2447FF; --t-on:#111111;
  --t-radius:0px; --t-bw:2px; --t-shadow:5px 5px 0 #111111;
  --t-display:"Archivo Black","Kanit",sans-serif;
  --t-body:"IBM Plex Sans Thai","Archivo",sans-serif;
  --t-mono:"Space Mono",ui-monospace,monospace;
  --t-dw:800; --t-track:0em;
}

/* 04 Night Terminal */
[data-theme="terminal"]{
  --t-bg:#0B0D0E; --t-surface:#121618;
  --t-ink:#E6EDF3; --t-ink2:#C3CCD4;
  --t-muted:#8B969F; --t-line:#242C31;
  --t-accent:#3DDC84; --t-accent2:#F0B429; --t-on:#06130B;
  --t-radius:4px; --t-bw:1px; --t-shadow:none;
  --t-display:"IBM Plex Sans Thai","JetBrains Mono",sans-serif;
  --t-body:"IBM Plex Sans Thai","JetBrains Mono",sans-serif;
  --t-mono:"JetBrains Mono",ui-monospace,monospace;
  --t-dw:600; --t-track:0em;
}

/* 05 Soft Nordic */
[data-theme="nordic"]{
  --t-bg:#FAF7F1; --t-surface:#FFFFFF;
  --t-ink:#2A2823; --t-ink2:#4C4841;
  --t-muted:#767065; --t-line:#E6DFD2;
  --t-accent:#5C6B4E; --t-accent2:#9E5639; --t-on:#FBFCF7;
  --t-radius:14px; --t-bw:1px;
  --t-shadow:0 1px 2px rgba(42,40,35,.06),0 10px 24px -14px rgba(42,40,35,.22);
  --t-display:"Fraunces","Noto Serif Thai",Georgia,serif;
  --t-body:"Inter","IBM Plex Sans Thai",system-ui,sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:500; --t-track:-.015em;
}

/* 06 Quiet Luxury */
[data-theme="luxury"]{
  --t-bg:#16110E; --t-surface:#1E1815;
  --t-ink:#F0E8DC; --t-ink2:#D6CABA;
  --t-muted:#A2947F; --t-line:#3A302A;
  --t-accent:#C9A54F; --t-accent2:#B08A5A; --t-on:#17120F;
  --t-radius:0px; --t-bw:1px; --t-shadow:none;
  --t-display:"Cormorant Garamond","Noto Serif Thai",Georgia,serif;
  --t-body:"IBM Plex Sans Thai","Cormorant Garamond",sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:400; --t-track:.02em;
}

/* 07 Ma */
[data-theme="ma"]{
  --t-bg:#FBFAF6; --t-surface:#FBFAF6;
  --t-ink:#1B1A17; --t-ink2:#47443D;
  --t-muted:#6F6A5F; --t-line:#DDD8CC;
  --t-accent:#B03A2E; --t-accent2:#2E4A3F; --t-on:#FFFFFF;
  --t-radius:1px; --t-bw:1px; --t-shadow:none;
  --t-display:"Instrument Serif","Noto Serif Thai",Georgia,serif;
  --t-body:"Noto Sans Thai","IBM Plex Sans Thai",system-ui,sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:400; --t-track:0em;
}

/* 08 Ops Console */
[data-theme="ops"]{
  --t-bg:#F4F6F8; --t-surface:#FFFFFF;
  --t-ink:#101828; --t-ink2:#344054;
  --t-muted:#667085; --t-line:#D0D5DD;
  --t-accent:#0E5A6B; --t-accent2:#B54708; --t-on:#FFFFFF;
  --t-radius:6px; --t-bw:1px;
  --t-shadow:0 1px 2px rgba(16,24,40,.06);
  --t-display:"IBM Plex Sans Thai","IBM Plex Sans",sans-serif;
  --t-body:"IBM Plex Sans Thai","IBM Plex Sans",sans-serif;
  --t-mono:"IBM Plex Mono",ui-monospace,monospace;
  --t-dw:600; --t-track:-.01em;
}
```

---

## เกณฑ์ผ่าน 20 ข้อ

ให้ข้อละ 2 คะแนน (ผ่านชัด = 2, ผ่านบางส่วน = 1, ไม่ผ่าน = 0)

**A. ลำดับชั้น**
1. Squint test ยังเห็นสามระดับ
2. หัวข้อเด่นกว่าอย่างอื่นจริง
3. Primary เดียวต่อหน้าจอ
4. ความยาวบรรทัด 45-70 ตัวอักษร
5. ตัดคำไทยถูกที่ 320px

**B. ระบบ**
6. สีมาจากโทเคน
7. ขนาดตัวอักษรไม่เกิน 5 ขนาด
8. ระยะห่างตามสเกล 4/8
9. มุมและเงาใช้นโยบายเดียว
10. ไอคอนชุดเดียว เส้นเท่ากัน

**C. สถานะ**
11. hover / focus / active / disabled ครบ
12. loading และ skeleton
13. empty state มีทางออก
14. error บอกวิธีแก้
15. success บอกผลข้างเคียง

**D. ความจริงและการเข้าถึง**
16. คอนทราสต์ 4.5:1
17. คีย์บอร์ดและโฟกัสเห็นชัด
18. ข้อความจริง ไม่มี lorem
19. ตัวเลขมีที่มาหรือติดป้ายตัวอย่าง
20. ไม่มี animation เด้ง และเคารพ reduced motion

**แปลผล**
- 36-40: พร้อมส่ง
- 28-35: แก้จุดอ่อนก่อน
- ต่ำกว่า 28: กลับไปที่โครงและลำดับชั้น
