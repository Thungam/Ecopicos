# 🌿 Ecopicos — ระบบวิเคราะห์และฐานข้อมูลสัตว์สำหรับนักศึกษาชีววิทยา

![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?logo=github) ![Database](https://img.shields.io/badge/Database-Turso%20\(libSQL\)-14b8a6) ![Frontend](https://img.shields.io/badge/Built%20with-HTML5%20%2B%20Tailwind%20CSS-059669)

**Ecopicos** คือเว็บแอปพลิเคชันสำหรับรับรูปภาพ วิเคราะห์ และจัดเก็บข้อมูลสัตว์ภาคสนาม ออกแบบมาโดยเฉพาะสำหรับ **นักศึกษาชีววิทยา** ตัวแอปพัฒนาในรูปแบบ Single-File Web Application เพื่อให้สามารถนำไปโฮสต์บน **GitHub Pages** ได้ทันที และเชื่อมต่อกับฐานข้อมูล **Turso (libSQL Edge SQLite)** ผ่าน HTTP v2 Pipeline API

---

## 🎯 กลุ่มเป้าหมายและความสามารถของแอป

* **กลุ่มผู้ใช้งานเป้าหมาย:** นักศึกษาชีววิทยา และผู้สนใจศึกษาความหลากหลายทางชีวภาพ  
* **ความสามารถหลัก:**  
  * 📸 **รับรูปภาพสัตว์:** รองรับการอัปโหลดไฟล์ภาพ (JPG, PNG, WebP) พร้อมบีบอัดขนาดภาพอัตโนมัติ และมีภาพตัวอย่างสัตว์ป่าไทยสำหรับทดสอบใช้งานทันที  
  * 🔬 **ตรวจข้อมูลภาพและวิเคราะห์:** วิเคราะห์โทนสีเด่น ความสว่าง และขนาดภาพ พร้อมจำแนกอนุกรมวิธานและให้ผู้ใช้งานสามารถปรับแก้รายละเอียดทางวิทยาศาสตร์ได้  
  * 🗄️ **เก็บและแสดงข้อมูลสัตว์:** จัดเก็บภาพถ่าย สปีชีส์ ลักษณะที่สังเกตได้ และนิสัยของสัตว์ลงฐานข้อมูล **Turso** (พร้อมโหมดทดลองใช้งานแบบออฟไลน์ผ่าน `localStorage`)  
  * 📊 **ค้นหาและส่งออกรายงาน:** ค้นหาข้อมูลตามชื่อสัตว์/สถานที่ กรองตามชั้นอนุกรมวิธาน (Class) และส่งออกข้อมูลเป็นไฟล์ **CSV** สำหรับประกอบรายงานปฏิบัติการชีววิทยา

---

## ⚙️ ขั้นตอนการทำงานของแอป (3-Step Workflow)

1. **ขั้นตอนที่ 1 — ใส่ภาพสัตว์ที่ถ่ายได้ให้แอป** อัปโหลดภาพถ่ายสัตว์จากอุปกรณ์ ลากไฟล์มาวาง หรือเลือกจากภาพตัวอย่างภาคสนาม พร้อมระบุสถานที่พบและชื่อผู้บันทึก  
2. **ขั้นตอนที่ 2 — แอปตรวจสอบข้อมูลภาพและวิเคราะห์** ระบบดึงข้อมูลพิกเซล แถบสีเด่น ความสว่าง และเทียบเคียงลักษณะกับคลังข้อมูลสปีชีส์อ้างอิง  
3. **ขั้นตอนที่ 3 — แสดงผลข้อมูลสัตว์และบันทึกลงฐานข้อมูล** แสดงรายละเอียด **สปีชีส์ (ชื่อไทย / ชื่ออังกฤษ / ชื่อวิทยาศาสตร์)**, **ลักษณะที่สังเกตได้ (Observable Characteristics)** และ **นิสัยของสัตว์ (Behavior & Habits)** พร้อมปุ่มบันทึกลงฐานข้อมูล Turso

---

## 🗄️ การออกแบบฐานข้อมูล (Turso / libSQL Schema)

ข้อมูลทั้งหมดจะถูกจัดเก็บในตาราง `animal_observations` ซึ่งระบบจะสร้างให้อัตโนมัติเมื่อเชื่อมต่อฐานข้อมูล Turso ครั้งแรก:

```sql
CREATE TABLE IF NOT EXISTS animal_observations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  species_th TEXT NOT NULL,
  species_en TEXT NOT NULL,
  scientific_name TEXT NOT NULL,
  taxonomy_class TEXT NOT NULL,
  characteristics TEXT NOT NULL,
  behavior TEXT NOT NULL,
  location TEXT DEFAULT '',
  observer TEXT DEFAULT '',
  confidence INTEGER DEFAULT 90,
  image_data TEXT NOT NULL,
  created_at TEXT DEFAULT (datetime('now'))
);
```

### สิ่งที่จัดเก็บในฐานข้อมูล

* **ภาพสัตว์ (`image_data`):** ภาพที่ผ่านการปรับขนาดและบีบอัดเป็น Data URI  
* **ข้อมูลสปีชีส์ (`species_th`, `species_en`, `scientific_name`, `taxonomy_class`):** ชื่อและกลุ่มอนุกรมวิธานของสัตว์  
* **ลักษณะและพฤติกรรม (`characteristics`, `behavior`):** ลักษณะที่สังเกตได้จากภาพและนิสัยของสัตว์ชนิดนั้น  
* **ข้อมูลภาคสนาม (`location`, `observer`, `confidence`, `created_at`):** สถานที่พบ ผู้บันทึก ความแม่นยำ และวันเวลาที่บันทึก

---

## 🚀 วิธีติดตั้งและนำขึ้น GitHub Pages \+ Turso

### 1\. สร้างฐานข้อมูลบน Turso

ติดตั้ง [Turso CLI](https://docs.turso.tech/cli/installation) แล้วรันคำสั่งต่อไปนี้ใน Terminal:

```sh
# เข้าสู่ระบบ Turso
turso auth login

# สร้างฐานข้อมูลชื่อ ecopicos
turso db create ecopicos

# ดู URL ของฐานข้อมูล (เช่น libsql://ecopicos-yourname.turso.io)
turso db show ecopicos --url

# สร้าง Auth Token สำหรับเชื่อมต่อจากเว็บแอป
turso db tokens create ecopicos
```

### 2\. อัปโหลดโค้ดขึ้น GitHub Repository

นำไฟล์ `index.html` และ `README.md` อัปโหลดขึ้น Repository ของคุณ:

```sh
git init
git add index.html README.md
git commit -m "Initial commit: Ecopicos Biology Web App with Turso DB"
git branch -M main
git remote add origin https://github.com/<your-username>/ecopicos.git
git push -u origin main
```

### 3\. เปิดใช้งาน GitHub Pages

1. ไปที่หน้า Repository ของคุณบน GitHub  
2. เลือกเมนู **Settings** → **Pages**  
3. ในหัวข้อ **Build and deployment** เลือก Source เป็น **Deploy from a branch**  
4. เลือก Branch เป็น `main` และโฟลเดอร์ `/ (root)` จากนั้นกด **Save**  
5. รอสักครู่ เว็บไซต์จะพร้อมใช้งานที่ `https://<your-username>.github.io/ecopicos/`

### 4\. เชื่อมต่อเว็บไซต์เข้ากับ Turso

1. เปิดเว็บไซต์ Ecopicos แล้วคลิกปุ่มสถานะ **Demo Mode (Local)** ที่มุมขวาบน  
2. วาง **Turso Database URL** และ **Turso Auth Token** ที่ได้จากขั้นตอนที่ 1  
3. กด **ทดสอบและเชื่อมต่อ Turso** เมื่อสำเร็จสถานะจะเปลี่ยนเป็น **Turso Connected**

> **🔒 หมายเหตุด้านความปลอดภัย:** เพื่อไม่ให้ Auth Token รั่วไหลบน Public Repository ตัวเว็บแอปจะเก็บ URL และ Token ไว้ใน `localStorage` ของเบราว์เซอร์ผู้ใช้งานแต่ละเครื่องเท่านั้น ไม่มีการฝังคีย์ไว้ในโค้ด `index.html`

---

## 📂 โครงสร้างไฟล์ใน Repository

```
ecopicos/
├── index.html   # โค้ดเว็บแอปพลิเคชันทั้งหมด (HTML + Tailwind CSS + JS + Turso HTTP Driver)
└── README.md    # คู่มือการใช้งานและการติดตั้งโปรเจกต์
```

---

## 👨‍💻 คณะผู้พัฒนา (Developers)

โปรเจกต์นี้พัฒนาขึ้นตาม **ใบงานออกแบบแอปและฐานข้อมูล** โดย:

| ลำดับ | ชื่อ-นามสกุล | เลขที่ |
| :---: | :---- | :---: |
| 1 | นายธัญพิสิษฐ์ ศรีสุวรรณ | 8 |
| 2 | นายนราวุฒิ เลือกนารี | 22 |
| 3 | นายวุฒิพงศ์ ระลึกมูล | 33 |

---

## 📄 ลิขสิทธิ์ (License)

โปรเจกต์นี้จัดทำขึ้นเพื่อการศึกษาและพัฒนาทักษะการออกแบบแอปพลิเคชันและฐานข้อมูล สามารถนำไปศึกษาและต่อยอดได้ภายใต้เงื่อนไข MIT License