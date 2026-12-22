# SnapGrid

A full-stack social media web application built with Node.js, Express, MongoDB, Socket.IO, React, Redux Toolkit, and Tailwind CSS.

## Features

- **Authentication:** Register, login, and logout using JWT stored in HTTP-only cookies (`bcryptjs` password hashing).
- **Profiles & Social Graph:** View user profiles, edit profile details and avatar (`multer` + `sharp` + Cloudinary), follow/unfollow users, and browse suggested users.
- **Posts:** Create image posts, view the feed, like/dislike, comment, bookmark, and delete your own posts.
- **Real-Time Messaging & Notifications:** Live chat, online user presence (`getOnlineUsers`), and real-time like notifications (`notification`) powered by Socket.IO.
- **Frontend State & Routing:** React Router with protected routes, Redux Toolkit with `redux-persist`, and Radix UI + Tailwind CSS components.

## Tech Stack

- **Backend:** Express, Mongoose (MongoDB), Socket.IO, JWT, bcryptjs, Multer, Sharp, Cloudinary, cookie-parser, CORS
- **Frontend:** React 18, Vite, React Router 6, Redux Toolkit, Axios, Socket.IO Client, Tailwind CSS, Radix UI, Sonner, Lucide React

## Project Structure

```text
SnapGrid/
├── backend/
│   ├── controllers/   # Request handlers (user, post, message)
│   ├── middlewares/   # JWT auth & multer upload middleware
│   ├── models/        # Mongoose schemas (user, post, comment, conversation, message)
│   ├── routes/        # Express API routes
│   ├── socket/        # Socket.IO server setup
│   ├── utils/         # MongoDB, Cloudinary, and Data URI helpers
│   └── index.js       # Express entry point & static frontend serving
├── frontend/
│   └── src/
│       ├── components/  # Pages, dialogs, and UI primitives
│       ├── hooks/       # Custom data-fetching & realtime hooks
│       ├── redux/       # Redux Toolkit slices and store
│       └── App.jsx      # Router & Socket.IO client setup
├── .env.example
└── package.json
```

## Environment Variables

Copy `.env.example` to `.env` in the project root and fill in your values:

| Variable | Description |
| --- | --- |
| `PORT` | Port for the Express/Socket.IO server (`8000` recommended for local dev to match the frontend Socket.IO URL in `frontend/src/App.jsx`; falls back to `3000`). |
| `MONGO_URI` | MongoDB connection string. |
| `SECRET_KEY` | Secret key used to sign and verify JWT tokens. |
| `URL` | Allowed CORS origin for Express and Socket.IO (e.g., `http://localhost:5173`). |
| `CLOUD_NAME` | Cloudinary cloud name. |
| `API_KEY` | Cloudinary API key. |
| `API_SECRET` | Cloudinary API secret. |

## Getting Started

1. **Install dependencies:**

   ```bash
   npm install
   npm install --prefix frontend
   ```

2. **Configure environment variables:**

   ```bash
   cp .env.example .env
   ```

   Update `.env` with your MongoDB URI, JWT secret, CORS origin, and Cloudinary credentials.

3. **Run in development:**

   ```bash
   # Terminal 1: start the backend (nodemon)
   npm run dev

   # Terminal 2: start the frontend (Vite)
   npm run dev --prefix frontend
   ```

4. **Production build & start:**

   ```bash
   npm run build
   npm start
   ```

   The Express server serves the built frontend from `frontend/dist`.

## API Overview

- **Users (`/api/v1/user`):**
  - `POST /register` — Create a new account
  - `POST /login` — Authenticate and set cookie
  - `GET /logout` — Clear session cookie
  - `GET /:id/profile` — Get user profile *(auth)*
  - `POST /profile/edit` — Update profile & `profilePhoto` *(auth)*
  - `GET /suggested` — Get suggested users *(auth)*
  - `POST /followorunfollow/:id` — Toggle follow status *(auth)*
- **Posts (`/api/v1/post`):** *(all require auth)*
  - `POST /addpost` — Upload a new post (`image`)
  - `GET /all` — Fetch all posts
  - `GET /userpost/all` — Fetch current user's posts
  - `GET /:id/like` | `GET /:id/dislike` — Like or dislike a post
  - `POST /:id/comment` — Add a comment
  - `POST /:id/comment/all` — Fetch comments for a post
  - `DELETE /delete/:id` — Delete a post
  - `GET /:id/bookmark` — Toggle bookmark on a post
- **Messages (`/api/v1/message`):** *(all require auth)*
  - `POST /send/:id` — Send a message to a user
  - `GET /all/:id` — Fetch conversation messages with a user
