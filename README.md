# ANVAYA — Intelligent Student–Alumni Networking & Mentorship Platform

> **Connect. Learn. Grow Together.**

ANVAYA is a full-stack web application developed as a **B.Tech Computer Science & Engineering Major Project** (Acropolis Institute of Technology & Research, Indore) to bridge undergraduate students and alumni through searchable mentor discovery, transparent profile-based mentor recommendations, structured mentorship request workflows, session scheduling, and in-app notifications.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Project Objectives](#2-project-objectives)
3. [Implemented Features](#3-implemented-features)
4. [Implemented Scope vs. Planned Future Scope](#4-implemented-scope-vs-planned-future-scope)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [Repository Structure](#7-repository-structure)
8. [Database Design](#8-database-design)
9. [Recommendation Engine](#9-recommendation-engine)
10. [API Endpoints Reference](#10-api-endpoints-reference)
11. [Installation & Setup Guide](#11-installation--setup-guide)
12. [Automated Verification & Testing](#12-automated-verification--testing)
13. [Team Contributions](#13-team-contributions)
14. [Academic License](#14-academic-license)

---

## 1. Problem Statement

Engineering students frequently depend on fragmented personal contacts, generic social networks, or static alumni portals when seeking career guidance, placement preparation, and technical domain advice. These channels neither rank mentors against a student's skills and career aspirations nor provide an integrated workflow to manage outreach, mentor responses, session scheduling, and status notifications.

---

## 2. Project Objectives

- Provide secure, role-separated onboarding and authentication for **students** and **alumni**.
- Store structured academic (`StudentProfile`) and industry (`AlumniProfile`) profiles linked cleanly to `User` accounts.
- Enable multi-criteria keyword search, filtering, and pagination across an interactive **Alumni Directory**.
- Compute transparent, explainable mentor rankings using a deterministic `40 / 30 / 20 / 10` weighted scoring algorithm.
- Manage the full mentorship lifecycle from student outreach and mentor acceptance/rejection to 1-on-1 session scheduling.
- Deliver persistent in-app notifications with unread counters on workflow state transitions.

---

## 3. Implemented Features

### Role-Aware Authentication & Route Guards
- **Registration (`POST /api/auth/register`):** Self-registration for `student` and `alumni` accounts with server-side `express-validator` rules, duplicate email detection (`409 Conflict`), and `bcryptjs` (`12` salt rounds) password hashing via Mongoose pre-save hooks.
- **Stateless JWT Session (`POST /api/auth/login`, `GET /api/auth/me`):** Issues signed JSON Web Tokens (`7d` default expiry) stored in `localStorage` (`anvaya_token`), attached automatically via Axios interceptors (`Authorization: Bearer <token>`), and validated per request by `protect` middleware.
- **Role-Based Authorization:** Frontend `ProtectedRoute` and backend `authorize('student')` / controller role checks restrict student-only capabilities (such as requesting mentorship or fetching personalized recommendations) and mentor-only actions (responding to or scheduling assigned requests).

### Profile Management
- **Student Profiles:** Track `branch`, `academicYear`, `skills[]`, `interests[]`, `careerGoals`, `bio`, `githubUrl`, `linkedinUrl`, and `portfolioUrl`.
- **Alumni Profiles:** Track `graduationYear`, `company`, `designation`, `experience`, `skills[]`, `expertise[]`, `location`, `bio`, `linkedinUrl`, and `availableForMentorship`.
- **Role-Adapted Editor (`StudentProfilePage.jsx`):** Dynamically renders student or alumni profile fields at `/profile`.

### Alumni Directory & Discovery
- **Search & Multi-Filter Querying (`GET /api/profile/alumni`):** Keyword search across mentor name, company, designation, skills, and expertise; dropdown filters for company, skill, and graduation year; pagination (`9` results per page default).
- **Interactive Outreach:** Students can inspect alumni details and submit tailored mentorship request messages directly through an interactive request modal (`AlumniDirectoryPage.jsx`).
- **Examiner Demo Seeder (`POST /api/profile/seed-alumni`):** Optional one-click or CLI utility to populate 6 sample alumni profiles across partner organizations for quick demonstration.

### Explainable Mentor Recommendations
- **Weighted Profile Matching (`GET /api/recommendations/alumni`):** Student-only endpoint computing a `0–100` match score per mentor along with human-readable match reasons (`score > 0` paginated list) and separating `0`-score profiles into a lower-prominence `discoveryData` list (up to `3` entries). Email addresses are excluded from recommendation payloads.

### Mentorship Requests, Scheduling & Notifications
- **Lifecycle Workflow:** Supports `pending`, `accepted`, `rejected`, `completed`, and `cancelled` states; blocks self-requests and duplicate active (`pending` or `accepted`) student–alumni requests.
- **Session Scheduling (`POST /api/mentorship/:id/schedule`):** Assigned alumni mentors schedule `date`, `time`, `duration` (`15–180` minutes), `mode` (`online` or `in-person`), `locationDetails`, and preparation `notes` on accepted requests.
- **In-App Notifications (`/api/notifications`):** Generates persistent notifications (`request_received`, `request_accepted`, `request_rejected`, `session_scheduled`) displayed in the sticky navigation bell (`15s` polling in `AppNavbar.jsx`) with single and bulk read actions.

---

## 4. Implemented Scope vs. Planned Future Scope

| Status | Feature / Capability | Implementation Notes |
| :--- | :--- | :--- |
| **Implemented** | Role-aware Auth & JWT Protection | React `AuthContext` + `ProtectedRoute`, Node/Express `protect` & `authorize`, `bcryptjs` (12 rounds) |
| **Implemented** | Student & Alumni Profiles | Dedicated `StudentProfile` & `AlumniProfile` schemas with `1:1` `User` references |
| **Implemented** | Searchable Alumni Directory | Text/regex search, company/skill/year filters, pagination, request modal, demo seeder |
| **Implemented** | Explainable Mentor Recommendations | Deterministic `40/30/20/10` weighted scoring with phrase & stop-word token matching |
| **Implemented** | Mentorship Workflow & Scheduling | Request validation, duplicate prevention, accept/reject notes, `online`/`in-person` scheduler |
| **Implemented** | In-App Notifications | MongoDB `Notification` collection with recipient isolation, unread counter & mark-read routes |
| **Not Implemented (Future Scope)** | Jobs & Internships Board | Planned Phase 7+ enhancement; no active jobs routes or UI in this repository |
| **Not Implemented (Future Scope)** | Campus Events & Webinars | Planned Phase 7+ enhancement; no events model, API, or page implemented |
| **Not Implemented (Future Scope)** | Shared Learning Resources Hub | Planned Phase 7+ enhancement |
| **Not Implemented (Future Scope)** | Admin Verification Portal UI | `admin` exists as a schema/guard enum role, but no dedicated Admin dashboard UI is built |
| **Not Implemented (Future Scope)** | Real-Time Chat & SMTP Email Alerts | Planned integration for live messaging, automated emails, and calendar invites |
| **Not Implemented (Future Scope)** | ML / TF-IDF Semantic Ranking | Future upgrade once sufficient historical mentorship outcome data is accumulated |

---

## 5. Technology Stack

| Layer | Technology | Version / Configuration |
| :--- | :--- | :--- |
| **Frontend Library** | React (`react`, `react-dom`) | `^19.3.1` |
| **Build Tool & Dev Server** | Vite (`vite`, `@vitejs/plugin-react`) | `^8.3.4` (dev server port `5173`, `/api` proxy to `:5000`) |
| **Client Routing** | React Router (`react-router-dom`) | `^7.18.4` |
| **HTTP Client** | Axios (`axios`) | `^1.20.0` (centralized interceptors in `client/src/services/api.js`) |
| **Styling & Icons** | Vanilla CSS3 + CSS Custom Properties, `lucide-react` | `lucide-react ^1.61.0` (custom CSS modules/files; no Tailwind CSS) |
| **Frontend Linter** | Oxlint (`oxlint`) | `^1.88.0` |
| **Backend Runtime & Framework** | Node.js (v18+), Express (`express`) | `express ^5.3.0` |
| **Security & Middleware** | `helmet`, `cors`, `morgan`, `express-validator`, `bcryptjs`, `jsonwebtoken` | Helmet `^8.3.0`, bcrypt `12` rounds, JWT (`HS256`, `7d` default) |
| **Database & ODM** | MongoDB Atlas + Mongoose (`mongoose`) | `mongoose ^9.11.2`, target database `anvaya` |
| **Environment Management** | `dotenv` | `^18.0.8` |

---

## 6. System Architecture

```
+-------------------------------------------------------------------------+
|                       CLIENT TIER (Browser / Port 5173)                 |
|  React 19 SPA  |  React Router 7  |  AuthContext  |  Vanilla CSS3      |
|  Centralized Axios Client (attaches Bearer JWT, handles 401 redirect)   |
+------------------------------------+------------------------------------+
                                     |
                        HTTP / JSON REST API (/api/*)
                        (Vite dev proxy -> localhost:5000)
                                     v
+-------------------------------------------------------------------------+
|                     APPLICATION TIER (Node.js / Port 5000)              |
|  Express 5 App (server/src/app.js)                                      |
|   ├── Security & Logging: helmet, cors (CLIENT_URL), morgan, JSON body  |
|   ├── Validation & Auth:  express-validator, protect (JWT), authorize   |
|   └── Controllers:        auth, profile, mentorship, notification, rec. |
+------------------------------------+------------------------------------+
                                     |
                           Mongoose 9 ODM Queries
                                     v
+-------------------------------------------------------------------------+
|                   PERSISTENCE TIER (MongoDB Atlas: "anvaya")            |
|  Collections: users | studentprofiles | alumniprofiles |                |
|               mentorshiprequests | notifications                        |
+-------------------------------------------------------------------------+
```

**Separation of Entry Points:** `server/src/app.js` configures Express middleware, routes, 404 fallback, and global error handling cleanly without binding a socket, while `server/src/server.js` loads `.env`, invokes `connectDB()`, and starts listening on `PORT` (default `5000`).

---

## 7. Repository Structure

```text
major-1/
├── .gitignore
├── README.md
│
├── client/                                 # React + Vite Single-Page Application
│   ├── public/
│   │   ├── favicon.svg
│   │   └── icons.svg
│   ├── src/
│   │   ├── assets/                         # Static image assets
│   │   ├── components/
│   │   │   ├── AppNavbar.jsx / .css        # Sticky role-aware nav & 15s notification bell
│   │   │   └── ProtectedRoute.jsx          # Auth & role route guard
│   │   ├── context/
│   │   │   └── AuthContext.jsx             # Global auth state, login, register, logout, /auth/me check
│   │   ├── pages/
│   │   │   ├── AlumniDirectoryPage.jsx / .css
│   │   │   ├── AuthPages.css
│   │   │   ├── DashboardPage.jsx / .css      # Student & Alumni dashboards + scheduler
│   │   │   ├── LandingPage.jsx / .css
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   └── StudentProfilePage.jsx / .css # Role-adapted student/alumni profile editor
│   │   ├── services/
│   │   │   └── api.js                      # Configured Axios instance & JWT interceptors
│   │   ├── App.jsx                         # Public & protected route tree
│   │   ├── index.css                       # Global design tokens & utility styles
│   │   └── main.jsx                        # React DOM root mount
│   ├── .gitignore
│   ├── .oxlintrc.json
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js                      # Dev server (5173) & /api -> :5000 proxy
│
└── server/                                 # Node.js + Express + Mongoose Backend
    ├── .env.example                        # Safe environment variable template
    ├── package.json
    ├── package-lock.json
    └── src/
        ├── config/
        │   └── db.js                       # MongoDB Atlas connection helper (dbName: 'anvaya')
        ├── controllers/
        │   ├── auth.controller.js
        │   ├── mentorship.controller.js
        │   ├── notification.controller.js
        │   ├── profile.controller.js
        │   └── recommendation.controller.js
        ├── middleware/
        │   └── auth.middleware.js          # protect (JWT verify) & authorize(...roles)
        ├── models/
        │   ├── AlumniProfile.js
        │   ├── MentorshipRequest.js
        │   ├── Notification.js
        │   ├── StudentProfile.js
        │   └── User.js
        ├── routes/
        │   ├── auth.routes.js
        │   ├── health.routes.js
        │   ├── mentorship.routes.js
        │   ├── notification.routes.js
        │   ├── profile.routes.js
        │   └── recommendation.routes.js
        ├── scripts/                        # Seeding, diagnostics & regression test suites
        │   ├── diagnoseScores.js
        │   ├── seedAlumni.js
        │   ├── testPhase3.js
        │   ├── testPhase4.js
        │   ├── testPhase5.js
        │   └── testPhase6Regression.js
        ├── app.js                          # Express app setup (middleware & routes)
        └── server.js                       # Entry point (dotenv -> connectDB -> listen)
```

---

## 8. Database Design

ANVAYA connects to MongoDB Atlas database **`anvaya`** through five Mongoose models:

| Collection | Model File | Key Fields & Indexes | Relationships |
| :--- | :--- | :--- | :--- |
| `users` | `User.js` | `name`, `email` (`unique`), `password` (`select: false`, bcrypt `12` salt rounds), `role` (`student` \| `alumni` \| `admin`), `avatar`, `timestamps` | Referenced by all profile, request, and notification documents |
| `studentprofiles` | `StudentProfile.js` | `user` (`unique`), `branch`, `academicYear`, `skills[]`, `interests[]`, `bio`, `careerGoals`, `githubUrl`, `linkedinUrl`, `portfolioUrl` | `1:1` ObjectId ref to `User` |
| `alumniprofiles` | `AlumniProfile.js` | `user` (`unique`), `graduationYear`, `company`, `designation`, `experience`, `skills[]`, `expertise[]`, `bio`, `location`, `linkedinUrl`, `availableForMentorship`; compound `text` index on `company`, `designation`, `skills`, `expertise`, `bio` | `1:1` ObjectId ref to `User` |
| `mentorshiprequests` | `MentorshipRequest.js` | `student`, `alumni`, `topic`, `message`, `status` (`pending` \| `accepted` \| `rejected` \| `completed` \| `cancelled`), `responseNote`, `session` (`isScheduled`, `date`, `time`, `duration`, `mode`, `locationDetails`, `notes`); compound index `{ student: 1, alumni: 1, status: 1 }` | Links Student `User` and Alumni `User` |
| `notifications` | `Notification.js` | `recipient`, `sender`, `type` (`request_received` \| `request_accepted` \| `request_rejected` \| `session_scheduled` \| `system`), `title`, `message`, `relatedId`, `isRead` | Refs `User` (`recipient`, `sender`) and `MentorshipRequest` (`relatedId`) |

---

## 9. Recommendation Engine

Implemented in `server/src/controllers/recommendation.controller.js`, ANVAYA evaluates every alumni profile against the requesting student's `StudentProfile` using a **deterministic weighted scoring algorithm (0–100 points)**:

$$\text{Total Score} = \text{Skills (max 40)} + \text{Interests vs. Expertise (max 30)} + \text{Career Goals vs. Expertise (max 20)} + \text{Branch Relevance (max 10)}$$

1. **Shared Skills (`40` pts max):** Case-insensitive phrase-level and partial-word matching between student `skills` and alumni `skills`:
   $$\text{skillPoints} = \min\left(40,\ \text{round}\left(\frac{\text{matchedSkills}}{\text{studentSkills.length}} \times 40\right)\right)$$
2. **Interests vs. Expertise (`30` pts max):** Phrase-preserving comparison (`"System Architecture"` partially matches `"System Design"` via shared keywords of length ≥ 4).
3. **Career Goals vs. Expertise (`20` pts max):** Tokenizes free-text `careerGoals`, filters common English noise via a `STOP_WORDS` set, and compares against alumni `expertise`.
4. **Academic Branch Relevance (`10` pts fixed if matched):** Tokenizes student `branch` and awards `10` points when relevant tokens match the mentor's `designation`, `company`, `skills`, or `expertise`.
5. **Zero-Score Isolation & Privacy:** Alumni scoring `> 0` appear in paginated ranked `data[]` with exact `reasons[]` explanations; mentors scoring `0` are isolated in `discoveryData[]` (up to `3` items) for general browsing. User `email` fields are never returned in recommendation payloads.

---

## 10. API Endpoints Reference

All **19** mounted backend endpoints under `/api`:

### System Health (`/api/health`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Returns API health, environment, uptime, and Mongoose database connection state |

### Authentication (`/api/auth`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new `student` or `alumni` account (`express-validator`, bcryptjs) and return JWT |
| `POST` | `/api/auth/login` | Public | Verify email/password with `bcrypt.compare` and return JWT |
| `GET` | `/api/auth/me` | Protected (`protect`) | Return currently authenticated safe user object |

### Profiles & Alumni Directory (`/api/profile`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/profile/me` | Protected (`protect`) | Retrieve current user's `StudentProfile` (lazily auto-created if missing) or `AlumniProfile` |
| `PUT` | `/api/profile/me` | Protected (`protect`) | Update current user's name and role-specific profile fields |
| `GET` | `/api/profile/alumni` | Public | Search & filter alumni (`search`, `company`, `skill`, `graduationYear`, `page`, `limit`) |
| `GET` | `/api/profile/alumni/:id` | Public | Retrieve alumni profile details by `AlumniProfile._id` or `User._id` |
| `POST` | `/api/profile/seed-alumni` | Public (Demo/Dev) | Populate 6 demo alumni profiles if empty (or re-seed with `?force=true`) |

### Mentorship Workflow (`/api/mentorship`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/mentorship/request` | Protected (`student` role) | Create mentorship request; blocks self-requests & duplicate active requests |
| `GET` | `/api/mentorship/my-requests` | Protected (`protect`) | Fetch student outgoing or alumni incoming requests |
| `PUT` | `/api/mentorship/:id/status` | Protected (Assigned Alumni) | Accept or reject a request (`accepted` / `rejected`) with optional `responseNote` |
| `POST` | `/api/mentorship/:id/schedule` | Protected (Assigned Alumni) | Schedule session (`date`, `time`, `duration`, `mode`, `locationDetails`, `notes`) |
| `GET` | `/api/mentorship/sessions` | Protected (`protect`) | List scheduled mentorship sessions for the logged-in user |
| `GET` | `/api/mentorship/stats` | Protected (`protect`) | Return mentorship request and session summary statistics |

### Notifications (`/api/notifications`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/notifications` | Protected (`protect`) | Fetch recipient's notifications and unread count |
| `PUT` | `/api/notifications/:id/read` | Protected (`protect`) | Mark a single notification as read |
| `PUT` | `/api/notifications/read-all` | Protected (`protect`) | Mark all notifications for the current user as read |

### Recommendations (`/api/recommendations`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/recommendations/alumni` | Protected + `authorize('student')` | Ranked `0–100` alumni recommendations with `reasons[]` and zero-score `discoveryData[]` |

---

## 11. Installation & Setup Guide

### Prerequisites
- **Node.js** `v18.0.0` or higher (Node `v18+` built-in `fetch` is used by regression scripts)
- **npm** `v9.0.0` or higher
- **MongoDB Atlas** cluster (or MongoDB URI targeting database `anvaya`)

### Step 1: Clone the Repository (`submission-ready` branch)
```bash
git clone -b submission-ready https://github.com/dhanrajsingh-sura/major-1.git
cd major-1
```

### Step 2: Install Dependencies (Lockfile-Pinned)
```bash
# Backend dependencies
cd server
npm ci

# Frontend dependencies
cd ../client
npm ci
```

### Step 3: Configure Backend Environment Variables
Create `server/.env` from `server/.env.example`:
```bash
# Windows (PowerShell / CMD)
copy server\.env.example server\.env

# macOS / Linux
cp server/.env.example server/.env
```

Update `server/.env` with your local/Atlas settings (never commit `.env` to Git):
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/anvaya?retryWrites=true&w=majority
JWT_SECRET=<your-strong-random-32plus-char-secret>
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:5173
```

### Step 4: Seed Demo Alumni Data (Optional for Local Testing)
Seeds 6 sample alumni mentor accounts into `anvaya` using placeholder demo accounts defined in `server/src/controllers/profile.controller.js`:
```bash
cd server
npm run seed:alumni
```

### Step 5: Run Both Servers
Open two terminals:

**Terminal 1 — Backend API (`http://localhost:5000`):**
```bash
cd server
npm run dev        # development with nodemon (or `npm start` for node src/server.js)
```

**Terminal 2 — Frontend Client (`http://localhost:5173`):**
```bash
cd client
npm run dev
```

Verify the backend health check at `http://localhost:5000/api/health` and open `http://localhost:5173` in your browser.

---

## 12. Automated Verification & Testing

### Frontend Checks (`client/`)
```bash
cd client
npm run lint       # Runs oxlint static checks
npm run build      # Compiles production bundle via Vite into client/dist/
```

### Backend End-to-End Regression Suite (`server/`)
`npm test` executes `server/src/scripts/testPhase6Regression.js`, which runs **27 automated end-to-end checks** covering authentication, profiles, alumni directory filtering/pagination, mentorship request validation & scheduling, notification delivery, and recommendation scoring/isolation, then deletes its temporary QA records during teardown.

**Prerequisite:** Because `testPhase6Regression.js` sends HTTP requests to `http://localhost:5000/api` and connects directly to `MONGODB_URI`, ensure:
1. `server/.env` has valid `MONGODB_URI` and `JWT_SECRET` values, and
2. The backend server (`npm start` or `npm run dev` in `server/`) is actively running on port `5000`.

Then run in a second terminal:
```bash
cd server
npm test
```

Additional module test/diagnostic scripts available in `server/src/scripts/`:
- `node src/scripts/testPhase3.js` — Alumni profile & directory API checks
- `node src/scripts/testPhase4.js` — Mentorship lifecycle & notification checks
- `node src/scripts/testPhase5.js` — Weighted recommendation scoring checks
- `node src/scripts/diagnoseScores.js` — Score breakdown diagnostic utility

---

## 13. Team Contributions

Developed for B.Tech Computer Science & Engineering at **Acropolis Institute of Technology & Research, Indore**.

| Team Member | Enrollment No. | Primary Role | Key Contributions |
| :--- | :--- | :--- | :--- |
| **Dhanraj Singh Sura** | `0827RL231022` | Frontend Developer | React 19 + Vite SPA architecture, React Router setup, `AuthContext` & `ProtectedRoute`, `AppNavbar`, role dashboards, profile forms, and Alumni Directory UI in Vanilla CSS3 |
| **Harshwardhan Sharma** | `0827RL231033` | Backend & Database Developer | Express 5 REST APIs, MongoDB Atlas connection & Mongoose schemas, `bcryptjs`/JWT security middleware, mentorship workflow logic, and deterministic `40/30/20/10` recommendation engine |
| **Bhumika Patidar** | `0827RL231017` | Testing, Documentation & UML Diagrams | QA test scenarios & execution, UML/ER architectural modeling, and project documentation |

**Faculty Guide:** Prof. Seema Jhade (Assistant Professor, Department of CSE)

---

## 14. Academic License

Developed for academic evaluation and learning purposes (`ISC` package license in `server/package.json`).
