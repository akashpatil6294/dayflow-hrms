# Dayflow HR Management System

A web app for managing employee records, attendance, leave and payroll, with separate admin and employee views. Built as a team project for the Odoo Hackathon (2026).

## Features

- Sign in with separate access for admins and employees
- Employee profiles and document upload
- Attendance check-in and check-out
- Leave balances, applications and admin approval
- Salary structures and salary slips
- Notifications and an analytics summary for admins

## Tech stack

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Node.js, Express, WebSockets (`ws`)
- Database: SQLite through `sql.js`
- Login: JSON Web Tokens (JWT), passwords hashed with bcrypt

## Run locally

You need Node.js (tested with version 22).

```bash
git clone https://github.com/akashpatil6294/dayflow-hrms.git
cd dayflow-hrms
npm install
npm run dev
```

Open http://localhost:3000.

## Demo accounts

These are sample accounts for local testing only.

| Role     | Email                  | Password       |
| -------- | ---------------------- | -------------- |
| Admin    | admin@dayflow.internal | Admin@12345    |
| Employee | Use the employee demo buttons on the sign-in page | Employee@12345 |

## Project structure

```text
server.ts        Starts the Express server
server/routes/   API routes (auth, employees, attendance, leave, payroll and more)
server/auth.ts   Token creation and access checks
server/db.ts     Database tables and demo data
src/             React frontend
backend/         Early Python (FastAPI) code, not used by the app
```

## Known limitations

This is a hackathon prototype and is not ready for real employee data.

- Anyone can sign up as an admin.
- The demo data reset route does not require a login.
- The sign-up response includes the email verification token.

## Team contribution

- Ankith G J: backend development and integration
