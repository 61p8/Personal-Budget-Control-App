# Budget Control PWA

แอปคุมงบประมาณส่วนตัว แบบ Plan vs Actual ต่อเดือน — ใช้บน iPhone ได้เหมือนแอปจริง

## สิ่งที่อยู่ในชุดนี้

```
budget-app/
├── index.html              ← UI ทั้งหมด (HTML + CSS + JS)
├── manifest.webmanifest    ← PWA manifest (สำหรับ Add to Home Screen)
├── sw.js                   ← Service Worker (สำหรับใช้งาน offline)
├── icon-192.png            ← ไอคอนแอป
├── icon-512.png            ← ไอคอนแอป (ขนาดใหญ่)
├── icon-maskable-512.png   ← ไอคอนแบบ maskable
└── README.md               ← ไฟล์นี้
```

---

## วิธี Deploy (เลือก 1 วิธี)

### วิธีที่ 1: Netlify Drop (ง่ายสุด — แนะนำ)

1. เข้าเว็บ https://app.netlify.com/drop
2. ลาก **โฟลเดอร์ทั้งโฟลเดอร์** `budget-app/` ไปวางในเว็บ
3. รอประมาณ 10 วินาที จะได้ URL เช่น `https://random-name-123.netlify.app`
4. เปิด URL นั้นบน iPhone ใน Safari
5. กดปุ่ม Share (กล่องลูกศรขึ้น) → **Add to Home Screen** → ตั้งชื่อ → Add
6. แอปจะอยู่บน Home Screen เปิดใช้ได้เหมือนแอปจริง

**ข้อดี**: ไม่ต้องสมัครบัญชี ไม่ต้อง git ไม่ต้องคำสั่งใดๆ ฟรี

### วิธีที่ 2: GitHub Pages (ถ้ามี GitHub)

1. สร้าง repo ใหม่บน GitHub (public หรือ private ก็ได้)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์
3. Settings → Pages → Source = main branch, root → Save
4. รอ 1-2 นาที จะได้ URL `https://username.github.io/repo-name/`
5. ทำขั้นตอน Add to Home Screen เหมือนข้างบน

### วิธีที่ 3: Vercel

1. https://vercel.com → New Project → Import folder
2. Deploy → ได้ URL → Add to Home Screen

---

## วิธีใช้งาน

### ครั้งแรกที่เปิด

1. ตั้ง PIN 4 หลัก (จะใช้ทุกครั้งที่เปิดแอป)
2. ยืนยัน PIN อีกครั้ง
3. เข้าหน้า Home — ตอนนี้ยังว่าง
4. ไปที่แท็บ **Items** → กดปุ่ม `+` เพิ่มรายการแรก

### โครงหลัก

แอปมี 5 แท็บล่าง:

| แท็บ | ใช้ทำอะไร |
|------|-----------|
| **Home** | แดชบอร์ด เห็นคงเหลือเดือนปัจจุบัน, สรุป quarterly, top spending, สรุปรายปี |
| **Month** | ดู/แก้รายการในแต่ละเดือน เลื่อนเดือนได้ด้วยปุ่ม < > แตะรายการเพื่อแก้ Plan/Actual |
| **Year** | ตารางสรุปทั้งปี item × 12 เดือน เลื่อนซ้ายขวาดูทุกเดือน |
| **Items** | จัดการรายการทั้งหมด (CRUD) ตั้งค่ารายการประจำ, share, plan ทุกเดือน |
| **Settings** | Saving plan, เปลี่ยนปี, Export/Import, เปลี่ยน PIN, ล้างข้อมูล |

### การเพิ่มรายการ (Item)

1. แท็บ Items → `+`
2. ใส่ชื่อ (เช่น "ผ่อนคอนโด")
3. เลือก Category (12 ตัว: A, I, T, M, PM, E, D, B, Tr, R, In, P)
4. **Share Among**: ถ้าหารกับคนอื่น เช่น Netflix หาร 3 → ใส่ 3 (แอปจะหารให้อัตโนมัติ)
5. **Recurring monthly**: เปิดถ้าเป็นรายการประจำทุกเดือน เช่น ผ่อนรถ ใส่ Default Plan แล้วกด "Apply to all months below"
6. กรอก Plan/Actual แต่ละเดือน
7. Save

### การแก้รายการเร็วๆ

- ในแท็บ **Month** แตะรายการ → จะเปิด sheet แก้ Plan/Actual ของเดือนนั้นเฉพาะ (เร็วกว่าเข้า Items)

### Saving Plan

- Settings → Saving Plan → กด `+`
- เลือก type (Tax fund / Normal / Kept / Emergency / Other)
- เลือกเดือน + ใส่จำนวน
- ดู total per type ในหน้า Settings

---

## Backup & Restore (สำคัญมาก!)

### ทำไมต้อง backup
ข้อมูลเก็บใน Safari ของ iPhone (IndexedDB) — ถ้าล้าง Safari data, ลบแอป, หรือเปลี่ยนเครื่อง ข้อมูลจะหาย ต้อง backup สม่ำเสมอ

### วิธี Backup
1. Settings → **Export Backup**
2. ไฟล์ `budget-backup-YYYY-MM-DD.json` จะ download
3. แชร์ไปเก็บใน Files / iCloud Drive / Google Drive / Email ตัวเอง

**แนะนำ**: backup ทุกสิ้นเดือน หรือทุกครั้งที่ใส่ข้อมูลเยอะๆ

### วิธี Restore
1. Settings → **Import Backup**
2. เลือกไฟล์ JSON
3. ยืนยัน — จะ **แทนที่** ข้อมูลปัจจุบันทั้งหมด

---

## Tips การใช้บน iPhone

- **Add to Home Screen แล้วต้องเปิดจาก Home Screen เท่านั้น** (ไม่ใช่จาก Safari) ถึงจะเป็น standalone แบบเต็มจอ
- **iPad รองรับด้วย** ถ้าใช้ Safari บน iPad
- **PIN จะถูก clear เมื่อปิดแอป** (ต้องใส่ใหม่ทุกครั้ง)
- **ข้อมูลไม่ออกจากเครื่อง** ไม่มี cloud, ไม่มีบัญชี — privacy 100%
- ถ้าจะใช้บนเครื่องอื่น (เช่น iPad ของตัวเอง): Export → ส่งไฟล์ไปอีกเครื่อง → Import (manual sync)

---

## ปัญหาที่อาจเจอ

| ปัญหา | วิธีแก้ |
|------|---------|
| Service Worker ไม่ทำงาน | ต้อง deploy ผ่าน HTTPS (Netlify/GitHub/Vercel ใช้ HTTPS อัตโนมัติ) เปิดเป็นไฟล์ตรงๆ ไม่ได้ |
| เปิดแล้วยังเป็น Safari มี address bar | ต้อง Add to Home Screen ก่อน แล้วเปิดจาก icon นั้น |
| ข้อมูลหาย | ใช้ไฟล์ backup ที่เคย export → Settings → Import Backup |
| ลืม PIN | Settings เข้าไม่ได้ → ต้อง Erase All Data (กดค้างที่ icon → ลบแอป → ใส่ URL ใหม่) แล้วตั้ง PIN ใหม่ + Import backup |
| ตัวเลขเลื่อนแล้วเด้ง | ใช้ scroll ในแอปปกติ iOS overscroll ถูกปิดไว้แล้ว |

---

## Tech Stack

- Vanilla JS (no framework, no build step)
- IndexedDB (เก็บข้อมูลใน browser)
- Service Worker (cache สำหรับ offline)
- Web App Manifest (Add to Home Screen)
- ใช้ system font ของ iOS (รองรับภาษาไทยแบบ native)
- ขนาดรวม ~50KB (รวด PWA shell)

## ความปลอดภัย

- ไม่มี server, ไม่มี analytics, ไม่มี tracking
- PIN ถูก hash ด้วย SHA-256 ก่อนเก็บ
- ข้อมูลทั้งหมดอยู่ใน IndexedDB ของ Safari บน iPhone
- Export ออกมาเป็น JSON plain text (ไม่ encrypt) — ถ้าจะส่งหรือเก็บที่ไหน ระวังเอง
