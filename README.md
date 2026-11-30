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
3. Run npm install
4. Run npm run install:client
5. Run npm run seed
6. Run npm run dev

Frontend http://localhost:5173, API http://localhost:5000/api

Demo accounts (password: GreenCampus@123):
- admin@greencampus.test (coordinator)
- student@greencampus.test (student)
- rep@greencampus.test (representative)

For production, deploy the API and frontend separately, set VITE_API_URL to the API base ending /api, configure CLIENT_URL, use a managed MongoDB and persistent object storage, and replace demo credentials/secrets. Local Multer uploads are for development only.