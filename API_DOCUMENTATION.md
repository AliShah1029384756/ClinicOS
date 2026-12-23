# ClinicOS API Reference — Source-aligned

> This document describes routes currently registered in backend/app.js and implemented in the three checked-in route modules. It replaces an older aspirational API specification that listed endpoints not present in source.

## Base URL
Local development: http://localhost:5000/api

All API routes below use a bearer token unless marked public. **Important:** current source has no login/signup route that issues tokens. signToken(user) is an exported helper in the authentication middleware, not a public token-issuing endpoint. The frontend login is demo-only and does not call this backend.

## Authentication
Protected routes expect Authorization: Bearer <token>. JWT verification uses JWT_SECRET; middleware returns an error if it is not configured. Tokens created by the helper expire after seven days. A production account/token issuance flow is not yet implemented in the checked-in routes.

## Sessions

| Method | Endpoint | Access / behavior |
|---|---|---|
| GET | /sessions | Authenticated. Optional status and therapistId; therapist role is scoped to its profile. |
| GET | /sessions/therapist/:therapistId | Authenticated; therapist role can access only own therapist profile. |
| GET | /sessions/date/:date | Authenticated; date range query, therapist scoped to own profile. |
| POST | /sessions | Admin or therapist; creates a session. Therapist ID is taken from profile for therapist role. |
| GET | /sessions/:id | Authenticated; admin or owning therapist. |
| PUT | /sessions/:id | Admin or owning therapist. |
| PATCH | /sessions/:id/attendance | Admin or owning therapist; updates attendance field. |
| PATCH | /sessions/:id/status | Admin or owning therapist; updates status field. |
| DELETE | /sessions/:id | Admin only. |

Session model fields: patientName, therapistId, sessionDate, durationMinutes, sessionType, status, attendance, notes, timestamps.

Allowed session types: individual, group, assessment, consultation. Status: scheduled, in-progress, completed, cancelled. Attendance: pending, present, absent, late.

## Treatment plans

| Method | Endpoint | Access / behavior |
|---|---|---|
| GET | /treatment-plans | Authenticated; non-admin results filtered by token user.id; admin may filter by therapistId. |
| GET | /treatment-plans/therapist/:therapistId | Authenticated; non-admin can request only own token ID. |
| POST | /treatment-plans | Admin or therapist; therapist ID forced from token for non-admin. |
| GET | /treatment-plans/:id | Admin or matching therapistId === user.id. |
| PUT | /treatment-plans/:id | Admin or matching therapist; non-admin cannot change therapistId. |
| PATCH | /treatment-plans/:id/progress | Admin or matching therapist; currently passes request body to update. |
| PATCH | /treatment-plans/:id/status | Admin or matching therapist; updates status. |
| POST | /treatment-plans/:id/goals | Admin or matching therapist; appends a goal. |
| DELETE | /treatment-plans/:id | Admin only. |

Treatment-plan model fields: patientName, therapistId, diagnosis, goals, interventions, status, timestamps. Goal fields: title, description, targetDate, status, progressPercentage.

Plan status: draft, active, completed, archived. Goal status: not-started, in-progress, completed, on-hold.

## Therapists

| Method | Endpoint | Access / behavior |
|---|---|---|
| GET | /therapists | Authenticated; lists therapist profiles. |
| POST | /therapists | Admin only; creates profile. |
| GET | /therapists/:id | Authenticated; reads profile. |
| PUT | /therapists/:id | Authenticated; updates profile (ownership/admin restriction not implemented). |
| PATCH | /therapists/:id/availability | Authenticated; updates availability (ownership/admin restriction not implemented). |
| GET | /therapists/:id/stats | Authenticated; returns totalSessions, completedSessions and activePlans (ownership/admin restriction not implemented). |
| DELETE | /therapists/:id | Admin only. |

Therapist profile fields: fullName, email, specialization, licenseNumber, yearsOfExperience, availability, role, isActive, timestamps.

## Public health endpoint
GET /health returns a basic JSON status response and does not require a token.

## Important implementation limitations
- No auth/login/signup route or user-account model is present in current backend tree.
- Frontend login inserts a local demo therapist; it does not issue or persist a JWT.
- Therapist profile read/update/availability/statistics routes need explicit ownership and role checks.
- Identity mapping differs between session routes (therapist profile lookup by email and profile ID) and treatment-plan routes (token user ID); align these before integration.
- Update endpoints need strict field allowlists and validation.
- No patient model or caregiver-to-patient relationship/authorization mapping is present.
- No automated API test suite or runtime verification is claimed.

## Error handling
The Express app returns { "message": "Route not found" } for unmatched routes. Its error middleware logs the error and returns err.status || 500 with err.message || "Internal server error"; production-safe error shaping should be reviewed.
