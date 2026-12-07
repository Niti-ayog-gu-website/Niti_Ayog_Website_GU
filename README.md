# SkillMap Goa — NITI Aayog Research & Analytics Portal

Full-stack web application built for the **NITI Aayog SSM 2025–26** study at **Goa University**: *"Mapping Unemployment in Educated Youth of Goa"* (aligned with **Viksit Goa @ 2037** and **Viksit Bharat 2047**).

The platform combines a public research landing page with an authenticated admin portal for managing student, alumni, and Goa University admission datasets, syncing responses from Google Sheets, importing/exporting Excel/CSV spreadsheets, and visualizing youth survey and industry skill-gap analytics.

---

## Tech Stack

### Frontend (`/frontend`)
- **Framework:** React 18 (Create React App)
- **Styling:** Tailwind CSS 3 + custom CSS
- **Data Visualization:** Recharts
- **Spreadsheet & Export Utilities:** `xlsx`, `html-to-image`, `jszip`, `file-saver`
- **Dev Proxy:** `http-proxy-middleware`

### Backend (`/backend`)
- **Runtime & Framework:** Node.js, Express 5
- **Database:** MongoDB with Mongoose 9
- **Authentication:** JWT (`jsonwebtoken`) & `bcryptjs`
- **Integrations & File Handling:** `googleapis` (Google Sheets API v4), `multer`, `xlsx`, `nodemailer`

---

## Architecture

The application is split into a **React 18 SPA frontend**, an **Express 5 REST API backend**, and **MongoDB** persistence, alongside two data-ingestion paths (live database sync/uploads and offline `.xlsx`-to-JSON preprocessing for static survey analytics).

```mermaid
flowchart TB
    subgraph Client["Frontend (React 18 SPA)"]
        Home["Home & Login Pages"]
        LiveDash["Live Dashboards (Students, GU Students, Alumni)"]
        StaticDash["Survey Dashboards (Research, Industry)"]
        AuthCtx["AuthContext (JWT + authFetch)"]
        JsonData["Static JSON (surveyData.json, industryData.json)"]
    end

    subgraph Offline["Offline Data Scripts"]
        XlsxFiles["Source Workbooks (.xlsx)"]
        ConvertScripts["convert.js / convertIndustry.js"]
    end

    subgraph Backend["Backend (Node.js + Express 5)"]
        AuthMW["Auth Middleware (JWT protect / x-api-key)"]
        Controllers["Controllers (Admin, Student, Alumni, Admission, Upload)"]
        ExcelSvc["excelImportService + uploadStore (Preview / Map / Export)"]
        SheetsSvc["sheetsSync (Startup + 5-min Interval)"]
    end

    subgraph External["Database & External Services"]
        Mongo["MongoDB (Admin, Student, Alumni, AdmissionRecord)"]
        GSheets["Google Sheets API v4"]
        AppsScript["Google Apps Script Webhooks"]
        SMTP["SMTP / Email (Nodemailer OTP)"]
    end

    XlsxFiles --> ConvertScripts --> JsonData --> StaticDash
    Home --> AuthCtx
    LiveDash --> AuthCtx
    AuthCtx -- "HTTPS / Bearer JWT" --> AuthMW --> Controllers
    Controllers --> Mongo
    Controllers --> ExcelSvc --> Mongo
    Controllers -- "OTP Reset" --> SMTP
    SheetsSvc -- "Read Ranges" --> GSheets
    SheetsSvc -- "Upsert by Email" --> Mongo
    AppsScript -- "POST + x-api-key" --> AuthMW
```

### Key Architectural Layers

1. **Client State & Routing (`frontend/src/App.js`, `AuthContext.js`):**
   - Uses component state in `App.js` to switch between the public landing page (`Home`), admin authentication (`Login`), and role-protected dashboards (`Students`, `GUStudents`, `Alumni`, `Research`, `Industry`).
   - `AuthContext.js` persists the admin JWT and profile in `localStorage` and wraps protected requests via `authFetch` (auto-logging out on HTTP `401`).
   - During local development (`npm start`), `setupProxy.js` proxies `/api/upload`, `/api/export`, and `/api/admission-records` to `http://localhost:5000`, while `AuthContext.js` uses `REACT_APP_API_URL`.

2. **API, Auth & Role Guards (`backend/middleware/`):**
   - `protect.js` validates `Authorization: Bearer <token>` JWTs, verifies that the `Admin` account is active, and enforces `superAdminOnly` on admin-management endpoints.
   - `auth.js` (`verifyWebhookSecret`) validates the `x-api-key` header against `WEBHOOK_SECRET` for incoming Google Apps Script webhook payloads.

3. **Data Ingestion & Persistence (`backend/services/`, `backend/models/`):**
   - **Google Sheets Sync (`sheetsSync.js`):** On server boot and every 5 minutes via `setInterval`, pulls rows from configured student and alumni sheets (`STUDENT_SHEET_ID`, `ALUMNI_SHEET_ID`) using `config/googleSheets.js` (falling back to a stub if credentials are absent) and upserts records into MongoDB by `email`.
   - **Two-Step Spreadsheet Import (`uploadController.js`, `excelImportService.js`):** Accepts `.xlsx`/`.xls`/`.csv` uploads via `multer`, suggests field mappings using `constants/columnMap.js`, stores temporary session metadata in `uploadStore.js`, and on confirmation upserts `Student`, `Alumni`, or `AdmissionRecord` documents—preserving unmapped columns in `extra_fields` (`AdmissionRecord`).
   - **Static Survey Pipeline:** `convertIndustry.js` and `frontend/convert.js` preprocess `.xlsx` survey exports into `industryData.json` and `surveyData.json`, which `useIndustryData.js` and `useExcelData.js` aggregate client-side for `IndustryDashboard` and `ResearchDashboard`.

---

## Project Structure

```text
Niti_Ayog_Website_GU/
├── backend/
│   ├── config/
│   │   ├── db.js                  # MongoDB connection setup
│   │   └── googleSheets.js        # Google Sheets API v4 client (with graceful dev stub)
│   ├── constants/
│   │   ├── alumniDropdowns.js     # Filter options for alumni dashboard
│   │   ├── columnMap.js           # Excel/CSV header aliases & required field definitions
│   │   └── dropdowns.js           # Filter options for student dashboard
│   ├── controllers/
│   │   ├── adminController.js     # Admin auth, OTP password reset, superadmin management
│   │   ├── admissionController.js # GU admission records CRUD/querying
│   │   ├── alumniController.js    # Alumni webhook, querying & deletion
│   │   ├── studentController.js   # Student webhook, querying & deletion
│   │   └── uploadController.js    # Excel/CSV upload preview, confirmation & export
│   ├── middleware/
│   │   ├── auth.js                # Webhook x-api-key verification
│   │   └── protect.js             # JWT verification & superadmin role guard
│   ├── models/
│   │   ├── Admin.js
│   │   ├── AdmissionRecord.js
│   │   ├── Alumni.js
│   │   └── Student.js
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── admissionRoutes.js
│   │   ├── alumniRoutes.js
│   │   ├── studentRoutes.js
│   │   └── uploadRoutes.js
│   ├── services/
│   │   ├── excelImportService.js  # Workbook parsing, column auto-mapping & Excel export
│   │   └── sheetsSync.js          # Startup & scheduled Google Sheets sync
│   ├── utils/
│   │   ├── sendEmail.js           # Nodemailer helper for OTP emails
│   │   └── uploadStore.js         # Temporary session store for staged file uploads
│   ├── createSuperAdmin.js        # One-time script to seed a superadmin account
│   └── server.js                  # Express app entry point & 5-min sync scheduler
├── frontend/
│   ├── public/                    # Static assets & Goa University logo
│   └── src/
│       ├── components/
│       │   ├── charts/            # Reusable Recharts components
│       │   ├── DataTable.js
│       │   ├── Navbar.js
│       │   └── StatCard.js
│       ├── context/
│       │   └── AuthContext.js     # Admin JWT session & authFetch helper
│       ├── data/
│       │   ├── industryData.json  # Processed industry perspective survey data
│       │   └── surveyData.json    # Processed youth research survey data
│       ├── hooks/
│       │   ├── useExcelData.js    # Aggregations for ResearchDashboard
│       │   └── useIndustryData.js # Aggregations for IndustryDashboard
│       ├── pages/
│       │   ├── Home.js            # Public research overview & team landing page
│       │   ├── Login.js           # Admin login & OTP password recovery
│       │   ├── StudentDashboard.js
│       │   ├── GUStudentsDashboard.js
│       │   ├── AlumniDashboard.js
│       │   ├── ResearchDashboard.js
│       │   └── IndustryDashboard.js
│       ├── utils/
│       │   ├── api.js             # Dropdown constants & mock reference data
│       │   └── downloadChartsZip.js # Export dashboard charts as a ZIP of PNGs
│       ├── App.js
│       └── setupProxy.js          # Local dev API proxy configuration
├── convertIndustry.js             # Converts industry Excel responses to frontend/src/data/industryData.json
├── FinalAlumniData.xlsx           # Source alumni/survey spreadsheet
└── NITI Aayog Project (New (FI) - Industry Perspective) (Responses).xlsx
```

---

## Features

- **Public Research Portal (`Home`):** Presents Goa unemployment indicators, research objectives, mixed-methods methodology, UN SDG alignments (SDGs 4, 8, 9, 10), and the Goa University research team.
- **Role-Based Admin Portal:** JWT-protected dashboards (`admin` and `superadmin` roles) with email OTP password reset.
- **Student & Alumni Dashboards:** Searchable, filterable tables and detail modals synced automatically from Google Sheets every 5 minutes or triggered manually.
- **GU Students / Admission Records (`GUStudentsDashboard`):** Manages Goa University admission records, normalizes categories, renders Recharts breakdowns, and supports bulk Excel/CSV import and export.
- **Dynamic Spreadsheet Import (`POST /api/upload/preview` & `/confirm`):** Parses `.xlsx`, `.xls`, and `.csv` files up to 10 MB, suggests column mappings using `backend/constants/columnMap.js`, and preserves unmapped columns in `extra_fields`.
- **Research & Industry Analytics (`ResearchDashboard`, `IndustryDashboard`):** Interactive pie and bar charts over processed survey JSON datasets with one-click ZIP export of chart PNGs.

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** instance (local or MongoDB Atlas)
- *(Optional)* Google Cloud service account credentials with read access to your Google Sheets
- *(Optional)* SMTP/email credentials for OTP password-reset emails

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `backend/.env` file with the following variables:

```env
# Server & Database
PORT=5000
MONGO_URI=mongodb://localhost:27017/niti_ayog_gu
FRONTEND_URL=http://localhost:3000

# Authentication
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRE=7d

# Webhook Security (Google Apps Script)
WEBHOOK_SECRET=your_webhook_api_key

# Google Sheets Sync (optional in local dev — server boots with a stub if omitted)
STUDENT_SHEET_ID=your_student_google_sheet_id
ALUMNI_SHEET_ID=your_alumni_google_sheet_id
# Provide service account JSON string here OR place backend/config/serviceAccount.json
GOOGLE_SERVICE_ACCOUNT=

# Email (Nodemailer OTP for forgot-password)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

*(Optional)* Seed the initial superadmin account (update the default credentials in `backend/createSuperAdmin.js` before running):

```bash
node createSuperAdmin.js
```

Start the backend server:

```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```

The API server runs at `http://localhost:5000`.

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Create a `frontend/.env` file:

```env
REACT_APP_API_URL=http://localhost:5000
```

> **Note:** `frontend/src/setupProxy.js` routes `/api/upload`, `/api/export`, and `/api/admission-records` to `http://localhost:5000` during `npm start`, while other `/api` requests in the proxy configuration target the Render deployment URL unless called directly via `REACT_APP_API_URL` in `AuthContext.js`.

Start the frontend development server:

```bash
npm start
```

The React app opens at `http://localhost:3000`.

### Available Frontend Scripts

In `frontend/`:
- `npm start` — Run the development server
- `npm test` — Run tests in watch mode
- `npm run build` — Build the production bundle into `frontend/build/`

---

## Data Conversion Scripts

To regenerate the static JSON datasets used by the Industry and Research dashboards from `.xlsx` files:

- **Industry Perspective Data** (run from repository root):
  ```bash
  node convertIndustry.js
  ```
  Reads `NITI Aayog Project (New (FI) - Industry Perspective) (Responses).xlsx` and writes `frontend/src/data/industryData.json`.

- **Survey / Alumni Data** (run from `frontend/`):
  ```bash
  cd frontend
  node convert.js
  ```
  Reads `frontend/FinalAlumniData.xlsx` and outputs `data.json`.

---

## API Overview

All routes are mounted under `/api`:

| Group | Endpoints | Auth |
| --- | --- | --- |
| **Admin Auth** | `POST /admin/login`, `POST /admin/forgot-password`, `POST /admin/verify-otp`, `POST /admin/reset-password` | Public |
| **Admin Profile** | `GET /admin/me`, `PUT /admin/change-password` | Bearer JWT |
| **Superadmin** | `POST /admin/create`, `GET /admin/all`, `PUT /admin/:id/deactivate` | Bearer JWT (`superadmin`) |
| **Students** | `GET /students`, `GET /students/:id`, `DELETE /students/:id`, `GET /dropdowns`, `POST /students/sync` | Bearer JWT |
| **Alumni** | `GET /alumni`, `GET /alumni/:id`, `DELETE /alumni/:id`, `GET /alumni/dropdowns`, `POST /alumni/sync` | Bearer JWT |
| **Admissions** | `GET /admission-records`, `GET /admission-records/:id`, `DELETE /admission-records/:id` | Bearer JWT |
| **Upload / Export** | `POST /upload/preview`, `POST /upload/confirm`, `GET /export/:type` | Bearer JWT |
| **Webhooks** | `POST /webhook`, `POST /alumni/webhook` | `x-api-key` header |

