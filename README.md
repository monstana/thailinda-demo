# ไทยลินดา

ไทยลินดาเป็นเว็บแอปต้นแบบสำหรับฝึกการออกเสียงภาษาไทย เด็กนักเรียนสามารถเรียนพยัญชนะ สระ และคำศัพท์ ฝึกฟังเสียง พูดตาม และดูผลการเรียนได้ ส่วนครูใช้สร้างห้องเรียนและมอบหมายแบบฝึก และผู้ปกครองใช้ติดตามพัฒนาการของบุตรหลาน

ทดลองใช้งาน: [thailinda.vercel.app](https://thailinda.vercel.app)

## เทคโนโลยี

- Frontend: Svelte 5 และ SvelteKit
- Backend API: Ruby on Rails
- Database: PostgreSQL
- Speech recognition: Typhoon ASR ผ่าน Rails API
- Deployment: Vercel สำหรับ frontend และ Render สำหรับ backend/database

## ความสามารถหลัก

- บทเรียนพยัญชนะไทย 44 ตัว สระไทย 32 เสียง และคำศัพท์พื้นฐาน 10 คำ
- ปุ่มฟังเสียงและกิจกรรมกดค้างเพื่อพูดตาม
- เกมฟังเสียงเลือกคำตอบ และเกมจับคู่ภาพกับพยัญชนะ
- หน้านักเรียน ครู และผู้ปกครอง พร้อมข้อมูลตัวอย่างสำหรับการสาธิต
- Rails endpoint สำหรับส่งไฟล์เสียงไปประเมินด้วย Typhoon ASR

## เริ่มต้นใช้งาน Frontend

ต้องมี Node.js รุ่นปัจจุบัน จากนั้นรันคำสั่ง:

```bash
npm install
cp .env.example .env
npm run dev
```

Frontend จะเปิดที่ `http://localhost:5173` โดยกำหนด URL ของ Rails API ผ่าน `PUBLIC_API_BASE_URL`

## เริ่มต้นใช้งาน Backend

ต้องมี Ruby, Bundler และ PostgreSQL จากนั้นรันคำสั่ง:

```bash
cd backend
bundle install
cp .env.example .env
bin/rails db:prepare
bin/rails server
```

กำหนดค่า `TYPHOON_API_KEY` และ `FRONTEND_ORIGINS` ใน `backend/.env` เฉพาะเครื่องของผู้พัฒนา ห้าม commit ค่าเหล่านี้ขึ้น GitHub

## การตรวจสอบ

```bash
npm run check
npm run build
cd backend && bin/rails test
```

## ความปลอดภัยและข้อมูล

Repository นี้เป็น snapshot สำหรับการสาธิต ไม่มี `.env`, Rails `master.key`, encrypted credentials, production database, ข้อมูลผู้ใช้จริง หรือประวัติ Git จากระบบ production

## สิทธิ์การใช้งาน

เผยแพร่ source code เพื่อการดูและประเมินผลงานเท่านั้น สงวนลิขสิทธิ์ทั้งหมด โปรดดู [NOTICE.md](NOTICE.md)
