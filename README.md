# Societal Innovation Collaboration Portal (SIH26043)

A full-stack civic-tech platform built for **Smart India Hackathon Problem Statement SIH26043 (Jharkhand)**. It connects **Citizens**, **Government Admins**, **Universities**, and **Industry CSR Partners** on one transparent lifecycle—from reporting a local problem with geo-tagged photo evidence to engineering solutions, funding them, tracking milestones, and verifying resolution on the ground.

> **Disclaimer:** Academic / student prototype. Not an official government website and not affiliated with the Government of Jharkhand.

- **Live Web App (Vercel):** https://citizen-problem-final.vercel.app/
- **Repository:** https://github.com/satyamkr7654/citizen_problem_final

---

## 1. Tech Stack & Architecture

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS 3, React Hook Form, Zod, Leaflet (`react-leaflet`) | Role-based SPA dashboards, interactive maps, form validation, custom SVG charts |
| **Backend** | Spring Boot 4.1.3 (Java 21), Spring Security, Spring Data JPA (Hibernate), Bean Validation | REST API, JWT-in-cookie auth, CSRF protection, business rules, photo processing |
| **Database** | MySQL 8 + Flyway (`V1`–`V6` migrations) | Relational data store with versioned schema & pessimistic row locks |
| **Testing & Lint** | JUnit 5 + Spring MockMvc + H2 (MySQL mode), Vitest + Testing Library + jsdom, `oxlint`, Prettier | 74 backend tests, 115 frontend tests, static linting |
| **Deployment** | Vercel (Frontend + `/api/*` rewrite proxy) + Render (Backend Docker) + Managed MySQL 8 | Single-origin cookie compatibility across separate frontend/backend hosts |

### Request Flow (Local & Production)

```text
Browser (React SPA)
   │  fetch('/api/...', { credentials: 'same-origin', headers: { 'X-XSRF-TOKEN': ... } })
   ▼
Same-Origin Proxy (Vite dev server locally  OR  Vercel rewrite in production)
   │  forwards /api/* -> Spring Boot API
   ▼
Spring Security Filter Chain
   ├─ SessionFilter: reads HttpOnly `sip_session` JWT cookie -> loads User from DB -> checks ACTIVE & session_version
   ├─ SpaCsrfTokenRequestHandler: validates X-XSRF-TOKEN header against XSRF-TOKEN cookie
   └─ Role Authorization: /api/admin/** (ADMIN), /api/university/** (UNIVERSITY), /api/industry/** (INDUSTRY), POST /api/problems/** (CITIZEN)
   ▼
Service Layer (@Transactional + Pessimistic Row Locking `SELECT ... FOR UPDATE`)
   ▼
MySQL 8 Database + Local Upload Directory (`UPLOAD_DIR`)
```

*(Alternative single-server deployment: set `FRONTEND_DIR=../frontend/dist` on the backend so Spring Boot serves both the built React app and `/api/*` from one origin.)*

---

## 2. Repository Structure

```text
citizen_problem/
├── README.md                  # This complete project guide
├── backend/
│   ├── Dockerfile             # Multi-stage Maven + Java 21 JRE image (binds 0.0.0.0:${PORT})
│   ├── .env.example           # Environment variable template (never commit real .env)
│   ├── pom.xml                # Spring Boot 4.1.3, JPA, Security, Flyway, MySQL, OAuth2-JOSE
│   ├── docs/API.md            # Complete REST API contract
│   └── src/main/java/com/sip/portal/
│       ├── PortalApplication.java
│       ├── admin/             # Account approval, problem review/assign, monthly trends, stats
│       ├── auth/              # Register, login, logout, JWT HttpOnly cookies, login throttling
│       ├── common/            # Centralized ApiException & JSON error handler
│       ├── config/            # SecurityConfig (CSP, CSRF, RBAC), FrontendConfig (SPA fallback), AppProperties
│       ├── demo/              # DemoDataLoader (populates empty DB only when DEMO_DATA=true)
│       ├── notification/      # In-app notifications & transactional Notifier helper
│       ├── pledge/            # Industry support offers, budget cap enforcement, university responses
│       ├── problem/           # Problem CRUD, Jharkhand geo-checks, 500m duplicate search, PhotoStorage, feedback
│       ├── project/           # Proposals, budget items, 4 ordered milestones, completion & return-for-work
│       └── user/              # User, Organization, Role, AccountStatus
├── frontend/
│   ├── vercel.json            # /api/* proxy rewrite to backend + SPA fallback to index.html
│   ├── package.json           # React 19, Vite 8, Tailwind 3, Vitest, oxlint, Prettier
│   ├── docs/                  # ARCHITECTURE.md, DEPLOYMENT.md, DEMO.md, VIVA.md
│   └── src/
│       ├── routes/            # AppRouter, ProtectedRoute (auth + role guards), RootLayout (scroll + #hash)
│       ├── context/           # AuthContext (session restore, login, logout, 401 handler)
│       ├── services/          # apiClient.js (only HTTP caller) + per-domain service modules
│       ├── schemas/           # Zod form schemas aligned with backend validation
│       ├── hooks/             # useAsync, useAuth, useDecision, useUnreadCount
│       ├── constants/         # Categories, Jharkhand districts, status config, map colors
│       ├── utils/             # Distance/district math, image compression, chart math, filter/sort helpers
│       ├── components/        # Role-grouped UI, charts, Leaflet LocationPicker, PhotoUpload, modals
│       └── pages/             # Role dashboards, lists, detail dossiers, PublicProblems, Notifications
```

---

## 3. Roles & Capabilities

| Role | Access & Capabilities |
|---|---|
| **Visitor** (unauthenticated) | View home page & Public Problems map (`/problems`). Sees only verified problems (`VALIDATED`, `ASSIGNED`, `IN_PROGRESS`, `SOLVED`) with no citizen name/address/photo/description and coordinates rounded to ~1 km. |
| **Citizen** (auto-approved on register) | Submit geo-tagged problems with optional photo, get 500 m duplicate warnings, filter/track all verified reports & own reports, receive notifications, submit 1–5 star feedback + on-ground verification once `SOLVED`. |
| **Govt. Admin** (bootstrapped or demo) | View live stats, monthly trends, district/category charts & overdue alerts; approve/reject pending University & Industry accounts; validate/reject reports; assign validated reports to approved universities; approve/request-changes on proposals; confirm completion (`SOLVED`) or return for more work. |
| **University** (requires Admin approval) | View assigned problems; accept (with department, faculty lead, student count 1–100) or decline back to `VALIDATED`; submit/resubmit proposals with budget items; accept/decline industry support offers; complete the 4 milestones strictly in order; request completion. |
| **Industry** (requires Admin approval) | Browse approved open proposals with funding progress bars; offer `FUNDING`, `EQUIPMENT`, or `MENTORSHIP` (funding capped by remaining budget); withdraw pending offers; track all pledges. |

---

## 4. Complete End-to-End Workflow & Business Rules

### State Machine

```text
[SUBMITTED] ──(Admin Reject + reason)──▶ [REJECTED]  (visible only to author & admins)
     │
(Admin Validate)
     ▼
[VALIDATED] ◀──(University Decline + reason)──┐
     │                                        │
(Admin Assign to Approved University)         │
     ▼                                        │
[ASSIGNED] ───────────────────────────────────┘
     │
(University Accept + Team Details → creates 4 milestones)
     ▼
[IN_PROGRESS]
  ├─ University submits Proposal (summary ≥50 chars, approach ≥50 chars, 1–104 wks, 1–20 budget items)
  ├─ Admin Approves Proposal (or Requests Changes → University edits & resubmits)
  ├─ Industry offers Support (FUNDING ≤ remaining budget, EQUIPMENT, or MENTORSHIP; 1 pending offer per org per problem)
  ├─ University accepts/declines offers & completes 4 milestones IN ORDER:
  │     1. Design  →  2. Prototype  →  3. Field Deployment  →  4. Citizen Handover
  └─ University Requests Completion (requires Approved Proposal + All 4 Milestones Done)
     │
     ├─(Admin Return for More Work + reason → reopens Milestone 4)
     │
(Admin Confirm Solved → auto-declines any leftover pending pledges)
     ▼
 [SOLVED] ──▶ Original Citizen submits 1–5 Star Feedback & On-Ground Verification (once)
```

### Key Rules Enforced by the Backend
- **Case ID Format:** `JH-<Year>-<CategoryCode>-<100 + DB_ID>` (e.g. `JH-2026-WTR-0101`).
- **Geo-Validation (`Jharkhand.java`):** Pin must be inside Jharkhand's bounding box (`lat` 21.95–25.35, `lng` 83.3–87.98) and within `90 km` of the selected district headquarters across all 24 Jharkhand districts.
- **Duplicate Warning (`SimilarService.java`):** Bounding-box query followed by Haversine filter for open problems (`not SOLVED/REJECTED`) of the same category within **500 m**. Warns only; never blocks submission. Unverified reports by other users appear anonymized.
- **Overdue Stage Limits (`StageLimits.java`):**
  - `SUBMITTED`: 2 days
  - `VALIDATED`: 7 days
  - `ASSIGNED`: 7 days
  - `IN_PROGRESS`: 180 days
- **Notifications:** Saved inside the same database transaction as the triggering action (`Notifier.java`). If a transaction fails/rolls back, no false notification is created.
- **Concurrency Safety:** All state-changing operations acquire a pessimistic write lock (`SELECT ... FOR UPDATE` via `ProblemRepository.findForUpdate`) so concurrent admin/university/industry actions serialize cleanly instead of causing double-spending or race conditions.

---

## 5. Database Schema & Flyway Migrations

Migrations run automatically on startup via Flyway (`backend/src/main/resources/db/migration/`):
- **`V1__initial_schema.sql`:** `organizations`, `users`, `problems`, `status_history`, `assignments`, `industry_support`, `feedback` + indexes (`ix_problem_status`, `ix_problem_district`).
- **`V2__account_approval.sql`:** Adds `account_status` (`ACTIVE`/`PENDING`/`REJECTED`), `reviewed_by`, `reviewed_at` on `users`.
- **`V3__university_projects.sql`:** Adds `completion_requested_at` on `assignments`; creates `milestones`, `proposals`, `proposal_items` (with `amount_inr > 0` check).
- **`V4__industry_pledges.sql`:** Replaces `industry_support` with `pledges` (`FUNDING`/`EQUIPMENT`/`MENTORSHIP`, `PENDING`/`ACCEPTED`/`DECLINED`/`WITHDRAWN`).
- **`V5__notifications_and_stage_age.sql`:** Creates `notifications` table, adds `status_since` on `problems` for overdue tracking, and adds `ix_problem_location (category, latitude, longitude)`.
- **`V6__session_version.sql`:** Adds `session_version` integer on `users` for global session revocation on logout.

---

## 6. Security & Privacy Design

1. **HttpOnly Signed JWT Cookie (`SessionCookies.java`):** Session JWT (HS256, 8h lifetime) is stored in `sip_session` (`HttpOnly`, `SameSite=Strict`, `Path=/api`, `Secure` configurable via `COOKIE_SECURE`). Browser JS cannot read it (XSS token theft blocked).
2. **Instant Revocation & DB-Backed Role Check (`SessionFilter.java`):** Every request loads the user from MySQL, verifies `account_status == ACTIVE` and `user.session_version == jwt.ver`. Calling `/api/auth/logout` increments `session_version`, invalidating all active tokens for that user across all devices.
3. **CSRF Protection:** Spring Security `csrf().spa()` sets `XSRF-TOKEN` (triggered on `GET /api/auth/me`), and `apiClient.js` attaches `X-XSRF-TOKEN` on every non-GET request.
4. **Password Security & Throttling:** BCrypt cost factor `12` (`8–72` chars, at least 1 digit). Login always runs a dummy hash check when an email does not exist to prevent timing enumeration. `LoginThrottle` blocks an `(email | IP)` pair with HTTP `429` for 15 minutes after 5 failed attempts.
5. **Safe Image Uploads (`PhotoStorage.java` + `utils/image.js`):** Frontend resizes images to JPEG (`max 1600px`); backend validates MIME/ImageIO reader (`jpeg`/`png`), enforces `MAX_PIXELS = 25,000,000` before decoding (prevents image bombs), redraws onto a flat RGB `BufferedImage` and re-encodes as `<UUID>.jpg` (strips EXIF/GPS metadata and neutralizes disguised scripts), and validates filenames with a strict UUID regex to block path traversal.
6. **Content Security Policy (`SecurityConfig.java`):** `default-src 'self'` restricts scripts to the app's own origin; `style-src` allows `'self' 'unsafe-inline'` and Google Fonts for Leaflet/charts; `img-src` allows OpenStreetMap tiles; `frame-ancestors 'none'` + `X-Frame-Options: DENY` block clickjacking.

---

## 7. API Endpoints Summary (`/api`)

- **Auth:** `POST /auth/register` · `POST /auth/login` · `POST /auth/logout` · `GET /auth/me`
- **Public:** `GET /public/problems`
- **Problems (Authenticated):** `GET /problems` · `GET /problems/{caseId}` · `GET /problems/similar` · `GET /problems/{caseId}/project` · `GET /photos/{name}` · `POST /problems` *(Citizen, multipart)* · `POST /problems/{caseId}/feedback` *(Author, Solved)*
- **Notifications:** `GET /notifications` · `GET /notifications/unread-count` · `POST /notifications/{id}/read` · `POST /notifications/read-all`
- **Admin:** `GET /admin/stats` · `GET /admin/universities` · `GET /admin/accounts/pending` · `POST /admin/accounts/{id}/approve|reject` · `POST /admin/problems/{caseId}/validate|reject|assign` · `POST /admin/problems/{caseId}/proposal/approve|request-changes` · `POST /admin/problems/{caseId}/complete|return`
- **University:** `GET /university/assignments` · `POST /university/problems/{caseId}/accept|decline|proposal|request-completion` · `POST /university/problems/{caseId}/milestones/{id}/complete` · `POST /university/problems/{caseId}/pledges/{id}/accept|decline`
- **Industry:** `GET /industry/proposals` · `GET /industry/pledges` · `POST /industry/problems/{caseId}/pledges` · `POST /industry/problems/{caseId}/pledges/{id}/withdraw`

*(Full request/response details are in [backend/docs/API.md](backend/docs/API.md).)*

---

## 8. Running Locally, Testing & Deployment

### Environment Variables (Never commit `.env` or real secrets)
Copy `backend/.env.example` to `backend/.env` and provide your own values:

| Variable | Description |
|---|---|
| `DB_URL` | JDBC URL, e.g. `jdbc:mysql://localhost:3306/societal_portal` |
| `DB_USERNAME` / `DB_PASSWORD` | Database user credentials |
| `JWT_SECRET` | Random secret string (**32+ characters**) |
| `COOKIE_SECURE` | `false` for local HTTP, `true` in HTTPS production |
| `DEMO_DATA` | `true` for local/demo seeding (empty DB only); `false` for real production |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Optional one-time bootstrap for first admin (12+ chars) when `DEMO_DATA=false` |
| `FRONTEND_DIR` | Optional path to built `dist/` when serving UI from Spring Boot |
| `SERVER_FORWARD_HEADERS_STRATEGY` | Set `native` behind reverse proxies (e.g. Render/Caddy) |

### Local Run & Test Commands

```bash
# Backend (port 8080)
cd backend
mvn spring-boot:run
mvn test                 # Runs 74 tests on in-memory H2 (MySQL mode)

# Frontend (port 5173, proxies /api to 127.0.0.1:8080)
cd frontend
npm ci
npm run dev
npm test                 # Runs 115 Vitest unit & component tests
npm run lint             # oxlint check
npm run build            # Production Vite bundle -> dist/
```

### Cloud Deployment Notes
- **Backend (Render Docker):** Set Root Directory to `backend`, configure env vars above, and if using a shared free MySQL instance with low connection limits (e.g., 5 connections), set `SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE=4` and `SPRING_DATASOURCE_HIKARI_MINIMUM_IDLE=1`.
- **Frontend (Vercel):** Set Root Directory to `frontend`. `frontend/vercel.json` proxies `/api/*` to the Render backend so cookies remain same-origin, and routes all other paths to `/index.html`.
- **Further Reading:** See [frontend/docs/ARCHITECTURE.md](frontend/docs/ARCHITECTURE.md), [frontend/docs/DEPLOYMENT.md](frontend/docs/DEPLOYMENT.md), [frontend/docs/DEMO.md](frontend/docs/DEMO.md), and [frontend/docs/VIVA.md](frontend/docs/VIVA.md).

---

## 9. Known Limitations & Future Improvements
- **Ephemeral Photo Storage on Free Hosting:** Uploaded images are stored on local disk (`UPLOAD_DIR`); free container platforms reset disk on redeploy (use S3/object storage for persistent production uploads).
- **Email & Password Reset:** Registration emails are not verified and password reset is not implemented (requires SMTP/email provider).
- **Server Pagination & Distributed Rate Limit:** `GET /api/problems` returns all visible rows and `LoginThrottle` is in-memory per instance (use Spring Data `Pageable` + Redis for large scale).

---

**Developer:** Satyam Kumar · [LinkedIn](https://www.linkedin.com/in/satyamkr7654) · [GitHub](https://github.com/satyamkr7654)
