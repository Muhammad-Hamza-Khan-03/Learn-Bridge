# Learn-Bridge: MERN tutoring platform with booking, real-time chat and video sessions

Learn-Bridge is a web app where students find tutors, enrol in courses, book sessions, chat in real time and join video calls. It is built on the MERN stack: a Node.js and Express 5 REST API with MongoDB (Mongoose), JWT authentication with role-based access for students, tutors and admins, Socket.IO for live messaging, and a React 19 frontend with Redux Toolkit, Tailwind CSS and the 100ms video SDK. It is a collaborative prototype that runs locally; it is not deployed.

**Topics:** MERN stack · MongoDB · Mongoose · Express.js · Node.js · React · Redux Toolkit · REST API · JWT authentication · role-based access control · Socket.IO · WebSockets · real-time chat · video calling · Tailwind CSS · Vite · edtech

## What it does

| Role | Can do |
|---|---|
| Student | Search tutors, browse and enrol in courses, request sessions, chat with tutors, join video sessions, review completed sessions |
| Tutor | Create and edit courses, set availability, accept or reject session requests, add meeting links, chat with students |
| Admin | View platform stats, manage users, sessions and courses |

- Sessions move through `pending → accepted | rejected → completed | cancelled`.
- Chat messages are stored in MongoDB and pushed live over Socket.IO, with read receipts, unread counts and online status.
- Video sessions open a 100ms room from the session page.

## Architecture

```mermaid
flowchart LR
  subgraph Browser["React 19 + Vite (port 5173)"]
    pages["Student, tutor and admin pages<br/>React Router"]
    store["Redux Toolkit slices<br/>auth, courses, sessions, chat"]
    video["100ms React SDK<br/>video room"]
  end
  subgraph API["Node.js + Express 5 (port 5000)"]
    rest["REST routes /api/*"]
    auth["JWT middleware<br/>protect + authorize(role)"]
    ws["Socket.IO server<br/>JWT on handshake"]
  end
  db[("MongoDB<br/>Mongoose models")]
  hms[("100ms cloud")]
  pages --> store
  store -->|"HTTP + JWT (header or httpOnly cookie)"| auth --> rest --> db
  store <-->|"privateMessage, newMessage,<br/>markAsRead, userOnline"| ws --> db
  video <--> hms
```

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, React Router 7, Redux Toolkit, Tailwind CSS 3, Vite 6, socket.io-client, @100mslive/react-sdk |
| Backend | Node.js, Express 5, Mongoose 8, Socket.IO 4, jsonwebtoken, bcryptjs, cookie-parser |
| Database | MongoDB |
| Media | Cloudinary SDK (installed), 100ms (video) |

## API overview

All routes are under `/api`. 🔒 needs a JWT; the role in brackets is enforced by `authorize()`.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/signup`, `POST /auth/signin`, 🔒 `POST /auth/me`, `POST /auth/logout`, `PUT /auth/updatepassword`, `PUT /auth/updatedetails` |
| Users | `GET /users/tutors/search`, `GET /users/tutors/:id`, 🔒 `PUT /users/profile`, 🔒 `PUT /users/tutors/availability` (tutor) |
| Courses | `GET /courses`, `GET /courses/:id`, 🔒 `POST /courses` (tutor), 🔒 `PUT/DELETE /courses/:id` (tutor, admin), 🔒 `PUT /courses/:id/enroll` and `/unenroll` (student) |
| Sessions 🔒 | `POST /sessions`, `GET /sessions`, `/upcoming`, `/history`, `/:id`, `PUT /sessions/:id` and `/:id/meeting-link` (tutor, admin) |
| Messages 🔒 | conversations, unread count, history per user or session, send, mark read, clear |
| Reviews 🔒 | create, edit and delete (student), list by tutor, check if a session is reviewed |
| Admin 🔒 (admin) | `/admin/users`, `/admin/sessions`, `/admin/stats` |

## Run it locally

Needs Node.js 18+ and a MongoDB connection string.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/Learn-Bridge.git
cd Learn-Bridge/backend
npm install
npm install cors            # used in server.js but missing from package.json
printf "PORT=5000\nMONGO_URI=mongodb://localhost:27017/learnbridge\nJWT_SECRET=change-me\n" > .env
npm run dev                 # API on http://localhost:5000
```

```bash
cd ../learn_bridge_frontend
npm install
npm run dev                 # app on http://localhost:5173
```

The frontend calls `http://localhost:5000` directly; the API only accepts requests from `http://localhost:5173` (CORS).

## Known issues

- `cors` is imported by the server but not listed in `backend/package.json`.
- The video page reads `import.meta.env.TUTOR_ROOM_ID`. Vite only exposes variables that start with `VITE_`, so it always falls back to hard-coded room codes. Rename to `VITE_TUTOR_ROOM_ID` and `VITE_STUDENT_ROOM_ID` to configure it.
- API and socket URLs are hard-coded to `localhost:5000` in several frontend files instead of one config value.
- The admin "add user" form posts to `/api/auth/register`, but the route is `/api/auth/signup`.
- No automated tests.

## Project layout

```
backend/
  server.js            Express app, CORS, routes, Socket.IO
  routes/              auth, users, courses, sessions, messages, reviews, admin
  controllers/         route handlers
  models/              User, Student, Tutor, Admin, Course, Session, Message, Review
  middlewares/         JWT protect + role authorize
  socket/socket.js     authenticated real-time chat
learn_bridge_frontend/
  src/pages/           student, tutor, admin, auth, chat and video pages
  src/redux/slices/    auth, user, course, session, chat, admin state
  src/components/      layouts, cards, calendar, sidebar, toasts
```

## Team and my role

A collaborative project. I worked on backend API routes, the Mongoose data models, and parts of the React booking and dashboard screens.

## What this project shows

- Designing a REST API with role-based authorization for three user types.
- Real-time features with Socket.IO, including authenticated connections and read receipts.
- Modelling bookings, enrolments and reviews in MongoDB.
- Managing app state with Redux Toolkit in a multi-role React app.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
