# Big Sister

Big Sister is a web application intended to connect teenage girls with health information, counselling and support resources, learning opportunities, and emergency contacts.

The project is split into two independently run applications:

| Folder | Application |
| --- | --- |
| [`BIG-SISTER-FRONTEND/`](./BIG-SISTER-FRONTEND/) | React 19 and Vite browser application |
| [`BIG-SISTER-BACKEND/`](./BIG-SISTER-BACKEND/) | Express API using MariaDB/MySQL through `mysql2` |

For local setup and step-by-step hosting instructions, see [RUNNING_AND_DEPLOYMENT.md](./RUNNING_AND_DEPLOYMENT.md).

## What is included

The frontend includes screens for account registration and sign-in, a dashboard, support requests, counsellor-session booking, health tracking, learning courses, health topics, emergency contacts, and an admin area.

The backend provides Express API routes for authentication, sessions, support requests, user profiles, cycle and symptom logs, courses, topics, emergency contacts, and admin operations. It also has an optional Anthropic-backed chat API route.

## Technology

- **Frontend:** React, Vite, JavaScript, CSS
- **Backend:** Node.js, Express, JWT, bcrypt
- **Database driver:** `mysql2` for MariaDB/MySQL
- **Optional AI API:** Anthropic Messages API

## Important setup and deployment status

This checkout does not include a database schema or migration script. The backend expects tables such as `users`, `sessions`, `support_requests`, `content`, `activity_logs`, `ai_chat_messages`, `cycle_settings`, `period_logs`, `symptom_logs`, `courses`, `course_progress`, `topics`, `emergency_contacts`, `support_staff`, and `app_settings`. Creating an empty database is not enough to make database-backed features work.

There are also unfinished integrations: the frontend requests `/api/dashboard-config`, which is not implemented by this backend, and the health-chat screen currently responds in the browser rather than calling the backend AI route. The dashboard has built-in default cards when its configuration request fails.

**Treat this as a development project, not a production service for real users or sensitive health information.** Before public launch, create and test database migrations, review authentication and administrator provisioning, replace the backend's fallback JWT secret with a strong secret, and review privacy, consent, and data-retention requirements. In particular, the current backend assigns administrator privileges based on an email suffix and its Google-sync route does not verify a Google credential.

## Run and deploy

See [RUNNING_AND_DEPLOYMENT.md](./RUNNING_AND_DEPLOYMENT.md) for:

- Local development with the frontend and backend in separate terminals.
- Database and environment-variable requirements.
- Deploying the static frontend to Vercel.
- Deploying the Node API to Render.
- Free-tier, database, and launch-readiness limitations.
