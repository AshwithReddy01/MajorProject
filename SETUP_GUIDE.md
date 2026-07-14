# Resource Manager — Setup Guide

> Step-by-step instructions to get this project running on your machine after cloning from Git.

---

## Prerequisites

Make sure you have these installed before starting:

| Tool | Version | Check command |
|------|---------|---------------|
| **Node.js** | ≥ 18 | `node --version` |
| **npm** | ≥ 9 | `npm --version` |
| **Python** | ≥ 3.10 | `python --version` |
| **PostgreSQL** | ≥ 15 | `psql --version` |
| **pgvector** | ≥ 0.5 | See install steps below |

---

## Step 1: Clone the Repository

```bash
git clone <repository-url>
cd resource_manager
```

---

## Step 2: Install pgvector Extension

pgvector enables vector similarity search in PostgreSQL.

**macOS (Homebrew):**
```bash
brew install pgvector
```

**Ubuntu/Debian:**
```bash
sudo apt install postgresql-15-pgvector
```

**From source (any OS):**
```bash
cd /tmp
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make && sudo make install
```

---

## Step 3: Create the Database

```bash
createdb resource_manager
```

Or via `psql`:
```sql
CREATE DATABASE resource_manager;
```

---

## Step 4: Get a Gemini API Key

1. Go to **https://aistudio.google.com/apikey**
2. Click **"Create API Key"**
3. Copy the key — you'll need it in the next step

> This is free. The platform uses Gemini for skill embeddings and AI justifications.

---

## Step 5: Configure Environment Variables

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env` with your values:

```env
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/resource_manager
GEMINI_API_KEY=AIzaSy-your-api-key-here
FLASK_SECRET_KEY=any-random-string-here
```

> **Important:** Replace `yourpassword` with your actual PostgreSQL password. If you're using the default postgres user with no password, use: `postgresql://postgres@localhost:5432/resource_manager`

---

## Step 6: Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

This installs Flask, psycopg2, google-genai, ortools, and other dependencies.

---

## Step 7: Initialize the Database

```bash
cd backend
python init_db.py
```

This creates all tables, enables the pgvector extension, and sets up indexes.

---

## Step 8: (Optional) Seed Demo Data

```bash
cd backend
python seed.py
```

This populates the database with:
- **18 sample employees** across Engineering, Frontend, DevOps, Data Science, QA, and Security departments
- **7 projects** with varying priorities (low → critical) and 1-5 demands each
- Pre-existing allocations to simulate a realistic scenario

> ⚠️ Seeding calls the Gemini Embedding API to generate skill vectors. This may take 30-60 seconds.

---

## Step 9: Start the Backend

```bash
cd backend
python app.py
```

You should see:
```
* Serving Flask app 'app'
* Running on http://127.0.0.1:5000
```

**Keep this terminal running!**

---

## Step 10: Install Frontend Dependencies & Start

Open a **new terminal window**:

```bash
cd resource_manager    # project root, NOT backend
npm install
npm run dev
```

You should see:
```
VITE ready in ~800ms
➜ Local: http://localhost:5173/
```

---

## Step 11: Open the App

Open your browser and go to: **http://localhost:5173**

You should see the Resource Manager dashboard!

---

## 🎬 Quick Test — The Happy Path

1. Go to **Employees** → verify sample employees are listed
2. Go to **Projects** → click on any project (e.g., "Project Omega")
3. Click **"Suggest Allocations"** → wait for the AI pipeline to run
4. Review the draft roster with skill-match scores and AI justifications
5. Click **"Commit Roster"** → project becomes active
6. Check the **Gantt Chart** and **Heatmap** pages to see the allocations

---

## ❓ Troubleshooting

### "Connection refused" on backend
- Make sure PostgreSQL is running: `brew services start postgresql` (macOS) or `sudo service postgresql start` (Linux)
- Check your `DATABASE_URL` in `backend/.env`

### "Module not found" errors
- Run `pip install -r requirements.txt` again in the `backend/` directory
- Run `npm install` again in the project root

### "pgvector extension not found"
- Make sure pgvector is installed (Step 2)
- Try running: `psql -d resource_manager -c "CREATE EXTENSION IF NOT EXISTS vector;"`

### Embedding/XAI errors
- Verify your `GEMINI_API_KEY` in `backend/.env`
- The free tier has rate limits — if you see 429 errors, wait a minute and try again

### Seed script fails
- Make sure the database is initialized first (`python init_db.py`)
- If you see "duplicate key" errors, clear the data first:
  ```bash
  python -c "
  from db import get_cursor
  with get_cursor() as cur:
      cur.execute('DELETE FROM allocations')
      cur.execute('DELETE FROM project_demands')
      cur.execute('DELETE FROM projects')
      cur.execute('DELETE FROM employees')
  print('Cleared')
  "
  python seed.py
  ```

---

## 📁 Project Structure

```
resource_manager/
├── backend/
│   ├── .env.example          ← Copy to .env and configure
│   ├── app.py                ← Flask entry point
│   ├── config.py             ← Reads environment variables
│   ├── db.py                 ← PostgreSQL connection pool
│   ├── schema.sql            ← Database table definitions
│   ├── seed.py               ← Demo data seeder
│   ├── init_db.py            ← Database initializer
│   ├── migrate_v2.py         ← Migration for seniority fields
│   ├── requirements.txt      ← Python dependencies
│   ├── routes/
│   │   ├── employees.py      ← Employee CRUD API
│   │   ├── projects.py       ← Project + Demands API
│   │   └── allocations.py    ← Draft allocation + commit API
│   └── services/
│       ├── embedding.py      ← Gemini embedding integration
│       ├── matcher.py        ← Vector similarity candidate search
│       ├── solver.py         ← OR-Tools multi-objective solver
│       └── xai.py            ← AI justification generation
├── src/
│   ├── api.js                ← Axios HTTP client config
│   ├── App.jsx               ← React Router setup
│   ├── index.css             ← Global dark theme styles
│   ├── components/
│   │   └── Layout.jsx        ← Sidebar navigation shell
│   └── pages/
│       ├── Dashboard.jsx     ← Overview stats & charts
│       ├── Employees.jsx     ← Employee management UI
│       ├── Projects.jsx      ← Project management UI
│       ├── ProjectDetail.jsx ← HITL review & commit
│       ├── GanttChart.jsx    ← Allocation timeline
│       └── Heatmap.jsx       ← Capacity utilization grid
├── vite.config.js            ← Vite dev server + proxy config
├── package.json              ← Node.js dependencies
├── ARCHITECTURE.md           ← Technical architecture docs
├── PRESENTATION_GUIDE.md     ← Guide for building presentations
└── SETUP_GUIDE.md            ← This file
```
