# Apex Health

A full-stack healthcare management platform built with React, Node.js, PostgreSQL (via Prisma ORM), Redis, and Socket.IO. It supports multi-role access (patient, doctor, admin, staff, nurse, lab technician, technical staff), real-time communication, video consultations, AI-assisted symptom analysis, appointment scheduling with Stripe payments, lab management, and push notifications. Video consultations use peer-to-peer WebRTC with Socket.IO signalling.

> **Mid-project scope:** the pharmacy, staff attendance and analytics modules are deferred to a later phase. Their API and screens are not in this build; they are specified in [docs/SRS.md §3.12](docs/SRS.md) and their database tables are kept.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
  - [Authentication](#authentication)
  - [User Profile](#user-profile)
  - [Doctors](#doctors)
  - [Appointment Slots](#appointment-slots)
  - [Appointments](#appointments)
  - [Patients](#patients)
  - [Prescriptions](#prescriptions)
  - [Doctor Notes](#doctor-notes)
  - [Medications and Reminders](#medications-and-reminders)
  - [Lab Tests](#lab-tests)
  - [Lab Results](#lab-results)
  - [Video Consultations](#video-consultations)
  - [Chat](#chat)
  - [AI Assistant](#ai-assistant)
  - [Notifications](#notifications)
  - [Support Tickets](#support-tickets)
  - [Admin](#admin)
  - [Webhooks](#webhooks)
- [Role Reference](#role-reference)
- [WebSocket Events](#websocket-events)
- [Deployment](#deployment)
- [Phase 5 Security Implementation & Testing](#phase-5-security-implementation--testing)

---

## Tech Stack

### Backend

| Layer | Technology |
|---|---|
| Runtime | Node.js with TypeScript (ESM) |
| Framework | Express v5 |
| ORM | Prisma |
| Database | PostgreSQL |
| Cache / Queue | Redis + BullMQ |
| Real-time | Socket.IO |
| Auth | JWT (access + refresh token rotation) |
| Payments | Stripe |
| AI | Google Gemini |
| Video | WebRTC (peer-to-peer) + Socket.IO signalling, STUN/TURN |
| Push Notifications | Web Push (VAPID) |
| Email | Nodemailer (SMTP) |
| File Storage | Cloudinary |
| Logging | Pino |

### Frontend

| Layer | Technology |
|---|---|
| Framework | React 19 + TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| UI Components | Chakra UI |
| State | Zustand |
| Server State | TanStack Query v5 |
| Forms | React Hook Form + Zod |
| Charts | Recharts |
| Animations | Framer Motion |
| Real-time | Socket.IO Client |

---

## Project Structure

```
Apex_Health/
├── backend/
│   ├── prisma/                   # Prisma schema and migrations
│   ├── scripts/                  # Seed and utility scripts
│   │   ├── comprehensive-seed.ts
│   │   ├── seed-slots.ts
│   │   ├── seed-test-users.ts
│   │   ├── run-tests.ts
│   │   └── clear-appointments.ts
│   ├── src/
│   │   ├── app.ts                # Express application, route mounting
│   │   ├── server.ts             # HTTP server + Socket.IO bootstrap
│   │   ├── config/               # Environment config and DI container
│   │   ├── controllers/          # Request handlers (21 modules)
│   │   ├── middlewares/          # Auth, rate limiting, error handling
│   │   ├── queues/               # BullMQ queue definitions
│   │   ├── repositories/         # Database access layer (Prisma wrappers)
│   │   ├── routes/               # Express routers (21 modules)
│   │   ├── services/             # Business logic layer (20 modules)
│   │   ├── sockets/              # Socket.IO event handlers
│   │   ├── types/                # Shared TypeScript types
│   │   ├── utils/                # Helpers (tokens, email, etc.)
│   │   └── workers/              # BullMQ workers (medication reminders)
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── vercel.json
└── frontend/
    ├── public/
    ├── src/
    │   ├── api/                  # Axios instances and API helpers
    │   ├── components/           # Shared UI components
    │   ├── hooks/                # Custom React hooks
    │   ├── pages/                # Page components per role
    │   ├── store/                # Zustand stores
    │   ├── types/                # Shared TypeScript types
    │   └── utils/                # Frontend utilities
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    ├── tsconfig.json
    └── vite.config.ts
```

---

## Getting Started

### Prerequisites

- Node.js 20 or later
- PostgreSQL database (local or managed, e.g. Aiven)
- Redis 7 or later (local or managed, e.g. Upstash)
- Docker Engine with Docker Compose (for containerized setup)
- A Stripe account (test mode is fine)
- A Google Gemini API key

### Backend Setup

```bash
cd backend
cp .env.example .env
# Fill in the PostgreSQL, Redis, and required service values in .env

npm install
npx prisma generate
npx prisma db push       # or prisma migrate deploy for production

npm run dev              # starts tsx watch on src/server.ts
```

Seed sample data (optional):

```bash
npx tsx scripts/comprehensive-seed.ts
npx tsx scripts/seed-slots.ts
```

### Docker Compose Setup

Docker Compose starts local MySQL 8.4 and Redis 7 services with separate frontend/backend images. Copy `.env.example` to `.env` and set unique `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD` values. No external Redis URL is needed in Compose. The Docker image generates a MySQL Prisma client from the shared schema; Vercel continues to use the PostgreSQL Prisma schema. Keep `.env` private; it is ignored by Git.

```bash
docker compose up --build
```

Compose runs the frontend Vite server and backend TypeScript watcher with source volumes mounted for hot reload. Changes under `frontend/` and `backend/src/` apply without rebuilding the images. Open `http://localhost:5173` (or the configured `FRONTEND_PORT`). On first startup, the backend synchronizes the Prisma schema and seeds demo data if the database has no users. The seed accounts share the password `TestPass123!`.

Stop the containers with `Ctrl+C`, or run `docker compose down`. MySQL and Redis data volumes are preserved when containers stop; `docker compose down -v` deletes them.

### Frontend Setup

```bash
cd frontend
cp .env.example .env.local
# Set VITE_API_URL to the backend URL (the frontend adds /api when omitted).

npm install
npm run dev              # starts Vite dev server on http://localhost:5173
```

---

## Environment Variables

All variables below belong in `backend/.env`. Copy from `backend/.env.example`.

| Variable | Description |
|---|---|
| `NODE_ENV` | `development` or `production` |
| `PORT` | Server port (default: `5000`) |
| `CLIENT_URL` | Frontend origin for CORS |
| `DATABASE_URL` | PostgreSQL connection string |
| `PG_HOST`, `PG_PORT`, `PG_USER`, `PG_PASSWORD`, `DB_NAME` | PostgreSQL settings used to build `DATABASE_URL` in Docker Compose |
| `JWT_ACCESS_SECRET` | Secret for access tokens (use `openssl rand -hex 64`) |
| `JWT_REFRESH_SECRET` | Secret for refresh tokens |
| `JWT_ACCESS_EXPIRES_IN` | Access token lifetime (e.g. `15m`) |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token lifetime (e.g. `7d`) |
| `SMTP_HOST` | SMTP server host |
| `SMTP_PORT` | SMTP server port |
| `SMTP_USER` | SMTP username / email address |
| `SMTP_PASS` | SMTP password or app password |
| `EMAIL_FROM` | Sender address shown in emails |
| `REDIS_URL` | Redis connection URL |
| `STRIPE_SECRET_KEY` | Stripe secret key (`sk_test_...`) |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret (`whsec_...`) |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key (`pk_test_...`) |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GEMINI_MODEL` | Gemini model name (e.g. `gemini-1.5-flash`) |
| `VAPID_PUBLIC_KEY` | VAPID public key for Web Push |
| `VAPID_PRIVATE_KEY` | VAPID private key for Web Push |
| `VAPID_EMAIL` | Contact email for Web Push (`mailto:...`) |
| `STUN_URLS` | Comma-separated STUN URLs for WebRTC (default: Google public STUN) |
| `TURN_URL` | Optional TURN server URL (needed on strict networks) |
| `TURN_USERNAME` | TURN username (used only when all three TURN values are set) |
| `TURN_CREDENTIAL` | TURN password |
| `PAYMENT_CURRENCY` | Stripe Checkout currency (default: `gbp`) |
| `BYPASS_PAYMENT` | Development only: skip Stripe. The server refuses to start with this set in production. |

Generate VAPID keys:

```bash
npx web-push generate-vapid-keys
```

---

## API Reference

All routes are prefixed with `/api`. Authenticated routes require a valid `accessToken` cookie or `Authorization: Bearer <token>` header.

Responses follow this envelope structure:

```json
{ "success": true, "data": { ... } }
{ "success": false, "message": "Error description" }
```

---

### Authentication

Base path: `/api/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/register` | No | Register a new user. Sends OTP via email. |
| POST | `/verify-otp` | No | Verify email OTP to activate account. |
| POST | `/resend-otp` | No (rate-limited) | Resend verification OTP. |
| POST | `/login` | No | Log in and receive access + refresh tokens. |
| POST | `/refresh-token` | No | Rotate refresh token and get new access token. |
| POST | `/logout` | No | Clear auth cookies and invalidate session. |

**POST /api/auth/register**

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "SecurePass123",
  "role": "patient"
}
```

**POST /api/auth/login**

```json
{
  "email": "jane@example.com",
  "password": "SecurePass123"
}
```

Response sets `accessToken` and `refreshToken` as HTTP-only cookies.

---

### User Profile

Base path: `/api/user` — Requires authentication.

| Method | Path | Description |
|---|---|---|
| GET | `/profile` | Get the authenticated user's profile. |
| PUT | `/profile` | Update name, avatar, or other profile fields. |
| PUT | `/change-password` | Change the current user's password. |

---

### Doctors

Base path: `/api/doctors`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/` | No | Any | List all doctors (public browse). |
| GET | `/:doctorId` | No | Any | Get a doctor's public profile. |
| GET | `/:doctorId/slots` | No | Any | Get available slots for a doctor. |
| GET | `/me` | Yes | doctor | Get authenticated doctor's own profile. |
| PUT | `/me` | Yes | doctor | Update authenticated doctor's profile. |
| GET | `/dashboard-stats` | Yes | doctor | Get doctor's dashboard statistics. |
| GET | `/today-appointments` | Yes | doctor | Get today's appointment list. |

---

### Appointment Slots

Base path: `/api/slots`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/available` | No | Any | Query available slots. |
| POST | `/` | Yes | doctor | Create one or more availability slots. |
| POST | `/bulk` | Yes | doctor | Alias for bulk slot creation. |
| GET | `/me` | Yes | doctor | Get own slot list. |
| DELETE | `/:slotId` | Yes | doctor | Delete a specific slot. |

**GET /api/slots/available** — Query Parameters:

| Parameter | Type | Description |
|---|---|---|
| `doctorId` | string | Filter by doctor. |
| `date` | string (ISO 8601) | Filter by date. |
| `specialization` | string | Filter by specialization. |

---

### Appointments

Base path: `/api/appointments` — All routes require authentication.

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/` | patient | Book an appointment. Returns Stripe payment intent. |
| POST | `/verify-payment` | patient | Confirm Stripe payment and finalize booking. |
| GET | `/patient/me` | patient | Get the authenticated patient's appointments. |
| GET | `/clinical/all` | doctor | Get all appointments for the authenticated doctor. |
| GET | `/:appointmentId` | Any | Get appointment details by ID. |
| PATCH | `/:appointmentId/status` | doctor | Update appointment status (confirmed, completed, etc.). |
| POST | `/:appointmentId/cancel` | patient, doctor | Cancel an appointment. |
| POST | `/:appointmentId/reschedule` | patient, doctor | Reschedule an appointment. |

**POST /api/appointments**

```json
{
  "doctorId": "doc_id",
  "slotId": "slot_id",
  "reason": "Routine checkup"
}
```

Response includes a `paymentIntentClientSecret` for Stripe Elements on the frontend.

---

### Patients

Base path: `/api/patients` — Requires authentication. Roles: patient, admin.

| Method | Path | Description |
|---|---|---|
| GET | `/dashboard-stats` | Get patient dashboard summary. |
| GET | `/profile` | Get patient-specific profile (medical info). |
| PATCH | `/profile` | Update patient medical profile. |

---

### Prescriptions

Base path: `/api/prescriptions` — Requires authentication.

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/` | doctor | Create a prescription. |
| GET | `/my` | patient | Get prescriptions issued to the patient. |
| GET | `/doctor/my` | doctor | Get prescriptions written by the doctor. |
| GET | `/:id` | Any | Get prescription by ID. |
| PATCH | `/:id` | doctor, admin | Update prescription status. |

**POST /api/prescriptions**

```json
{
  "patientId": "patient_id",
  "appointmentId": "appt_id",
  "medications": [
    { "name": "Amoxicillin", "dosage": "500mg", "frequency": "3x daily", "duration": "7 days" }
  ],
  "notes": "Take after meals."
}
```

---

### Doctor Notes

Base path: `/api/notes` — Requires authentication. Role: doctor.

| Method | Path | Description |
|---|---|---|
| POST | `/` | Create a clinical note for a patient. |
| GET | `/my` | Get all notes created by the authenticated doctor. |
| GET | `/patient/:patientId` | Get notes for a specific patient. |
| PATCH | `/:id` | Update a clinical note. |
| DELETE | `/:id` | Delete a clinical note. |

---

### Medications and Reminders

Base path: `/api/medication-reminders` — Requires authentication. Role: patient.

| Method | Path | Description |
|---|---|---|
| POST | `/` | Create a medication reminder. |
| GET | `/` | List all reminders for the authenticated patient. |
| GET | `/my` | Alias for the above. |
| PATCH | `/:id/toggle` | Enable or disable a specific reminder. |
| DELETE | `/:id` | Delete a reminder. |

Reminders are processed by a BullMQ worker and delivered as push notifications.

---

### Lab Tests

Base path: `/api/lab`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/tests` | No | Any | Get the catalog of available lab tests. |
| GET | `/tests/categories` | No | Any | Get test category list. |
| POST | `/requests` | Yes | doctor | Create a lab test request for a patient. |
| GET | `/requests/doctor/my-requests` | Yes | doctor | Get lab requests created by the doctor. |
| GET | `/requests/pending` | Yes | staff, nurse, lab_technician, admin | Get pending sample collections. |
| PUT | `/requests/:id/sample-collected` | Yes | staff, nurse, lab_technician, admin | Mark sample as collected. |
| PUT | `/requests/:id/results` | Yes | staff, nurse, lab_technician, admin | Submit lab results. |
| GET | `/barcode/:barcode` | Yes | staff, nurse, lab_technician, admin | Find request by barcode. |
| GET | `/requests/patient/my-requests` | Yes | patient | Get the patient's own lab requests. |
| GET | `/requests/:id/results` | Yes | patient, doctor | Get results for a specific request. |
| GET | `/requests/:id/download` | Yes | patient, doctor | Download lab report as PDF. |
| POST | `/tests` | Yes | admin | Add a new test to the catalog. |

---

### Lab Results

Base path: `/api/lab-results` — Requires authentication.

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/` | lab_technician, admin | Create a lab result entry. |
| GET | `/my-queue` | lab_technician, admin | Get the result queue. |
| GET | `/patient` | patient | Get results for the authenticated patient. |
| GET | `/:id` | Any | Get a specific result by ID. |
| PATCH | `/:id` | lab_technician, admin | Update a result. |
| PATCH | `/:id/status` | lab_technician, admin | Update result status. |

---

### Video Consultations

Base path: `/api/video` — Requires authentication.

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/room/:appointmentId` | patient, doctor (own appointment) | Call context: ICE servers, display names, other party. |
| POST | `/rooms/:appointmentId/start` | patient, doctor (own, confirmed) | Record that the call started. |
| POST | `/rooms/:appointmentId/end` | patient, doctor (own) | Record that the call ended (idempotent). |
| GET | `/active` | admin | List all currently active calls. |

Calls are peer-to-peer WebRTC: audio and video go directly between the two browsers (DTLS-SRTP). The server only relays signalling (`webrtc:offer`, `webrtc:answer`, `webrtc:ice-candidate`) between the two parties of the appointment, and supplies ICE servers from `STUN_URLS` / `TURN_*`.

---

### Chat

Base path: `/api/chat` — Requires authentication.

| Method | Path | Description |
|---|---|---|
| GET | `/direct/conversations` | List all direct message conversations. |
| GET | `/:appointmentId/messages` | Get the chat history for an appointment. |
| POST | `/:appointmentId/read` | Mark all messages in a conversation as read. |

Real-time messaging is handled over Socket.IO (see [WebSocket Events](#websocket-events)).

---

### AI Assistant

Base path: `/api/ai` — Requires authentication.

| Method | Path | Description |
|---|---|---|
| POST | `/analyze` | Submit symptoms and receive an AI triage analysis. |
| POST | `/ask` | Ask a general health-related question. |
| GET | `/history` | List past AI session summaries. |
| GET | `/session/:id` | Get full details of a specific AI session. |

Powered by Google Gemini. Responses are informational only and do not constitute medical advice.

**POST /api/ai/analyze**

```json
{
  "symptoms": ["headache", "fever", "fatigue"],
  "duration": "3 days",
  "severity": "moderate"
}
```

---

### Notifications

Base path: `/api/notifications` — Requires authentication.

| Method | Path | Description |
|---|---|---|
| GET | `/` | Get all notifications for the authenticated user. |
| GET | `/unread-count` | Get the count of unread notifications. |
| GET | `/vapid-public-key` | Get the VAPID public key for push subscription. |
| POST | `/subscribe` | Register a push notification subscription. |
| POST | `/unsubscribe` | Remove a push notification subscription. |
| PATCH | `/:id/read` | Mark a single notification as read. |
| PATCH | `/read-all` | Mark all notifications as read. |
| DELETE | `/:id` | Delete a notification. |

---

### Support Tickets

Base path: `/api/tickets` — Requires authentication.

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/stats` | technical_staff, admin | Get system statistics. |
| GET | `/` | technical_staff, admin | List all tickets. |
| GET | `/mine` | Any | Get tickets filed by the authenticated user. |
| GET | `/:id` | Any (ownership enforced) | Get a ticket by ID. |
| POST | `/` | Any | File a new support ticket. |
| PATCH | `/:id` | technical_staff, admin | Update ticket status or assignee. |
| DELETE | `/:id` | admin | Delete a ticket. |

---

### Admin

Base path: `/api/admin` — Requires authentication. Role: admin.

| Method | Path | Description |
|---|---|---|
| GET | `/dashboard-stats` | Admin dashboard overview statistics. |
| GET | `/appointments/recent` | List recent appointments across all doctors. |
| POST | `/users` | Create a new staff user. |
| POST | `/staff` | Alias for creating a staff user. |
| DELETE | `/users/:userId` | Delete a user by ID. |
| PUT | `/users/:userId/role` | Update a user's role. |
| GET | `/users` | List all users in the system. |

---

### Webhooks

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/webhooks/stripe` | Stripe signature | Handle Stripe payment events. Raw body required. |

Stripe webhooks must be registered in the Stripe dashboard pointing to `https://yourdomain.com/api/webhooks/stripe`. Signature is verified using `STRIPE_WEBHOOK_SECRET`.

---

## Role Reference

| Role | Description |
|---|---|
| `patient` | End users who book appointments and view their records. |
| `doctor` | Licensed practitioners who manage appointments, notes, and prescriptions. |
| `admin` | Platform administrators with full access. |
| `staff` | General staff (reception, admin support). |
| `nurse` | Nursing staff with access to lab and patient workflows. |
| `lab_technician` | Lab staff who process samples and upload results. |
| `technical_staff` | IT / helpdesk staff who manage support tickets. |

---

## WebSocket Events

The server exposes a Socket.IO endpoint at `/socket.io`. The client must authenticate by passing the access token in the `auth` handshake object.

```js
const socket = io('http://localhost:5000', {
  withCredentials: true,
  auth: { token: '<accessToken>' }
});
```

### Emitted by Server

| Event | Payload | Description |
|---|---|---|
| `joined` | `{ appointmentId }` | Room join confirmed (only parties of the appointment may join). |
| `message:new` | `{ message }` | A new chat message. |
| `typing:start` / `typing:stop` | `{ userId }` | The other party is typing. |
| `messages:read` | `{ appointmentId, userId }` | Messages were marked read. |
| `notification:new` | `{ notification }` | A new in-app notification. |
| `call:invite` | `{ appointmentId, callType, callerId, callerName }` | Incoming call (sent to the other party only). |
| `call:accept` / `call:reject` / `call:end` | `{ userId }` | Call state from the other party. |
| `webrtc:offer` / `webrtc:answer` / `webrtc:ice-candidate` | `{ offer \| answer \| candidate, userId }` | Relayed WebRTC signalling. |
| `error` | `{ message }` | Generic error (no internal detail). |

### Emitted by Client

| Event | Payload | Description |
|---|---|---|
| `join:appointment` / `leave:appointment` | `{ appointmentId }` | Join or leave an appointment room. |
| `message:send` | `{ appointmentId, content, fileUrl?, fileType? }` | Send a chat message (≤ 4,000 chars; https file URL; JPEG, PNG or PDF). |
| `typing:start` / `typing:stop` | `{ appointmentId }` | Typing indicator. |
| `messages:read` | `{ appointmentId }` | Mark messages as read. |
| `call:invite` | `{ appointmentId, callType?, callerName? }` | Start a call. |
| `call:accept` / `call:reject` / `call:end` | `{ appointmentId }` | Call control. |
| `webrtc:offer` / `webrtc:answer` / `webrtc:ice-candidate` | `{ appointmentId, offer \| answer \| candidate }` | WebRTC signalling (≤ 16 KB). |

---

## Deployment

### Backend (Vercel / Node)

The backend includes a `vercel.json` at `backend/vercel.json`. Ensure all environment variables from the table above are configured in your deployment target.

```bash
npm run build      # Compiles TypeScript -> dist/
npm run start      # Runs node dist/server.js
```

### Frontend (Vercel / Netlify)

The frontend includes a `vercel.json` at `frontend/vercel.json` with SPA fallback configured.

```bash
npm run build      # Outputs to frontend/dist/
```

Set the following environment variable on your hosting platform:

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend URL; set the frontend Vercel project to `https://<backend-domain>/api` |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

---

## Phase 5 Security Implementation & Testing

This project incorporates the defensive programming controls and secure coding standards developed for **Project Activity 5: Basic Secure Coding Implementation**.

### Security Enhancements Summary
1. **Secure Input Validation (Task 1):**
   - Centralized validation in `frontend/src/utils/security.ts`.
   - Mandatory field enforcement, whitespace trimming, min/max length boundaries, format regex (name/email/date).
   - Accessible inline feedback using `aria-required`, `aria-invalid`, `aria-live="polite"`, and `aria-describedby`.
2. **XSS Defense & Content Security Policy (Task 2):**
   - Strict Content-Security-Policy (CSP) meta tag in `frontend/index.html`.
   - Dynamic user-controlled data rendered via safe React text nodes and `escapeHTML()`.
   - Tested against 5 hostile vectors (`<script>`, `<img>`, `<svg>`, `<a href>`, SQL injection fragments).
3. **Secure Client-Side File Selection (Task 3):**
   - File attachment support in patient booking (`BookAppointmentPage.tsx`).
   - Client-side extension whitelist (`.pdf`, `.jpg`, `.jpeg`, `.png`), 2MB size limit, 0-byte file check, and double-extension rejection (e.g. `report.pdf.exe`).
   - Architecture notice indicating that client-side validation is screening-only.
4. **Sensitive Information Handling & Session Teardown (Task 4):**
   - Storage footprint minimization in `sessionStorage` (only `role`, `displayName`, and session ID; no passwords).
   - Full state teardown on logout (clears `sessionStorage`, `localStorage`, in-memory cache, navigation replacement).
5. **Password Strength Checker (Task 5):**
   - Integrated instructor's `password_strength_helper.js` untouched via `frontend/public/js/password_strength_helper.js`.
   - Real-time password evaluation in `Register.tsx` displaying score (0–6), status (Weak / Moderate / Strong), advice, and color-coded meter.

### How to Run and Test
```bash
# 1. Install frontend dependencies
cd frontend
npm install

# 2. Build for production (verifies TypeScript & CSP compatibility)
npm run build

# 3. Preview portal locally
npm run preview
# Open http://localhost:4173 in your browser

# 4. Run automated test screenshots
cd ..
node capture_screenshots.js
# Screenshots are saved to docs/screenshots/
```

### Security Deliverables
- **Security Audit:** [`AUDIT.md`](./AUDIT.md)
- **Documentation Report (Word):** [`Project Phase 5.docx`](./Project%20Phase%205.docx)
- **Documentation Report (PDF):** [`Project Phase 5.pdf`](./Project%20Phase%205.pdf)
- **Test Screenshots:** [`docs/screenshots/`](./docs/screenshots/)

---

## Activity 6 — Backend Integration, JWT and Authorization

Group: Daniyal Haider (23F-3029) — Doctor Clinical Notes module; Shahzad (23F-3012) — Support Tickets module.

What was added:

| Area | Files |
|---|---|
| Server-side input validation (Zod) | `backend/src/middlewares/validate.ts`, `backend/src/validators/*.ts` |
| JWT check (HS256 only) and role check | `backend/src/middlewares/authMiddleware.ts` |
| Safe error responses, 404 handler | `backend/src/middlewares/errorHandler.ts`, `backend/src/app.ts` |
| Login without password-hash leak, role whitelist on register | `backend/src/services/authService.ts`, `backend/src/routes/authRoutes.ts` |
| Notes module (Daniyal) | `backend/src/{routes/noteRoutes,controllers/noteController,services/noteService}.ts`, `frontend/src/pages/doctor/DoctorNotesPage.tsx` |
| Tickets module (Shahzad) | `backend/src/{routes/ticketRoutes,controllers/ticketController,services/ticketService}.ts`, `frontend/src/pages/staff/SystemTicketsPage.tsx` |
| Mock / demo-mode data removed | `frontend/src/pages/{Login,Register}.tsx`, `doctor/DoctorAppointmentsPage.tsx`, `patient/BookAppointmentPage.tsx` |
| Database setup + tests | `backend/scripts/activity6-seed.ts`, `backend/scripts/activity6-tests.ts`, `docs/activity6/` |

How to run and test (needs PostgreSQL and Redis 5+):

```bash
cd backend
npm install && npx prisma generate && npx prisma db push
npm run dev                 # terminal 1
npm run seed:activity6      # terminal 2: demo users, password TestPass123!
npm run test:activity6      # full test run -> docs/activity6/test-results.txt
```

Demo accounts: `test.admin@apex.com`, `test.doctor@apex.com`, `test.doctor2@apex.com`, `test.patient@apex.com`, `test.tech@apex.com`.

Note: the backend uses Prisma 6. Prisma 5's database engine was blocked by Windows Smart App Control; the Prisma 6 engine is not.

---

## License

MIT
