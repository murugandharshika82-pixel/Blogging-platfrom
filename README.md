# ðŸ“ IBM-NJ Blogging Platform

## ðŸš€ Overview
A **MERN-stack blogging platform** that allows users to create, read, update, and delete blog posts with advanced features like **JWT authentication**, **nested comments**, **search and tag filters**, and a **follow/unfollow system**.

---

## âš™ï¸ Features
- ðŸ” User authentication (JWT)
- âœï¸ Create, edit, delete blogs
- ðŸ’¬ Nested comments and replies
- ðŸ”Ž Search and tag-based filtering
- ðŸ‘¥ Follow/unfollow users
- ðŸ‘¤ Update profile and avatar
- ðŸ§ª Full-stack testing (Jest + Supertest + React Testing Library)

---

## ðŸ§° Requirements
- Node.js v14+  
- MongoDB (local or Atlas)
- npm or yarn package manager

---

## ðŸ—ï¸ Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/IBM-NJ-Blogging-Platform.git
```

### 2. Backend Setup
```bash
cd backend
cp .env.example .env
# Edit .env with MONGO_URI and JWT_SECRET
npm install
npm run dev
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
npm run dev
```

---

## ðŸ§ª Running Tests

### Backend Tests
```bash
cd backend
npm test
```

### Frontend Tests
```bash
cd frontend
npm test
```

---

## ðŸŒ Deployment Guide

### Backend (Render / Railway / Heroku)
- Set environment variables:
  - `MONGO_URI`
  - `JWT_SECRET`
  - `NODE_ENV=production`
- Start command:  
  ```bash
  node server.js
  ```

### Frontend (Vercel / Netlify)
- Add environment variable:
  ```
  VITE_API_URL=https://your-backend-url.com
  ```
- Configure API calls as:
  ```js
  const API = import.meta.env.VITE_API_URL || '';
  axios.get(`${API}/api/...`);
  ```

---

## ðŸ§± Example `.env.production`
```env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/prod_db
JWT_SECRET=supersecret_prod_key
NODE_ENV=production
PORT=5000
```

---

## ðŸ§© Architecture (Overview)

**Frontend:** React + Vite  
**Backend:** Express.js + MongoDB + JWT  
**Testing:** Jest + Supertest + React Testing Library  
**Deployment:** Vercel (frontend) + Render/Railway (backend)

---

## ðŸ§­ Demo Walkthrough

1. **Register / Login** â€“ Create or log into your account.  
2. **Create Post** â€“ Publish a blog with title, content, and tags.  
3. **Feed & Search** â€“ Browse and filter blogs.  
4. **Comments & Likes** â€“ Engage with other usersâ€™ posts.  
5. **Profile Page** â€“ View and update your profile and posts.  
6. **Deployment** â€“ Visit your live app and verify endpoints.

---

## ðŸ’¡ Credits
Developed as part of the **IBM-NJ Full Stack Development Project**.
