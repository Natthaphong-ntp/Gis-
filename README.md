# AgriSense — ระบบติดตามแปลงเกษตรอัจฉริยะ (Full Stack)

ระบบ full stack สำหรับติดตามสุขภาพแปลงเกษตร ประกอบด้วย 6 โมดูล:
แดชบอร์ด, แผนที่ GIS, Remote Sensing (NDVI/EVI), IoT Monitoring, ระบบแจ้งเตือน,
และ Cloud Data Center

## สถาปัตยกรรม (Architecture)

```
Browser (public/index.html)
   │  fetch() ── REST API ──▶  Express (server/server.js)
   │  Socket.IO ── realtime ─▶
   ▼
SQLite database (server/agrisense.db, สร้างอัตโนมัติเมื่อรันครั้งแรก)
```

- **Backend**: Node.js + Express + better-sqlite3 + Socket.IO
- **Database**: SQLite ไฟล์เดียว (`server/agrisense.db`) — สร้างตารางและข้อมูลตัวอย่างให้อัตโนมัติเมื่อรันครั้งแรก
- **Frontend**: HTML/CSS/JS ธรรมดา (ไม่มี build step) ดึงข้อมูลผ่าน REST API และรับอัปเดตแบบเรียลไทม์ผ่าน WebSocket
- **Realtime simulation**: เซิร์ฟเวอร์จำลองค่าจากเซ็นเซอร์ IoT ที่เปลี่ยนแปลงทุก 5 วินาที และค่าสุขภาพแปลง (NDVI) ที่เปลี่ยนแปลงทุก 15 วินาที พร้อมสร้างการแจ้งเตือนอัตโนมัติเมื่อความชื้นในดินต่ำเกินไป

## วิธีติดตั้งและรัน

ต้องมี [Node.js](https://nodejs.org) เวอร์ชัน 18 ขึ้นไป

```bash
npm install
npm start
```

จากนั้นเปิดเบราว์เซอร์ไปที่ **http://localhost:3000**

ต้องการเปลี่ยนพอร์ต ตั้งค่า environment variable `PORT` เช่น `PORT=4000 npm start`

## โครงสร้างโปรเจกต์

```
agrisense/
├── server/
│   ├── server.js         Express app, Socket.IO, realtime simulation
│   ├── db.js             การตั้งค่า SQLite และข้อมูลตัวอย่าง
│   └── routes/
│       ├── dashboard.js  GET /api/dashboard/summary, /watchlist
│       ├── plots.js      GET /api/plots, /api/plots/:id
│       ├── sensing.js    GET /api/sensing/vegetation-history, /current, /nodes, /history/:metric
│       ├── alerts.js     GET /api/alerts, POST /api/alerts/:id/resolve
│       └── cloud.js      GET /api/cloud/storage, /reports, /reports/:id/download
├── public/
│   └── index.html        หน้าเว็บฝั่งผู้ใช้ทั้งหมด (ทั้ง 6 โมดูล)
└── package.json
```

## REST API

| Method | Endpoint | รายละเอียด |
|---|---|---|
| GET | `/api/dashboard/summary` | จำนวนแปลง, สุขภาพเฉลี่ย, จำนวนแจ้งเตือน |
| GET | `/api/dashboard/watchlist` | แปลงที่มีความเสี่ยงสูงสุด 5 อันดับ |
| GET | `/api/plots` | รายการแปลงเกษตรทั้งหมด (สำหรับแผนที่ GIS) |
| GET | `/api/plots/:id` | ข้อมูลแปลงเดี่ยว |
| GET | `/api/sensing/vegetation-history` | ค่า NDVI/EVI ย้อนหลังรายเดือน |
| GET | `/api/sensing/current` | ค่า NDVI/EVI ล่าสุด |
| GET | `/api/sensing/nodes` | สถานะโหนดเซ็นเซอร์ IoT ทั้งหมด |
| GET | `/api/sensing/history/:metric` | ประวัติค่าเซ็นเซอร์ (`soil_moisture`, `temperature`, `air_humidity`) |
| GET | `/api/alerts?severity=` | รายการแจ้งเตือน (กรองตามระดับความรุนแรงได้) |
| POST | `/api/alerts/:id/resolve` | ทำเครื่องหมายว่าแก้ไขแล้ว |
| GET | `/api/cloud/storage` | สถิติพื้นที่จัดเก็บข้อมูล |
| GET | `/api/cloud/reports` | รายการรายงานย้อนหลัง |
| GET | `/api/cloud/reports/:id/download` | ดาวน์โหลดไฟล์รายงาน |

## Socket.IO events (server → client)

- `sensors:update` — ค่าจากโหนดเซ็นเซอร์ทั้งหมด อัปเดตทุก 5 วินาที
- `plots:update` — ค่าสุขภาพแปลงเกษตรเปลี่ยนแปลง อัปเดตทุก 15 วินาที
- `alert:new` — มีการแจ้งเตือนใหม่เกิดขึ้น
- `alert:updated` — สถานะการแจ้งเตือนถูกอัปเดต (เช่น กดแก้ไขแล้ว)

## ต่อยอดในอนาคต

- เปลี่ยนจาก SQLite เป็น PostgreSQL/MySQL: แก้เฉพาะ `server/db.js` ส่วน API routes ใช้ query แบบเดิมได้เกือบทั้งหมด
- เชื่อมต่อข้อมูลดาวเทียมจริงผ่าน Sentinel Hub API หรือ Google Earth Engine แทนภาพจำลอง
- เชื่อมต่อเซ็นเซอร์ IoT จริงผ่าน MQTT broker แล้ว publish เข้า `server.js` แทนการสุ่มค่า
- เพิ่มระบบยืนยันตัวตน (authentication) และสิทธิ์การเข้าถึงตามบทบาทผู้ใช้ (role-based access)
