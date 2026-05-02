# 🚀 Sports Tournament Management System

A full-stack MERN web application for managing sports tournaments, teams, matches, and real-time leaderboards.

---

## 🎯 Core Idea
A centralized platform where organizers manage tournaments, teams register, matches are scheduled, scores are updated, and rankings are generated automatically.

---

## ⭐ Features

### 🔐 Authentication
- User registration and login
- JWT-based authentication
- Role-based access (Admin, User)

### 🏆 Tournament Management
- Create, update, delete tournaments
- Support multiple sports
- Track tournament status

### 👥 Team Management
- Register teams
- Add player details
- Manage team information

### 📅 Match Scheduling
- Create and manage fixtures
- Assign teams to matches
- Track match status

### 📊 Score Tracking
- Enter match scores
- Update results
- Declare winners

### 🥇 Leaderboard
- Auto-calculated rankings
- Points system
- Real-time updates

### 🛠 Admin Panel
- Full control over tournaments, teams, matches, and scores

### 📱 Responsive UI
- Built using React and Tailwind CSS
- Mobile-friendly design

---

## 🧰 Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (authentication)
- bcryptjs (password hashing)

### Frontend
- React (with Vite)
- Tailwind CSS
- Radix UI
- React Query
- Wouter (routing)

---

## ⚙️ Getting Started

### Prerequisites
- Node.js (v16+)
- MongoDB (local or Atlas)
- npm or yarn

---

## 🔧 Backend Setup

```bash
cd backend
npm install

Create a .env file:

PORT=5000
MONGODB_URI=mongodb://localhost:27017/sports-tournament
JWT_SECRET=your-secret-key

Run backend:
npm run dev

🎨 Frontend Setup
cd frontend
npm install
npm run dev


🌐 Access

Frontend: http://localhost:5173

Backend: http://localhost:5000

🔌 API Endpoints
Authentication
POST /api/auth/register
POST /api/auth/login

Tournaments
GET /api/tournaments
POST /api/tournaments
GET /api/tournaments/:id

Teams
GET /api/teams
POST /api/teams
GET /api/teams/:id

Matches
GET /api/matches
POST /api/matches
PUT /api/matches/:id

Leaderboard
GET /api/leaderboard/:tournamentId

🗂 Project Structure
sports-tournament/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md

🚧 Development Roadmap
Authentication
Tournament CRUD
Team CRUD
Match scheduling
Score update
Leaderboard logic

🔥 Highlights
Full-stack MERN project
Real-world use case
Role-based access
Automated leaderboard

Clean modern UI
🚀 Future Enhancements
Live score updates
Notifications
AI prediction
Mobile app
Analytics dashboard

📄 License
MIT License
