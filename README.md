# 🌿 Ecopicos — Biology Animal Database (GitHub Pages + Turso)

เว็บแอปพลิเคชันวิเคราะห์และจัดเก็บข้อมูลสัตว์สำหรับนักศึกษาชีววิทยา เชื่อมต่อฐานข้อมูล **Turso (libSQL)** ผ่าน **HTTP v2 Pipeline API** โดยตรงจากเบราว์เซอร์ ไม่ต้องดาวน์โหลด Turso CLI และไม่มีการฝังข้อมูลลับไว้ในซอร์สโค้ด

## 🚀 วิธีติดตั้งและนำขึ้น GitHub Pages

### 1. อัปโหลดโค้ดขึ้น GitHub Repository

นำไฟล์ `index.html` และ `README.md` อัปโหลดขึ้น Repository ของคุณ (สามารถกดปุ่ม **Add file → Upload files** บนหน้าเว็บ GitHub ได้เลย หรือใช้คำสั่ง Git):

```bash
git init
git add index.html README.md
git commit -m "Deploy Ecopicos Biology Web App with Turso DB"
git branch -M main
git remote add origin https://github.com/<your-username>/ecopicos.git
git push -u origin main
```

### 2. เปิดใช้งาน GitHub Pages

1. ไปที่หน้า Repository ของคุณบน GitHub
2. เลือกเมนู **Settings** → **Pages**
3. ในหัวข้อ **Build and deployment** เลือก Source เป็น **Deploy from a branch**
4. เลือก Branch เป็น `main` และโฟลเดอร์ `/ (root)` จากนั้นกด **Save**
5. เปิดเว็บไซต์ที่ `https://<your-username>.github.io/ecopicos/`

### 3. เชื่อมต่อฐานข้อมูล Turso แบบปกปิด (Secure Input)

1. คลิกปุ่ม **Demo Mode (Local)** หรือ **ตั้งค่า Turso DB** ที่มุมขวาบนของเว็บไซต์
2. กรอก **Turso Database URL** (`libsql://...turso.io`) และ **Turso Auth Token** โดยทั้งสองช่องจะถูกปกปิดเป็นรหัสผ่านอัตโนมัติ (สามารถกดปุ่ม **แสดง/ซ่อน** เพื่อตรวจสอบได้)
3. กด **ทดสอบและเชื่อมต่อ Turso** ระบบจะสร้างตาราง `animal_observations` ให้อัตโนมัติทันที

> **🔒 ความปลอดภัย:** เวอร์ชันนี้ไม่ได้ฝัง Database URL หรือ Auth Token ไว้ในไฟล์ `index.html` จึงปลอดภัยสำหรับเผยแพร่บน Public GitHub Repository และหากต้องการความปลอดภัยสูงสุด แนะนำให้สร้าง Token ใหม่ใน Turso Dashboard หากเคยอัปโหลด Token เดิมขึ้น GitHub มาก่อน

## 👥 คณะผู้พัฒนา

1. นายธัญพิสิษฐ์ ศรีสุวรรณ (เลขที่ 8)
2. นายนราวุฒิ เลือกนารี (เลขที่ 22)
3. นายวุฒิพงศ์ ระลึกมูล (เลขที่ 33)