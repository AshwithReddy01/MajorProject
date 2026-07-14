# Resource Manager – Project Setup Guide

## Overview

AI-powered resource allocation platform with:
- Employee & project CRUD management
- Vector-based skill matching (pgvector + Gemini embeddings)
- Optimal allocation via MILP solver (Google OR-Tools)
- Human-in-the-loop review with Explainable AI justification (Gemini)
- Gantt chart & capacity heatmap dashboards

| Stack       | Technology                                       |
|-------------|--------------------------------------------------|
| Frontend    | React 19 + Vite + React Router + Recharts        |
| Backend     | Python Flask                                     |
| Database    | PostgreSQL + pgvector                            |
| Solver      | Google OR-Tools (CP-SAT)                         |
| AI          | Google Gemini (embeddings + Gemini 2.0 Flash for XAI) |

---

## Prerequisites

- **Node.js** ≥ 18
- **Python** ≥ 3.10
- **PostgreSQL** ≥ 15 with **pgvector** extension

### Installing pgvector (macOS)

```bash
brew install pgvector
```

Or if building from source:
```bash
cd /tmp
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make && make install
```

---

## 🔑 API Keys & Configuration

### File: `backend/.env`

Copy the example file and fill in your values:

```bash
cp backend/.env.example backend/.env
```

| Variable           | Where to get it                              | File path        |
|--------------------|----------------------------------------------|------------------|
| `GEMINI_API_KEY`   | https://aistudio.google.com/apikey           | `backend/.env`   |
| `DATABASE_URL`     | Your PostgreSQL connection string            | `backend/.env`   |
| `FLASK_SECRET_KEY` | Any random string                            | `backend/.env`   |

Example `backend/.env`:
```
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/resource_manager
GEMINI_API_KEY=AIzaSy-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
FLASK_SECRET_KEY=my-super-secret-key-123
```

---

## Database Setup

### 1. Create the database

```bash
createdb resource_manager
```

Or via `psql`:
```sql
CREATE DATABASE resource_manager;
```

### 2. Initialize tables

```bash
cd backend
pip install -r requirements.txt
FLASK_APP=app.py flask db-init
```

### 3. (Optional) Seed demo data

```bash
FLASK_APP=app.py flask db-seed
```

This creates 8 sample employees and 2 projects with demands.

---

## Running the Application

### Terminal 1: Backend

```bash
cd backend
pip install -r requirements.txt   # first time only
python app.py
```

Backend runs at: `http://127.0.0.1:5000`

### Terminal 2: Frontend

```bash
npm install     # first time only
npm run dev
```

Frontend runs at: `http://localhost:5173` (proxies `/api` to Flask)

---

## Project Structure

```
resource_manager/
├── backend/
│   ├── .env.example          ← Copy to .env and add your Gemini API key
│   ├── .env                  ← YOUR CONFIG (create this)
│   ├── app.py                ← Flask entry point
│   ├── config.py             ← Environment variables
│   ├── db.py                 ← PostgreSQL connection pool
│   ├── schema.sql            ← Database DDL
│   ├── seed.py               ← Demo data seeder
│   ├── routes/
│   │   ├── employees.py      ← Employee CRUD
│   │   ├── projects.py       ← Project CRUD
│   │   └── allocations.py    ← Draft, commit, Gantt, heatmap
│   └── services/
│       ├── embedding.py      ← Gemini text-embedding-004
│       ├── matcher.py        ← Vector similarity search
│       ├── solver.py         ← OR-Tools MILP solver
│       └── xai.py            ← Gemini 2.0 Flash justification
├── src/
│   ├── api.js                ← Axios config
│   ├── App.jsx               ← Router setup
│   ├── components/
│   │   └── Layout.jsx        ← Sidebar shell
│   └── pages/
│       ├── Dashboard.jsx     ← Overview stats
│       ├── Employees.jsx     ← Employee CRUD UI
│       ├── Projects.jsx      ← Project CRUD UI
│       ├── ProjectDetail.jsx ← HITL review & commit
│       ├── GanttChart.jsx    ← Allocation timeline
│       └── Heatmap.jsx       ← Capacity heatmap
├── vite.config.js            ← Dev proxy config
└── PROJECT_SETUP.md          ← This file
```

---

## Usage Workflow

1. **Add employees** via the Employees page (or seed demo data)
2. **Create a project** via the Projects page with demands
3. **Click "Suggest Allocations"** on the project detail page
4. **Review the draft**: swap employees, read AI justifications
5. **Commit the roster** → project becomes "active"
6. **View dashboards**: Gantt chart for timelines, Heatmap for capacity

---

## API Endpoints

| Method   | Endpoint                                    | Description                  |
|----------|---------------------------------------------|------------------------------|
| `POST`   | `/api/v1/employees`                         | Create employee              |
| `GET`    | `/api/v1/employees`                         | List employees               |
| `GET`    | `/api/v1/employees/:id`                     | Get employee                 |
| `PUT`    | `/api/v1/employees/:id`                     | Update employee              |
| `DELETE` | `/api/v1/employees/:id`                     | Delete employee              |
| `POST`   | `/api/v1/projects`                          | Create project               |
| `GET`    | `/api/v1/projects`                          | List projects                |
| `GET`    | `/api/v1/projects/:id`                      | Get project                  |
| `PUT`    | `/api/v1/projects/:id`                      | Update project               |
| `DELETE` | `/api/v1/projects/:id`                      | Delete project               |
| `GET`    | `/api/v1/projects/:id/draft-allocation`     | Generate draft proposal      |
| `POST`   | `/api/v1/projects/:id/commit`               | Commit approved allocations  |
| `GET`    | `/api/v1/allocations`                       | List allocations (Gantt)     |
| `GET`    | `/api/v1/capacity`                          | Capacity heatmap data        |
