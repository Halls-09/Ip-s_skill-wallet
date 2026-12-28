# Ip&s Skill Wallet

A **Digital Skill Badges & Portfolio Platform** for students and academic verifiers. Students can submit evidence to earn verified skill badges, build their portfolio in Skill Hub, and export resumes, while professors/verifiers can review submissions against criteria, provide feedback, and track student progress.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [API Overview & Documentation](#api-overview--documentation)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## Features

### Student (`role: user`)
- **Authentication & Security:** Sign up and sign in with Google (Firebase Auth) or Email/Password with 6-digit email OTP verification, password reset, and JWT/Refresh Token sessions.
- **Overview Dashboard (`/user/overview`):** View overall achievements, Skill Matrix, and feedback received from verifiers.
- **Badges & Requests (`/user/badges`):** Browse the badge catalog, submit badge requests with supporting evidence files (uploaded via Cloudinary), and track request statuses.
- **Skill Hub (`/user/skill-hub`):** Manage personal profile, pin highlighted badges (Pinned Badges), showcase Featured Projects, and maintain Education and Experience timelines.
- **Resume Export (`/user/ex`):** Preview and export a structured resume from profile data to PDF or image format.

### Professor / Verifier (`role: verifier`)
- **Badge Request Verification (`/professor/request`):** Review all submitted badge requests, inspect uploaded evidence, evaluate against criteria checklists, and submit approval/rejection with feedback.
- **Student Directory (`/professor/stu-directory`):** Browse all students along with their profiles and badge statistics.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide React, Recharts, jsPDF, html2canvas / html-to-image |
| **Backend** | Bun, ElysiaJS, TypeScript, Swagger (`@elysiajs/swagger`), JWT (`jsonwebtoken`), Nodemailer |
| **Database & Auth** | Firebase Authentication, Cloud Firestore (`firebase-admin` & `firebase`) |
| **Media & File Storage** | Cloudinary (badge evidence files and project cover images) |
| **Containerization** | Docker (`oven/bun:1`) |

---

## Project Structure

```text
Ip-s_skill-wallet/
├── backend/                     # ElysiaJS + Bun REST API Server (Port 3001)
│   ├── src/
│   │   ├── api/                 # Route definitions (auth, user, badge, badge_request, project, professor, feetback)
│   │   ├── config/              # Firebase Admin, Firebase Client, and Cloudinary configs
│   │   ├── controllers/         # Business logic controllers
│   │   ├── middleware/          # Auth & role-based access control middleware
│   │   ├── services/            # Email (OTP) service
│   │   └── index.ts             # Entry point & Swagger setup
│   ├── Dockerfile               # Docker configuration for backend deployment
│   └── package.json
│
├── frontend/                    # Next.js Web Application (Port 3000)
│   ├── app/
│   │   ├── landing/             # Landing page
│   │   ├── login/               # Login page
│   │   ├── sign-up/             # Registration page
│   │   ├── otp/                 # OTP verification page
│   │   ├── forgot-password/     # Forgot password page
│   │   ├── reset-password/      # Reset password page
│   │   ├── user/                # Student portal (overview, badges, skill-hub, ex)
│   │   └── professor/           # Verifier portal (request, stu-directory)
│   ├── config/                  # Firebase client configuration
│   ├── services/                # API client services
│   ├── workers/                 # Web Workers (image compression, background upload, PDF)
│   ├── middleware.ts            # Next.js route protection (user / verifier roles)
│   └── package.json
│
├── cors.json                    # Example CORS configuration for storage
└── README.md
```

---

## Prerequisites

- **Node.js** `>= 20.x` and **npm** (for Frontend)
- **Bun** `>= 1.x` (for Backend) — install from [bun.sh](https://bun.sh)
- **Firebase** project with Authentication and Cloud Firestore enabled
- **Cloudinary** account (for file and image uploads)
- **SMTP / Email App Password** account (for sending OTP emails via Nodemailer)

---

## Environment Variables

### 1. Backend (`backend/.env`)

Create `backend/.env` with the following variables:

```env
# Firebase Admin SDK
PROJECT_ID=your-firebase-project-id
FIREBASE_CLIENT_EMAIL=your-service-account-email@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Firebase Client Config (if used)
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

# Email Service (for OTP delivery)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-email-app-password
```

### 2. Frontend (`frontend/.env.local`)

Create `frontend/.env.local` with the following variables:

```env
# Backend API Base URL
NEXT_PUBLIC_API_BASE=http://localhost:3001/api

# Firebase Client Config
NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-firebase-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
```

> **Note:** Never commit `.env` or `.env.local` files containing real secrets to version control.

---

## Getting Started

The repository is split into `backend` and `frontend`. Open **two separate terminals** to run both services concurrently.

### 1. Install & Run Backend (Port `3001`)

```bash
cd backend
bun install
bun run dev
```

Once running:
- **API Base URL:** `http://localhost:3001/api`
- **Swagger API Docs:** `http://localhost:3001/swagger`

### 2. Install & Run Frontend (Port `3000`)

```bash
cd frontend
npm install
npm run dev
```

Once running, open `http://localhost:3000` in your browser.

### Additional Frontend Scripts

```bash
npm run build   # Build for production
npm run start   # Start production server
npm run lint    # Run ESLint
```

---

## API Overview & Documentation

All backend endpoints are served under the `/api` prefix. Interactive API documentation is available at `http://localhost:3001/swagger`.

| Group | Prefix | Description |
| :--- | :--- | :--- |
| **Auth & OTP** | `/api/auth` | Login (Firebase / Verifier), registration, token refresh, OTP send/verify, password reset, verifier account creation |
| **User Profile** | `/api/user` | Get/update profile, pinned badges, and CRUD for education (`/education`) and experience (`/experience`) |
| **Badges** | `/api/badges` | List all active badges in the catalog and fetch badge details by ID |
| **Badge Requests** | `/api/badge-requests` | Upload evidence files (`/upload`), create badge requests, and view own requests (`/my-requests`) |
| **Projects** | `/api/project` | Upload project cover images (`/upload`) and CRUD for Featured Projects |
| **Professor** | `/api/professor` | View all badge requests (`/badge-requests`) and student directory with badge stats (`/students`) *(verifier role only)* |
| **Feedback** | `/api/feetback` | Submit evaluation criteria results and feedback for badge requests |

---

## Deployment

### Backend (Docker / Render)

Build and run the backend container using [backend/Dockerfile](backend/Dockerfile):

```bash
cd backend
docker build -t skill-wallet-backend .
docker run -p 3001:3001 --env-file .env skill-wallet-backend
```

### Frontend (Vercel)

1. Import this repository into [Vercel](https://vercel.com).
2. Set the **Root Directory** to `frontend`.
3. Configure the environment variables listed under `frontend/.env.local`, pointing `NEXT_PUBLIC_API_BASE` to your production backend URL.

---

## Troubleshooting

- **`Missing script: "dev"` when running `npm run dev` in the root directory**
  - The root `package.json` does not define dev scripts. Run `npm run dev` inside `frontend/` and `bun run dev` inside `backend/`.
- **File upload fails with Cloudinary errors**
  - Verify that `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` are properly set in `backend/.env`.
- **OTP emails are not being delivered**
  - Check `EMAIL_USER` and `EMAIL_PASS` in `backend/.env` (if using Gmail, make sure to use an App Password).
- **Redirected back to `/` when accessing `/user/...` or `/professor/...`**
  - `frontend/middleware.ts` enforces role-based access using the `token` and `userRole` (`user` or `verifier`) cookies. Ensure you are signed in with an account matching the route's role.
