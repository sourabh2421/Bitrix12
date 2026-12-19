# Bitrix12

A full-stack task checklist app — sign up, log in, and manage your own tasks in a dashboard, with tasks stored in MongoDB.

## Features

- Landing page with hero, signup, FAQ and footer sections
- Email/password registration and login with JWT authentication (bcrypt hashing)
- Authenticated task dashboard: create, update, toggle and delete tasks
- Dark mode toggle, persisted in localStorage

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS
- **Backend:** Node.js, Express, MongoDB with Mongoose, JWT, bcryptjs

## Getting Started

```bash
git clone https://github.com/sourabh2421/Bitrix12.git
cd Bitrix12/server
npm install
```

Create `server/.env` with your own values (never commit real secrets):

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_here
```

```bash
npm start
cd ..
npm install
npm run dev
```
