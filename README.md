# Mini User Authentication System

Simple Express + MongoDB backend for user registration and login with password hashing.

## Setup
1) Install dependencies: `npm install`
2) Copy `env.example` to `.env` and set `MONGODB_URI` + `PORT` if desired.
3) Start dev server: `npm run dev` (uses nodemon) or production: `npm start`.

## API
- `GET /health` → service status
- `POST /api/auth/register` → body `{ name, email, password }`
- `POST /api/auth/login` → body `{ email, password }`

Responses include basic user info; passwords are hashed with bcrypt.

