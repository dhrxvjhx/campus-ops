# 🏛️ Campus Ops

> **Status: paused.** This project isn't being actively developed.

Campus Ops was meant to be an operations hub for student clubs: memberships with custom roles, task assignment, and volunteer shift scheduling, all in one place.

## What's here

The backend foundation:

- **Fastify 5** API in TypeScript with JWT auth (`@fastify/jwt`) and bcrypt password hashing
- **Prisma + PostgreSQL** schema, with an initial migration, covering:
  - `User`, `Club`, `Membership` and `Role` (custom roles per club)
  - `Task` and `TaskAssignment` (status per assignee)
  - `Shift` and `ShiftAssignment` (date, time, location, and attendance status)

```bash
cd backend
npm install
# set DATABASE_URL in .env
npx prisma migrate dev
```

There's no frontend yet.
