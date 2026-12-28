# Ip&s Skill Wallet

ระบบจัดการและรับรองทักษะดิจิทัล (**Digital Skill Badges & Portfolio Platform**) สำหรับนักศึกษาและอาจารย์ผู้ประเมิน ช่วยให้นักศึกษาสามารถส่งหลักฐานเพื่อขอรับ Skill Badge สร้างโปรไฟล์ผลงาน (Skill Hub) และส่งออกเรซูเม่ (Resume Export) ขณะที่อาจารย์สามารถตรวจสอบหลักฐาน ประเมินผลตามเกณฑ์ และติดตามพัฒนาการของนักศึกษาได้ในที่เดียว

---

## สารบัญ

- [ฟีเจอร์หลัก (Features)](#ฟีเจอร์หลัก-features)
- [เทคโนโลยีที่ใช้ (Tech Stack)](#เทคโนโลยีที่ใช้-tech-stack)
- [โครงสร้างโปรเจกต์ (Project Structure)](#โครงสร้างโปรเจกต์-project-structure)
- [สิ่งที่ต้องเตรียมก่อนติดตั้ง (Prerequisites)](#สิ่งที่ต้องเตรียมก่อนติดตั้ง-prerequisites)
- [การตั้งค่าตัวแปรสภาพแวดล้อม (Environment Variables)](#การตั้งค่าตัวแปรสภาพแวดล้อม-environment-variables)
- [การติดตั้งและเริ่มต้นใช้งาน (Getting Started)](#การติดตั้งและเริ่มต้นใช้งาน-getting-started)
- [API Overview & Documentation](#api-overview--documentation)
- [การ Deploy (Deployment)](#การ-deploy-deployment)
- [การแก้ปัญหาเบื้องต้น (Troubleshooting)](#การแก้ปัญหาเบื้องต้น-troubleshooting)

---

## ฟีเจอร์หลัก (Features)

### สำหรับนักศึกษา (`role: user`)
- **Authentication & Security:** สมัครสมาชิกและเข้าสู่ระบบผ่าน Google Sign-In (Firebase Auth) หรือ Email/Password พร้อมระบบยืนยันตัวตนด้วย OTP 6 หลักทางอีเมล และระบบรีเซ็ตรหัสผ่าน
- **Overview Dashboard (`/user/overview`):** แสดงภาพรวมความสำเร็จ, Skill Matrix, และ Feedback ที่ได้รับจากอาจารย์
- **Badges & Requests (`/user/badges`):** เรียกดู Badge Catalog, ยื่นคำขอรับ Badge พร้อมแนบไฟล์หลักฐาน (อัปโหลดผ่าน Cloudinary), และติดตามสถานะคำขอของตนเอง
- **Skill Hub (`/user/skill-hub`):** จัดการโปรไฟล์ส่วนตัว, ปักหมุด Badge ที่โดดเด่น (Pinned Badges), เพิ่ม/แก้ไข Featured Projects, และจัดการไทม์ไลน์ประวัติการศึกษา (Education) และประสบการณ์ (Experience)
- **Resume Export (`/user/ex`):** พรีวิวและส่งออกเรซูเม่จากข้อมูลในระบบเป็นไฟล์ PDF / รูปภาพ

### สำหรับอาจารย์ผู้ประเมิน (`role: verifier`)
- **Badge Request Verification (`/professor/request`):** ดูรายการคำขอรับ Badge ทั้งหมด ตรวจสอบหลักฐานที่นักศึกษาส่งมา ประเมินตามเกณฑ์ (Criteria) และส่งผลการอนุมัติพร้อม Feedback
- **Student Directory (`/professor/stu-directory`):** ดูรายชื่อนักศึกษาทั้งหมด พร้อมข้อมูลและสถิติ Badge ของแต่ละคน

---

## เทคโนโลยีที่ใช้ (Tech Stack)

| ส่วนประกอบ | เทคโนโลยี |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide React, Recharts, jsPDF, html2canvas / html-to-image |
| **Backend** | Bun, ElysiaJS, TypeScript, Swagger (`@elysiajs/swagger`), JWT (`jsonwebtoken`), Nodemailer |
| **Database & Auth** | Firebase Authentication, Cloud Firestore (`firebase-admin` & `firebase`) |
| **Media & File Storage** | Cloudinary (เก็บหลักฐาน Badge และรูปภาพ Cover ของ Project) |
| **Containerization** | Docker (`oven/bun:1`) |

---

## โครงสร้างโปรเจกต์ (Project Structure)

```text
Ip-s_skill-wallet/
├── backend/                     # ElysiaJS + Bun REST API Server (Port 3001)
│   ├── src/
│   │   ├── api/                 # Route definitions (auth, user, badge, badge_request, project, professor, feetback)
│   │   ├── config/              # Firebase Admin, Firebase Client, Cloudinary config
│   │   ├── controllers/         # Business logic controllers
│   │   ├── middleware/          # Auth & Role-based access control middleware
│   │   ├── services/            # Email (OTP) service
│   │   └── index.ts             # Entry point & Swagger setup
│   ├── Dockerfile               # Docker configuration for backend deployment
│   └── package.json
│
├── frontend/                    # Next.js Web Application (Port 3000)
│   ├── app/
│   │   ├── landing/             # หน้า Landing
│   │   ├── login/               # หน้าเข้าสู่ระบบ
│   │   ├── sign-up/             # หน้าสมัครสมาชิก
│   │   ├── otp/                 # หน้ายืนยัน OTP
│   │   ├── forgot-password/     # หน้าลืมรหัสผ่าน
│   │   ├── reset-password/      # หน้าตั้งรหัสผ่านใหม่
│   │   ├── user/                # พื้นที่สำหรับนักศึกษา (overview, badges, skill-hub, ex)
│   │   └── professor/           # พื้นที่สำหรับอาจารย์ (request, stu-directory)
│   ├── config/                  # Firebase client config
│   ├── services/                # API client services
│   ├── workers/                 # Web Workers (image compression, background upload, PDF)
│   ├── middleware.ts            # Next.js route protection (แยกสิทธิ์ user / verifier)
│   └── package.json
│
├── cors.json                    # ตัวอย่างการตั้งค่า CORS สำหรับ Storage
└── README.md
```

---

## สิ่งที่ต้องเตรียมก่อนติดตั้ง (Prerequisites)

- **Node.js** `>= 20.x` และ **npm** (สำหรับรัน Frontend)
- **Bun** `>= 1.x` (สำหรับรัน Backend) — ติดตั้งได้ที่ [bun.sh](https://bun.sh)
- บัญชีและโปรเจกต์ **Firebase** (เปิดใช้งาน Authentication และ Firestore)
- บัญชี **Cloudinary** (สำหรับอัปโหลดรูปภาพและไฟล์หลักฐาน)
- บัญชีอีเมล **SMTP / App Password** (สำหรับส่งรหัส OTP ผ่าน Nodemailer)

---

## การตั้งค่าตัวแปรสภาพแวดล้อม (Environment Variables)

### 1. Backend (`backend/.env`)

สร้างไฟล์ `backend/.env` และกำหนดค่าดังนี้:

```env
# Firebase Admin SDK
PROJECT_ID=your-firebase-project-id
FIREBASE_CLIENT_EMAIL=your-service-account-email@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Firebase Client Config (ถ้าใช้งาน)
NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-firebase-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id

# JWT Secrets
JWT_SECRET=your-jwt-secret-key
REFRESH_SECRET=your-refresh-secret-key

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# Email Service (สำหรับส่ง OTP)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-email-app-password
```

### 2. Frontend (`frontend/.env.local`)

สร้างไฟล์ `frontend/.env.local` และกำหนดค่าดังนี้:

```env
# API Endpoint (ชี้ไปที่ Backend)
NEXT_PUBLIC_API_BASE=http://localhost:3001/api

# Firebase Client Config
NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-firebase-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
```

> **หมายเหตุ:** ห้าม commit ไฟล์ `.env` หรือ `.env.local` ที่มีข้อมูลความลับขึ้น Git Repository

---

## การติดตั้งและเริ่มต้นใช้งาน (Getting Started)

โปรเจกต์นี้แยกการทำงานระหว่าง `backend` และ `frontend` ให้เปิด **2 Terminal** เพื่อรันควบคู่กัน

### 1. ติดตั้งและรัน Backend (Port `3001`)

```bash
cd backend
bun install
bun run dev
```

เมื่อรันสำเร็จ:
- **API Base URL:** `http://localhost:3001/api`
- **Swagger API Docs:** `http://localhost:3001/swagger`

### 2. ติดตั้งและรัน Frontend (Port `3000`)

```bash
cd frontend
npm install
npm run dev
```

เมื่อรันสำเร็จ เปิดเบราว์เซอร์ไปที่ `http://localhost:3000`

### คำสั่งอื่นๆ ของ Frontend

```bash
npm run build   # Build สำหรับ Production
npm run start   # รัน Production server หลัง build
npm run lint    # ตรวจสอบโค้ดด้วย ESLint
```

---

## API Overview & Documentation

Backend ให้บริการ REST API ภายใต้ prefix `/api` และมีเอกสาร Swagger แบบ Interactive ที่ `http://localhost:3001/swagger`

| กลุ่ม Endpoint | Prefix | รายละเอียด |
| :--- | :--- | :--- |
| **Auth & OTP** | `/api/auth` | Login (Firebase / Verifier), Register, Refresh Token, ส่ง/ตรวจ OTP, Reset Password, สร้างบัญชีอาจารย์ |
| **User Profile** | `/api/user` | ดึง/อัปเดตโปรไฟล์, ปักหมุด Badge, CRUD ประวัติการศึกษา (`/education`) และประสบการณ์ (`/experience`) |
| **Badges** | `/api/badges` | ดึงรายการ Badge Catalog ทั้งหมด และดูรายละเอียดตาม ID |
| **Badge Requests** | `/api/badge-requests` | อัปโหลดไฟล์หลักฐาน (`/upload`), สร้างคำขอรับ Badge, ดูคำขอของตนเอง (`/my-requests`) |
| **Projects** | `/api/project` | อัปโหลดภาพหน้าปก (`/upload`) และ CRUD Featured Projects |
| **Professor** | `/api/professor` | ดึงคำขอรับ Badge ทั้งหมด (`/badge-requests`) และรายชื่อนักศึกษาพร้อมสถิติ (`/students`) *(เฉพาะ `verifier`)* |
| **Feedback** | `/api/feetback` | บันทึกผลการประเมินและ Feedback สำหรับ Badge Request |

---

## การ Deploy (Deployment)

### Backend (Docker / Render)

สามารถ build และรัน Backend ด้วย [backend/Dockerfile](backend/Dockerfile):

```bash
cd backend
docker build -t skill-wallet-backend .
docker run -p 3001:3001 --env-file .env skill-wallet-backend
```

### Frontend (Vercel)

1. นำเข้า Repository ไปยัง [Vercel](https://vercel.com)
2. ตั้งค่า **Root Directory** เป็น `frontend`
3. เพิ่ม Environment Variables ตามหัวข้อ `frontend/.env.local` โดยเปลี่ยน `NEXT_PUBLIC_API_BASE` เป็น URL ของ Backend Production

---

## การแก้ปัญหาเบื้องต้น (Troubleshooting)

- **รัน `npm run dev` ที่โฟลเดอร์หลักแล้วขึ้น `Missing script: "dev"`**
  - โฟลเดอร์หลักไม่มี script สำหรับรันเซิร์ฟเวอร์ ให้ `cd frontend` แล้วรัน `npm run dev` หรือ `cd backend` แล้วรัน `bun run dev`
- **อัปโหลดไฟล์ไม่ได้ / ขึ้น error จาก Cloudinary**
  - ตรวจสอบว่าตั้งค่า `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, และ `CLOUDINARY_API_SECRET` ใน `backend/.env` ครบถ้วนแล้ว
- **ส่ง OTP ทางอีเมลไม่สำเร็จ**
  - ตรวจสอบ `EMAIL_USER` และ `EMAIL_PASS` ใน `backend/.env` (หากใช้ Gmail ต้องใช้ App Password)
- **เข้าหน้า `/user/...` หรือ `/professor/...` แล้วถูกเด้งกลับหน้าแรก**
  - ระบบมี Next.js Middleware (`frontend/middleware.ts`) ตรวจสอบ cookie `token` และ `userRole` (`user` หรือ `verifier`) ให้เข้าสู่ระบบด้วยบัญชีที่ตรงกับบทบาท
