# ClinicOS — Therapy Operations Platform

> **Browser preview:** [Standalone ClinicOS preview](https://alishah1029384756.github.io/AliShah1029384756/demos/clinicos/) — sample-data demonstration only; it is not connected to this repository's backend or MongoDB.

ClinicOS is a healthcare-style workflow application focused on therapy operations: therapist profiles, session scheduling and attendance, treatment plans, goals and progress. It is an academic/software-engineering project, **not a clinically validated system, medical device, or production patient-record platform**.

- **Repository maintainer:** [Syed Muhammad Ali Naqvi](https://github.com/AliShah1029384756)
- **Domain:** Healthcare software / therapy operations
- **Case study:** [ClinicOS](https://alishah1029384756.github.io/AliShah1029384756/projects/clinicos.html)
- **Related projects:** AutiSmart and SchoolIEP share a broad healthcare/education problem space but remain separate products.

## Current implementation status

The repository contains a real Express/Mongoose backend foundation and a React/Vite interface. However, the current frontend has been recovered as a minimal shell with several placeholder screens. The old completion report's “100% complete / production ready” wording is not supported by the current source tree and should not be used as a project claim.

### Backend capabilities present in source

- Express API bootstrap and /health endpoint.
- MongoDB connection at server startup using Mongoose.
- Mongoose models for sessions, therapist profiles and treatment plans.
- JWT verification and role-check middleware; JWT signing helper is exported.
- Session list/date/therapist filters, create/read/update/delete, attendance and status updates.
- Treatment-plan list/create/read/update/delete, status/progress updates and goal addition.
- Therapist profile list/create/read/update/delete, availability update and basic statistics.
- CORS origin configurable through CORS_ORIGIN; JSON body limit set to 2 MB.

### Frontend actually present

- React 18 + Vite + React Router.
- Login form currently creates a hard-coded local demo therapist identity; it does not call a backend login endpoint.
- Protected-route checks operate on this local React context state, not a verified backend session.
- Therapist dashboard links to session, treatment-plan and caregiver screens.
- Session list and session details display hard-coded placeholder content.
- Session scheduling and treatment-plan forms are present, but their Save buttons have no submit/API behavior.
- Admin dashboard shows fixed sample counts.
- Caregiver portal is a static placeholder.
- Calendar, goal tracker, patient card, notes, toast and error-boundary components are present; some show static/demo content.
- The current frontend does not include a shared API client or demonstrated backend integration.

## Technology inventory

| Layer | Confirmed technology | Evidence |
|---|---|---|
| Runtime | Node.js; exact runtime version not pinned | Backend server |
| Backend | Express ^4.19.2 | backend/package.json |
| Database / ODM | MongoDB + Mongoose ^8.5.1 | server connection, three model files |
| Authentication | jsonwebtoken ^9.0.2 | auth middleware |
| Password utility | bcryptjs ^2.4.3 declared | backend manifest; no login/signup route or password model found |
| Middleware | cors ^2.8.5; dotenv ^16.4.5 | app/server |
| Backend dev tool | nodemon ^3.1.4 | backend manifest |
| Frontend | React ^18.2.0; React DOM ^18.2.0 | frontend manifest |
| Routing | react-router-dom ^6.24.1 | App.jsx |
| Build/dev | Vite ^5.3.4; @vitejs/plugin-react ^4.3.1 | frontend manifest |
| Styling | CSS3 and CSS custom properties | global stylesheet |
| Storage | MongoDB models exist for three backend entities; browser auth context is in-memory | source review |
| Hosting | GitHub Pages preview only; it is sample data | preview page description |
| Tests | No test scripts or test framework declared | both package manifests |

Dependency declarations do not prove a feature is integrated. In particular, bcryptjs is declared but the inspected backend has no login/signup route that uses it.

## Architecture

    React 18 + Vite + React Router
      ├── AuthContext (local demo identity)
      ├── ProtectedRoute (client-side route gate)
      └── Dashboard / session / plan / caregiver screens
                    │
                    │ API integration not wired in current frontend
                    ▼
    Express 4 API
      ├── Session routes ─────── Session model
      ├── Treatment-plan routes ─ TreatmentPlan model
      └── Therapist routes ───── TherapistProfile model
                    │
                    ▼
                 MongoDB

The backend and frontend are separate applications. The backend exposes API routes, but current UI components do not demonstrate requests to those endpoints.

## Backend API reference

Base URL in local development: http://localhost:5000/api

All listed routes use Authorization: Bearer <token> unless otherwise noted. The repository currently has no login/signup route to issue a token; signToken(user) exists only as an exported middleware helper. A token issuer/user-account workflow must be implemented or supplied before normal authenticated use.

### Sessions

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /sessions | List sessions; optional status, therapistId filters. Therapist users are scoped to their own profile. |
| GET | /sessions/therapist/:therapistId | List sessions for a therapist; therapist role is restricted to self. |
| GET | /sessions/date/:date | List sessions on a date. |
| POST | /sessions | Create session; admin or therapist. |
| GET | /sessions/:id | Read one session subject to role/ownership check. |
| PUT | /sessions/:id | Update session subject to role/ownership check. |
| PATCH | /sessions/:id/attendance | Update attendance. |
| PATCH | /sessions/:id/status | Update status. |
| DELETE | /sessions/:id | Delete session; admin only. |

### Treatment plans

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /treatment-plans | List plans; non-admin users are scoped by token user ID. |
| GET | /treatment-plans/therapist/:therapistId | List plans for therapist; non-admin restricted to own token ID. |
| POST | /treatment-plans | Create plan; admin or therapist. |
| GET | /treatment-plans/:id | Read plan subject to ownership check. |
| PUT | /treatment-plans/:id | Update plan subject to ownership check. |
| PATCH | /treatment-plans/:id/progress | Update plan fields via request body. |
| PATCH | /treatment-plans/:id/status | Update status. |
| POST | /treatment-plans/:id/goals | Append a goal. |
| DELETE | /treatment-plans/:id | Delete plan; admin only. |

### Therapists

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /therapists | List therapist profiles. |
| POST | /therapists | Create profile; admin only. |
| GET | /therapists/:id | Read profile. |
| PUT | /therapists/:id | Update profile. |
| PATCH | /therapists/:id/availability | Update availability. |
| GET | /therapists/:id/stats | Count total/completed sessions and active plans. |
| DELETE | /therapists/:id | Delete profile; admin only. |
| GET | /health | Public service health response, outside /api. |

## Data models

- **Session:** patientName, therapistId, sessionDate, durationMinutes, sessionType, status, attendance, notes, timestamps. Indexed by therapistId and sessionDate.
- **TherapistProfile:** fullName, unique lowercase email, specialization, licenseNumber, yearsOfExperience, availability, role, isActive, timestamps.
- **TreatmentPlan:** patientName, therapistId, diagnosis, goals (title, description, targetDate, status, progressPercentage), interventions, status, timestamps. Indexed by therapistId and createdAt.

These models do not establish a complete patient-record/medical-history database; no patient model was found in the inspected backend tree.

## Security and integration findings

1. **No backend login/signup route:** the frontend's demo login does not authenticate against the API. The backend contains JWT verification/signing utilities but no token-issuing route.
2. **Client-side demo identity:** AuthContext initializes a hard-coded therapist identity; ProtectedRoute is not a substitute for backend authorization.
3. **Authorization review required:** therapist-profile GET/PUT/availability/stats routes accept any authenticated user and do not consistently enforce ownership/admin roles.
4. **Role and identifier consistency:** session routes resolve therapist profile by email and compare profile _id; treatment-plan routes compare therapistId with token user.id. Ensure token IDs and stored therapist IDs use one consistent identity model.
5. **Validation:** update routes pass request bodies to Mongoose update methods; add strict field allowlists, schema validators and immutable ownership fields.
6. **Patient privacy:** there is no patient model or demonstrated caregiver-to-patient authorization mapping. Do not use real patient/child data.
7. **bcryptjs:** package is declared, but no password authentication implementation was found in the current route tree.
8. **CORS:** configurable origin is a positive control; configure an explicit production origin and review credential policy.
9. **Error handling:** generic Express error handler returns err.message; ensure production responses do not leak internals.
10. **No automated tests, lint scripts, CI workflow or production backend deployment evidence** were found in the inspected files.

## Local setup

Prerequisites: Node.js and npm, plus a running MongoDB instance.

Backend:
    cd backend
    npm install

Copy backend/.env.example to backend/.env and configure PORT, NODE_ENV, MONGODB_URI, JWT_SECRET (32+ random characters) and CORS_ORIGIN.

    npm run dev
    # or
    npm start

The API listens on port 5000 by default. /health can be used for a basic process health check.

Frontend (in a second terminal):
    cd frontend
    npm install

Set VITE_API_URL=http://localhost:5000/api in frontend/.env, then run:

    npm run dev
    npm run build

The Vite development server defaults to http://localhost:5173. A successful frontend build has not been executed as part of this documentation pass.

## Verification status

- Source inspected: backend bootstrap/server, manifests, environment templates, auth middleware, all three route modules, all three Mongoose models, frontend app/router/context and principal screens/components.
- Source documentation updated; application source intentionally unchanged.
- No runtime API, database, authentication, security, browser, responsive/mobile or accessibility tests executed.
- No test scripts or test framework declared in either package manifest.
- The old completion report and roadmap contain aspirational/obsolete claims (including 100% complete, production-ready, 25+ endpoints and 18 components) that should not be repeated as verified facts.

## Provisional project assessment

- **Domain relevance:** Strong healthcare/therapy operations concept.
- **Technical foundation:** Intermediate full-stack structure — separate React frontend, Express API, MongoDB/Mongoose models, JWT middleware and role checks.
- **Implemented completeness:** Low-to-moderate in the current checkout; backend CRUD foundation exists, but frontend workflows and authentication integration are incomplete.
- **Security maturity:** Not production-ready; authorization and identity design require review.
- **Testing maturity:** Unverified / no automated suite.
- **Portfolio role:** Useful supporting healthcare full-stack case study; do not claim a complete production clinic system.
- **Numeric ranking:** Deferred until runtime, integration, security and attribution evidence are validated.

## Recommended next improvements

1. Implement real user/account model and login/signup/token issuance; remove demo-only frontend authentication.
2. Wire frontend API client and forms to backend; implement loading, error and empty states.
3. Enforce consistent therapist/user IDs and role/ownership rules across every route.
4. Add patient/caregiver relationships only with privacy-by-design and synthetic test data.
5. Add request validation, update allowlists, secure logging and production CORS settings.
6. Add backend integration tests and frontend tests; run build and mobile/accessibility QA.
7. Replace stale completion/roadmap statements with milestone-based, evidence-backed status.

## Scope and disclaimer

ClinicOS is an academic/software-engineering project demonstrating healthcare-style workflow modelling. It is not clinically validated, not a medical device, and not evidence of clinical certification or production healthcare deployment.


## Security note — 24 December 2026

A previously published completion report contained a database URI and demo account details. Those values have been removed from the current report. If the URI was ever valid, rotate/revoke its database credential; older Git commits may still contain it. The current backend reads `MONGODB_URI` from the environment. The repository does not currently provide a verified demo login or production authentication system. Do not use real patient/child data or production clinical workflows.
