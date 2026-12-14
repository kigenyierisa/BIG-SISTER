# Big Sister

Big Sister is a digital support platform designed to help teenage girls access health information, counselling and support resources, learning opportunities, and emergency contacts in one place.

## What the platform offers

### Personal dashboard

After signing in, a member can use a dashboard that brings together the platform's support and learning areas.

### Health and wellbeing

- Explore health topics and educational resources.
- Record period days, symptoms, and cycle preferences in a personal health tracker.
- Find emergency contacts.
- Ask questions through the health-chat experience.

### Support and counselling

- Submit and review support requests.
- Browse counsellors and request or manage a session.
- Choose whether a counselling request should be anonymous.

### Learning

- Browse published skills courses and learning topics.
- Track progress through courses.

### Administration

Administrators have tools for managing published content, courses, topics, users, app appearance, and activity records.

## How the system is organized

Big Sister is composed of a browser application, an API, and a relational database:

1. **Frontend** — The React application presents the member and admin experiences and sends API requests.
2. **Backend** — The Express API handles account operations, protected member data, support workflows, content, and administration.
3. **Database** — MariaDB/MySQL stores accounts and application records. The API uses `mysql2` to read and update that data.

Authentication uses email/password accounts, bcrypt password hashing, and signed JSON Web Tokens (JWTs) for protected API requests. The backend also provides an optional Anthropic API endpoint for health-chat responses.

## Technology

- React 19 and Vite
- Node.js and Express
- MariaDB/MySQL through `mysql2`
- JWT and bcrypt-based authentication
- Optional Anthropic Messages API integration

## Project structure

```text
BIG-SISTER/
├── BIG-SISTER-FRONTEND/   # React user interface
└── BIG-SISTER-BACKEND/    # Express API and database connection
```

Big Sister is intended to make supportive, practical information and services easier to find. It is not a substitute for professional medical care or emergency services.
