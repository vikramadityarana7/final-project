# QR Attendance — Spring Boot and React

Academic classroom check-in prototype for creating time-limited session tokens, recording student check-ins and viewing attendance summaries.

## Workflows in the source

- Session and QR token generation for a class or section.
- Student check-in with invalid, expired and repeated-session checks.
- Admin dashboard for session records and aggregate attendance.
- Student login, registration, profile and QR scanner screens.

```mermaid
flowchart TD
    R[React + Vite] -->|REST requests| A[Spring Boot controllers]
    A --> S[Attendance service]
    S --> D[(MongoDB)]
```

**Stack:** Java 21, Spring Boot, Spring Data MongoDB, React, Vite, Tailwind CSS and Axios.

## Local setup

Install Java 21, Node.js compatible with Vite 7, npm and a local test MongoDB instance.

```bash
git clone https://github.com/vikramadityarana7/final-project.git
cd final-project/backend
cp .env.example .env
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. The backend runs at http://127.0.0.1:8080. The optional fictional student seed uses `ATTENDANCE_DEMO_PASSWORD` from the environment.

In another terminal, from the repository root:

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

Open http://localhost:5173. For a local admin walkthrough, use the explicit development-only fictional account described in the frontend example file.

## API routes

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/admin/generate-token | Generate a time-limited session token |
| GET | /api/admin/sessions | List active sessions |
| POST | /api/attendance/check-in | Record a student check-in |
| GET | /api/admin/attendance | Retrieve attendance summaries |

## Source map

- [Attendance service](backend/src/main/java/com/attendance/attendance_system/service/AttendanceService.java)
- [REST controllers](backend/src/main/java/com/attendance/attendance_system/controller/)
- [React pages](frontend/src/pages/)

## Limitations

Local development prototype. The existing API routes permit unauthenticated access and the admin frontend is a demo flow. Server-side authentication, authorization, validated user registration and automated end-to-end tests are required before deployment. Use only fictional records. No production readiness or security assurance is claimed.
