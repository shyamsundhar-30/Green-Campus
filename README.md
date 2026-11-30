# GreenCampus 🌱
YRC environmental activities and volunteering platform.

## Stack
React + Vite, Express, MongoDB, JWT, bcrypt, Multer.

## Features
- Student, coordinator and department representative accounts
- Student registration/login and protected API routes
- Campaign creation, discovery, joining and approval
- Activity evidence submissions with photo upload
- Coordinator verification with points and volunteer hours
- Environmental impact dashboard, leaderboard and CSV reports
- Eco challenges and volunteer directory
- Responsive dashboard

## Local setup
1. Install Node.js 18+ and MongoDB.
2. Copy .env.example to .env; set MONGO_URI and a strong JWT_SECRET.
3. Run `npm run install:all` to install root, server and frontend dependencies.
4. Run `npm run seed` to create demo accounts and sample activities.
5. Run `npm run dev`.

Frontend http://localhost:5173, API http://localhost:5000/api

## Demo accounts
Password for all: `GreenCampus@123`
- `admin@greencampus.test` — coordinator
- `student@greencampus.test` — student
- `rep@greencampus.test` — representative

## Deployment
Deploy the API and frontend separately. Configure `MONGO_URI`, a strong `JWT_SECRET`, and `CLIENT_URL` on the API host. Set `VITE_API_URL` on the frontend build to the deployed API base ending in `/api` (for example, `https://your-api-service.onrender.com/api`). A separate frontend host such as Vercel cannot reach the backend using `localhost`; `localhost` refers to the visitor's own computer. The frontend now defaults to `/api` in production only for same-domain/reverse-proxy deployments. Create `client/.env` from `client/.env.example` before a local production build, or configure `VITE_API_URL` in your frontend host's environment variables and redeploy. Use managed MongoDB and persistent object storage for uploaded images. Replace demo credentials/secrets before public deployment. Local Multer uploads are for development only.
