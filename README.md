# 📋 Task Management System

> A full-stack, real-time Task Management System built with React, Node.js, Express, PostgreSQL, Prisma, and Socket.IO.

## FSD Intern Assignment — Requirement Coverage

- Auth: Registration/Login with hashed passwords + JWT
- Authorization: Role-based access (USER/ADMIN); users can only manage tasks they created or are assigned to (admins can manage all)
- CRUD: Users (admin only) + Tasks
- Task assignment: Assign tasks to users
- Documents: Attach up to 3 PDF documents per task (create/update) and view/download them in task details
- Filtering/sorting: Filter by status/priority/due date range; sort by due date/priority/status/title/created date
- Database: PostgreSQL via Prisma ORM
- File storage: Local filesystem (`backend/src/uploads`) with file metadata stored in DB
- API docs: Swagger UI at `/api-docs`
- Tests: Jest + Supertest with coverage thresholds
- Docker: `docker-compose up --build`

---

# 🌐 Deployment

This project can be deployed to your preferred providers. Update this section with your own deployment URLs.

---

# 📸 Screenshots

## 🖥️ Dashboard

![Dashboard](./screenshots/dashboard.png)

## 🔐 Login Page

![Login](./screenshots/login.png)

## ✅ Tasks Page

![Tasks](./screenshots/tasks.png)

## 👥 Users Management

![Users](./screenshots/users.png)

---

# 🚀 Features

## 🔐 Authentication & Authorization

- User Registration & Login
- JWT-based Authentication
- Role-Based Access Control (Admin/User)
- Protected Routes

## ✅ Task Management

- Create Tasks
- Update Tasks
- Delete Tasks
- View Task Details
- Assign Tasks to Users
- Upload & Download PDF Documents (up to 3 per task)
- Upload documents when creating or updating a task

## ⚡ Advanced Features

- Real-Time Updates using Socket.IO
- Search Tasks
- Filter Tasks
- Sort Tasks
- Due date range filter
- Pagination
- Responsive UI
- Toast Notifications
- Loading States

## 👥 User Management (Admin Only)

- Create User
- Update User
- Delete User
- User Pagination
- User search + sorting

## 🛠️ Backend Features

- Prisma ORM
- PostgreSQL Database
- REST API Architecture
- API Validation Middleware
- Error Handling Middleware
- Automated Testing using Jest & Supertest

## 🐳 DevOps

- Docker Support
- Docker Compose Setup
- Optional cloud deployment (not required for local run)

---

# 🧰 Tech Stack

| Layer    | Technologies                                                                    |
| -------- | ------------------------------------------------------------------------------- |
| Frontend | React, React Router DOM, Tailwind CSS, Axios, React Hot Toast, Socket.IO Client |
| Backend  | Node.js, Express.js, Prisma ORM, PostgreSQL, JWT, Multer, Socket.IO             |
| Testing  | Jest, Supertest                                                                 |
| DevOps   | Docker, Docker Compose, Render, Vercel, Neon PostgreSQL                         |

---

# 📁 Project Structure

```bash
task-management-app/
│
├── frontend/              # React frontend application
├── backend/               # Node.js + Express backend API
├── screenshots/           # Project screenshots
├── docker-compose.yml
└── README.md
```

---

# 🏗️ Architecture & Design Decisions

## Frontend

- Built using React with component-based architecture.
- Axios used for API communication.
- Socket.IO Client used for real-time updates.
- Tailwind CSS used for responsive UI design.

## Backend

- RESTful API architecture using Express.js.
- Prisma ORM used for database operations.
- JWT authentication implemented for secure access.
- Middleware-based validation and authorization.
- Socket.IO implemented for real-time task updates.

## Database

- PostgreSQL used as the relational database.
- Prisma schema used for database modeling and migrations.

## Deployment

Optional: deploy to any provider of your choice.

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone <your-repo-url>

cd task-management-app
```

---

# 🔧 Backend Setup

```bash
cd backend

npm install
```

Create `.env` file inside `/backend`:

```env
PORT=5000

DATABASE_URL="postgresql://postgres:postgres@localhost:5432/task_management_db?schema=public"

JWT_SECRET=task_management_secret_key
```

Run Prisma migration:

```bash
npx prisma migrate dev
```

Start backend server:

```bash
npm run dev
```

Backend runs on:

```bash
http://localhost:5000
```

---

# 🎨 Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# 🐳 Docker Setup

Run the complete project using Docker:

```bash
docker-compose up --build
```

| Service  | URL                   |
| -------- | --------------------- |
| Frontend | http://localhost:5173 |
| Backend  | http://localhost:5000 |

---

# 🧪 Running Tests

```bash
cd backend

npm test
```

Run test coverage:

```bash
npm test -- --coverage
```

## ✅ Test Coverage

- Statements: 80%+
- Branches: 70%+
- Lines: 80%+

---

# 📘 Swagger API Documentation

Swagger UI available at:

```bash
http://localhost:5000/api-docs
```

Live Swagger Docs:

```bash
<your-live-swagger-url>
```

---

# 📡 API Endpoints

## 🔐 Authentication

| Method | Endpoint             |
| ------ | -------------------- |
| POST   | `/api/auth/register` |
| POST   | `/api/auth/login`    |

---

## ✅ Tasks

| Method | Endpoint         |
| ------ | ---------------- |
| GET    | `/api/tasks`     |
| POST   | `/api/tasks`     |
| GET    | `/api/tasks/:id` |
| PUT    | `/api/tasks/:id` |
| DELETE | `/api/tasks/:id` |

Common query params for `GET /api/tasks`:

- `search`: search by title
- `status`: `PENDING | IN_PROGRESS | COMPLETED`
- `priority`: `LOW | MEDIUM | HIGH`
- `dueFrom`, `dueTo`: due date range (YYYY-MM-DD)
- `sortBy`: `createdAt | dueDate | priority | status | title`
- `order`: `asc | desc`
- `page`, `limit`

---

## 👥 Users (Admin Only)

| Method | Endpoint         |
| ------ | ---------------- |
| GET    | `/api/users`     |
| POST   | `/api/users`     |
| PUT    | `/api/users/:id` |
| DELETE | `/api/users/:id` |

Common query params for `GET /api/users`:

- `search`: search by email
- `sortBy`: `createdAt | email | role | id`
- `order`: `asc | desc`
- `page`, `limit`

---

## 📄 Documents

| Method | Endpoint             |
| ------ | -------------------- |
| GET    | `/api/documents/:id` |

---

# 🔄 Real-Time Features (Socket.IO)

- 🟢 Real-time task creation
- 🟡 Real-time task updates
- 🔴 Real-time task deletion

---

# 🔮 Future Improvements

- [ ] Email Notifications
- [ ] Task Comments
- [ ] Activity Logs
- [ ] Dark Mode
- [ ] Team Collaboration
- [ ] Push Notifications

---

> > Built with ❤️ using React, Node.js, Express, PostgreSQL, Prisma, and Socket.IO.
