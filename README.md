# Task Manager — Docker Project

A simple Task Manager web application built with **Node.js + Express** (backend), **PostgreSQL** (database), and plain **HTML/CSS/JS** (frontend). The entire application is containerised with Docker and orchestrated with Docker Compose.

---

## Project Structure

```
vladovProekt/
├── backend/
│   ├── public/
│   │   └── index.html      # Frontend (HTML/CSS/JS)
│   ├── server.js           # Express REST API server
│   ├── package.json        # Node.js dependencies
│   ├── Dockerfile          # Container definition for the backend
│   └── .dockerignore       # Files excluded from Docker build
├── compose.yml             # Docker Compose — defines all services
├── .gitignore
└── README.md
```

---

## Components

### 1. Backend — `backend/`
- **Technology:** Node.js 18 + Express
- **Role:** REST API server that handles CRUD operations for tasks. Also serves the frontend as static files from the `public/` folder.
- **Port:** `3000`
- **Endpoints:**
  | Method | Path | Description |
  |--------|------|-------------|
  | GET | `/api/tasks` | Get all tasks |
  | POST | `/api/tasks` | Create a new task |
  | PUT | `/api/tasks/:id` | Toggle task done/undone |
  | DELETE | `/api/tasks/:id` | Delete a task |
  | GET | `/api/health` | Health check |

### 2. Database — PostgreSQL
- **Technology:** PostgreSQL 15 (official Docker image)
- **Role:** Persistent storage for tasks. The backend automatically creates the `tasks` table on startup if it does not exist.
- **Data persistence:** A Docker named volume (`db_data`) is used so data survives container restarts.

### 3. Frontend — `backend/public/index.html`
- **Technology:** Plain HTML + CSS + JavaScript (no framework)
- **Role:** Browser UI served by the backend. Communicates with the REST API via `fetch`.

---

## How Services Communicate

All services share a Docker **bridge network** (`app_network`). This allows the backend container to reach the database container by its service name (`db`) instead of an IP address. Environment variables injected by Compose configure the backend's database connection:

```
DB_HOST=db
DB_PORT=5432
DB_NAME=taskdb
DB_USER=postgres
DB_PASSWORD=postgres
```

The frontend (running in the user's browser) communicates with the backend via HTTP on port `3000`, which is published to the host machine.

```
Browser ──(HTTP :3000)──► Backend container ──(TCP :5432, internal)──► DB container
```

---

## Prerequisites

- [Docker](https://www.docker.com/get-started) (with Docker Compose v2)
- [Git](https://git-scm.com/)

---

## Running the Application

### 1. Clone the repository

```bash
git clone https://github.com/22430IG/vladovProekt.git
cd vladovProekt
```

### 2. Build and start all containers

```bash
docker compose up --build
```

This command will:
- Build the backend image from `backend/Dockerfile`
- Pull the official `postgres:15-alpine` image
- Start both containers connected via `app_network`

### 3. Open the app

Open your browser and go to: **http://localhost:3000**

### 4. Stop the containers

```bash
docker compose down
```

To also remove the persistent database volume:

```bash
docker compose down -v
```

---

## Building and Pushing Docker Images

The backend image is available on Docker Hub:

```bash
# Pull the pre-built image
docker pull ivangen/task-manager-backend:latest
```

To build and push it yourself:

```bash
docker build -t ivangen/task-manager-backend:latest ./backend
docker push ivangen/task-manager-backend:latest
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Port the backend listens on |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_NAME` | `taskdb` | Database name |
| `DB_USER` | `postgres` | Database user |
| `DB_PASSWORD` | `postgres` | Database password |
