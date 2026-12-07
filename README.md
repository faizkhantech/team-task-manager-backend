# Team Task Manager: Backend

REST API for a small team task manager. Admins create projects, add members and assign tasks. Members see and update the tasks assigned to them. A dashboard endpoint returns task counts by status, including overdue ones.

Frontend: [faizkhantech/team-task-manager](https://github.com/faizkhantech/team-task-manager)

## Stack

- Node.js, Express 5
- MongoDB with Mongoose
- JWT auth (`jsonwebtoken`), passwords hashed with `bcryptjs`
- Role-based access: `ADMIN` and `MEMBER`

## Project structure

```
config/        MongoDB connection
controllers/   auth, project, task, dashboard, user logic
middleware/    JWT check + role guard
models/        User, Project, Task (Mongoose schemas)
routes/        Express routers, mounted under /api/v1
index.js       app entry point
```

## Getting started

```bash
git clone https://github.com/faizkhantech/team-task-manager-backend.git
cd team-task-manager-backend
npm install
```

Create a `.env` file in the project root:

```env
PORT=4000
MONGODB_URL=mongodb://localhost:27017/team-task-manager
JWT_SECRET=change-me
```

Run it:

```bash
npm run dev    # with nodemon
npm start      # plain node
```

The server listens on `PORT` (default `4000`). CORS allows `http://localhost:5173` (Vite dev server) and the deployed frontend. Edit the list in `index.js` if you host the frontend somewhere else.

## Authentication

`POST /api/v1/auth/login` returns a JWT that is valid for 10 hours. Send it on protected routes as:

```
Authorization: Bearer <token>
```

## Data model

| Model | Fields |
|---|---|
| User | `name`, `email` (unique), `password` (hashed), `role` (`ADMIN` / `MEMBER`, default `MEMBER`) |
| Project | `name`, `description`, `owner` → User, `members` → [User] |
| Task | `title`, `description`, `project` → Project, `assignedTo` → User, `createdBy` → User, `status` (`TODO` / `IN_PROGRESS` / `DONE`, default `TODO`), `dueDate` |

All models have `createdAt` / `updatedAt` timestamps.

## API

All routes are prefixed with `/api/v1`.

### Auth: `/auth`

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/signup` | Public | Create an account (`name`, `email`, `password`, `role` are required) |
| POST | `/login` | Public | Log in and get a JWT |
| POST | `/logout` | Public | Clear the auth cookie |
| GET | `/me` | Logged in | Current user's profile |

### Projects: `/project`

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/list` | Logged in | List projects |
| POST | `/create-project` | Admin | Create a project |
| POST | `/add-member` | Admin | Add a user to a project |

### Tasks: `/task`

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/list` | Logged in | Admins get all tasks, members get tasks assigned to them |
| GET | `/unassigned` | Admin | Tasks with no assignee |
| POST | `/create-task` | Logged in | Admins can assign to anyone, members can only assign to themselves |
| PUT | `/assign` | Admin | Assign a task to a user |
| PUT | `/update-task-status` | Assignee | Set status to `TODO`, `IN_PROGRESS` or `DONE` |
| DELETE | `/:taskId` | Admin or creator | Delete a task |

### Dashboard: `/dashboard`

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/dashboard` | Logged in | `total`, `completed`, `inProgress`, `todo`, `overdue`, `totalUsers` and the task list. Admins see every task, members see their own |

### Users: `/user`

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/list` | Logged in | List non-admin users |
| GET | `/:userId/tasks` | Logged in | Tasks for a given user |