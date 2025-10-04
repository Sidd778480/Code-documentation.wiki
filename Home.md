# BREW

Welcome to BREW, a full-stack MERN (MongoDB, Express.js, React.js, Node.js) web app for coffee enthusiasts.  
Users can log in, explore coffee items with price tags, and learn more about the brand on the About page.

---

## Features
- User login and logout system  
- Coffee menu with prices  
- About section for brand information  
- Responsive React (Vite) frontend  
- RESTful Express API backend  

---

## Tech Stack
| Layer | Technology |
|-------|-------------|
| Frontend | React.js (Vite) |
| Backend | Node.js + Express.js |
| Database | MongoDB |
| Version Control | Git + GitHub |
| Styling | CSS / TailwindCSS |

---

## Documentation
- [[Setup Guide]]
- [[Frontend]]
- [[Backend]]
- [[API Reference]]
- [[Future Plan]]

# Setup Guide

This guide explains how to install and run BREW locally.

---

## Prerequisites
- Node.js (v16+)
- MongoDB (local or cloud)
- npm or yarn

---

## Installation Steps

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/brew.git
   cd brew
   ```

2. Install backend dependencies
   ```bash
   cd backend
   npm install
   ```

3. Install frontend dependencies
   ```bash
   cd ../frontend
   npm install
   ```

4. Create environment variables  
   Create a `.env` file inside `/backend`:
   ```
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   ```

5. Run the app
   ```bash
   # Backend
   npm start

   # Frontend
   npm run dev
   ```

6. Visit:
   - Frontend → http://localhost:5173  
   - Backend → http://localhost:5000

---

Next: [[Frontend]]

# Frontend (React + Vite)

The frontend of BREW is built using React.js with Vite for fast development and optimized builds.

---

## Structure
```
frontend/
│
├── index.html
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── components/
│   │   ├── LoginForm.jsx
│   │   ├── LogoutButton.jsx
│   │   ├── CoffeeList.jsx
│   │   └── About.jsx
│   ├── assets/
│   └── styles/
└── package.json
```

---

## Key Components
- LoginForm.jsx – handles user authentication input  
- LogoutButton.jsx – clears user session  
- CoffeeList.jsx – displays coffee names and prices  
- About.jsx – shows the site’s story and mission  

---

## Technologies
- React.js (Vite)
- Fetch API or Axios for backend communication
- CSS or TailwindCSS for styling

---

Next: [[Backend]]

# Backend (Express + MongoDB)

The backend of BREW is built using Node.js and Express.js, with MongoDB as the database.

---

## Structure
```
backend/
│
├── server.js
├── routes/
│   ├── auth.js
│   └── coffee.js
├── models/
│   ├── User.js
│   └── Coffee.js
└── config/
    └── db.js
```

---

## Core Files
- server.js – main entry point for the Express server  
- auth.js – handles login/logout requests  
- coffee.js – fetches coffee data  
- db.js – connects to MongoDB  

---

## Database Models
### User.js
```js
{
  name: String,
  email: String,
  password: String
}
```

### Coffee.js
```js
{
  name: String,
  price: Number
}
```

---

Next: [[API Reference]]

# API Reference

This section lists all available RESTful API endpoints in BREW.

---

## Authentication

### POST /api/auth/login
Logs in the user and returns a JWT token.  
**Request:**
```json
{ "email": "user@example.com", "password": "******" }
```
**Response:**
```json
{ "message": "Login successful", "token": "jwt_token_here" }
```

### POST /api/auth/logout
Logs out the user (token invalidated client-side).  
**Response:**
```json
{ "message": "User logged out successfully" }
```

---

## Coffee

### GET /api/coffee
Fetches all coffee items with prices.  
**Response:**
```json
[
  { "name": "Espresso", "price": 3.5 },
  { "name": "Cappuccino", "price": 4.0 }
]
```

---

## About

### GET /api/about
Returns brand information and description.  
**Response:**
```json
{
  "title": "About BREW",
  "content": "We serve ethically sourced coffee with love."
}
```

---

Next: [[Future Plan]]

# Future Plan

Here are some improvements planned for BREW.

---

## Upcoming Features
- Coffee search and filter options  
- Cart and checkout system  
- Admin dashboard for product management  
- Payment gateway integration  

---

## Deployment Plan
| Component | Platform |
|------------|-----------|
| Frontend | Vercel / Netlify |
| Backend | Render / Railway |
| Database | MongoDB Atlas |

---

Return to: [[Home]]


