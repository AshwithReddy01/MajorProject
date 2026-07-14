# Resource Manager — Architecture & Flow Guide

> A friendly walkthrough of how the platform works, what technologies power it, and the clever logic behind AI-powered employee allocation.


---

## 🧰 Tech Stack at a Glance

| Layer | Technology | Why we picked it |
|-------|-----------|-----------------| 
| **Frontend** | React 19 + Vite | Fast dev experience, component-based UI |
| **Routing** | React Router v7 | Page navigation without full reloads |
| **Styling** | Vanilla CSS (dark theme) | Full control, no extra dependencies |
| **HTTP Client** | Axios | Clean API calls with error handling |
| **Backend** | Python Flask | Simple, flexible, great for APIs |
| **Database** | PostgreSQL + pgvector | Relational data + vector similarity search |
| **Solver** | Google OR-Tools (CP-SAT) | Mathematical optimization for assignments |
| **AI Embeddings** | Gemini Embedding API | Converts skills into searchable vectors |
| **AI Justification** | Gemini Flash | Explains allocation decisions in plain English |

---

## 🗺️ High-Level Architecture

```mermaid
graph TB
    subgraph Frontend["🖥️ React Frontend (localhost:5173)"]
        Dashboard["Dashboard"]
        Employees["Employees Page"]
        Projects["Projects Page"]
        Detail["Project Detail + HITL Review"]
        Gantt["Gantt Chart"]
        Heat["Capacity Heatmap"]
    end

    subgraph Backend["⚙️ Flask Backend (localhost:5000)"]
        API["REST API Layer"]
        EmpRoutes["Employee CRUD"]
        PrjRoutes["Project CRUD"]
        AllocRoutes["Allocation Engine"]
    end

    subgraph Services["🧠 Core Logic Services"]
        Embed["Embedding Service"]
        Match["Matcher Service"]
        Solver["MILP Solver"]
        XAI["XAI Justification"]
    end

    subgraph External["☁️ External APIs"]
        GeminiEmbed["Gemini Embedding API"]
        GeminiLLM["Gemini Flash LLM"]
    end

    subgraph DB["🗄️ PostgreSQL + pgvector"]
        EmpTable["employees table"]
        PrjTable["projects table"]
        DemTable["project_demands table"]
        AllocTable["allocations table"]
    end

    Frontend -->|"HTTP /api/v1/*"| API
    API --> EmpRoutes & PrjRoutes & AllocRoutes
    EmpRoutes & PrjRoutes --> DB
    AllocRoutes --> Services
    Embed --> GeminiEmbed
    XAI --> GeminiLLM
    Match --> DB
    Services --> DB
```

---

## 📋 User Workflow — The Happy Path

This is what a typical user does from start to finish:

```mermaid
flowchart LR
    A["1️⃣ Add Employees\n(name, skills, seniority,\ndepartment, experience)"] --> B["2️⃣ Create Project\n(timeline, priority,\ndemands with complexity)"]
    B --> C["3️⃣ Click 'Suggest\nAllocations'"]
    C --> D["4️⃣ Review Draft\n(swap employees,\nread AI reasoning)"]
    D --> E["5️⃣ Commit Roster\n(project goes active)"]
    E --> F["6️⃣ View Dashboards\n(Gantt, Heatmap)"]
```

---

## 🧠 The Core Logic — How Allocation Suggestions Work

This is the most interesting part. When a manager clicks **"Suggest Allocations"**, a 3-stage pipeline runs:

```mermaid
flowchart TD
    Start(["🎬 Manager clicks 'Suggest Allocations'"])
    Start --> S1

    subgraph S1["Stage 1: Vector Matching"]
        direction TB
        A1["Take each demand's required skills\n(e.g. 'Python, AWS, Docker')"]
        A2["Convert skills → 768-dim vector\nusing Gemini Embedding API"]
        A3["Search employee vectors using\npgvector cosine similarity"]
        A4["Filter by min_seniority level\n& remaining capacity"]
        A5["Return top-K candidates\nper demand (ranked by similarity)"]
        A1 --> A2 --> A3 --> A4 --> A5
    end

    S1 --> S2

    subgraph S2["Stage 2: Multi-Objective MILP Solver"]
        direction TB
        B1["Input: candidates + scores\nfrom Stage 1"]
        B2["Compute composite score:\n50% skill match\n25% experience fit\n-15% cost\n-10% overqualification"]
        B3["Add constraints:\n• 1 employee per demand\n• Don't exceed capacity\n• Seniority ≥ min required"]
        B4["Objective: maximize total\ncomposite score across all demands"]
        B5["Solver finds optimal\nassignment in milliseconds"]
        B1 --> B2 --> B3 --> B4 --> B5
    end

    S2 --> S3

    subgraph S3["Stage 3: AI Justification"]
        direction TB
        C1["For each proposed assignment..."]
        C2["Send chosen employee + alternatives\n+ demand details to Gemini"]
        C3["Gemini explains WHY this\nemployee was the best fit"]
        C4["Return human-readable\njustification per allocation"]
        C1 --> C2 --> C3 --> C4
    end

    S3 --> Result(["📋 Draft Roster\nwith justifications\nsent to frontend"])
```

### What each stage does, simply:

| Stage | What it does | Think of it as... |
|-------|-------------|------------------|
| **Vector Matching** | Finds employees whose skills are *similar* to what the project needs, filtering by seniority and availability | "Who *could* do this job?" |
| **MILP Solver** | Picks the *best combination* using multi-objective scoring (skills, experience, cost, overqualification) | "Who *should* do this job?" |
| **AI Justification** | Explains the reasoning in plain English | "Here's *why* they were chosen" |

---

## 🎯 Multi-Objective Scoring System

The solver doesn't just look at skill match. It balances **four objectives**:

```
composite_score = 0.50 × skill_match
                + 0.25 × experience_fit
                - 0.15 × normalized_cost
                - 0.10 × overqualification_penalty
```

| Component | Weight | What it measures |
|-----------|--------|------------------|
| **Skill Match** | 50% | Cosine similarity between employee's skills vector and demand's skills vector |
| **Experience Fit** | 25% | How well the employee's seniority matches the demand's complexity (perfect match = 1.0, 1 level off = 0.7) |
| **Cost Efficiency** | -15% | Normalized hourly cost (prefer cheaper employees when quality is equal) |
| **Overqualification Penalty** | -10% | Penalizes assigning a Lead to an Intern-level task (prevents wasting senior talent) |

### Complexity-to-Seniority Mapping

| Demand Complexity | Preferred Seniority | 
|---|---|
| Low | 2 (Junior) |
| Medium | 3 (Mid) |
| High | 4 (Senior) |
| Critical | 5 (Lead) |

---

## 🔄 Human-in-the-Loop Review Flow

The AI doesn't make final decisions — the manager always has the last word:

```mermaid
flowchart TD
    Draft["AI generates draft roster"] --> Review["Manager reviews each assignment"]
    Review --> Accept{"Happy with\nthe choice?"}
    Accept -->|"Yes"| Keep["Keep assignment as-is"]
    Accept -->|"No"| Swap["Swap from alternatives\ndropdown (top-5 runners-up)"]
    Swap --> Review
    Keep --> AllDone{"All assignments\nreviewed?"}
    AllDone -->|"Not yet"| Review
    AllDone -->|"Yes"| Commit["Click 'Commit Roster'"]
    Commit --> Active["Project status → Active\nAllocations saved to DB"]
    Active --> Dashboards["Visible in Gantt Chart\n& Capacity Heatmap"]
```

---

## 🔢 How Skill Matching Actually Works

This is the "secret sauce" — turning words like *"Python, AWS"* into numbers that can be compared:

```mermaid
flowchart LR
    subgraph Input
        Skills1["Employee Skills:\nPython, AWS, Docker"]
        Skills2["Demand Skills:\nPython, Cloud, Kubernetes"]
    end

    subgraph Embedding["Gemini Embedding API"]
        Vec1["→ [0.12, -0.34, 0.56, ...]"]
        Vec2["→ [0.14, -0.31, 0.52, ...]"]
    end

    subgraph Compare["pgvector Cosine Similarity"]
        Score["Similarity = 0.89 (89% match)"]
    end

    Skills1 --> Vec1
    Skills2 --> Vec2
    Vec1 --> Score
    Vec2 --> Score
```

> **Why vectors?** Because `"AWS"` and `"Cloud Computing"` mean similar things. Traditional text matching would miss this. Vectors capture *meaning*, not just exact words.

---

## 🏗️ Database Schema

```mermaid
erDiagram
    employees {
        varchar employee_id PK
        varchar name
        varchar department
        int seniority_level "1=Intern 2=Junior 3=Mid 4=Senior 5=Lead"
        numeric years_of_experience
        text[] skills
        vector skills_vector "768-dim Gemini embedding"
        numeric max_weekly_capacity_hours
        numeric internal_hourly_cost
        varchar clearance_level
    }

    projects {
        varchar project_id PK
        varchar project_name
        varchar project_status "draft / active / completed"
        varchar priority "low / normal / high / critical"
        date start_date
        date end_date
    }

    project_demands {
        varchar demand_id PK
        varchar project_id FK
        varchar role_title
        text[] required_skills
        vector skills_vector
        int min_seniority "Hard floor: 1-5"
        varchar complexity "low / medium / high / critical"
        numeric total_hours_required
    }

    allocations {
        varchar allocation_id PK
        varchar employee_id FK
        varchar project_id FK
        varchar demand_id FK
        numeric assigned_hours
        varchar allocation_status "draft / approved"
        text justification
    }

    projects ||--o{ project_demands : "has"
    projects ||--o{ allocations : "has"
    employees ||--o{ allocations : "assigned to"
    project_demands ||--o| allocations : "fulfilled by"
```

---

## 📡 API Endpoints Summary

| What you want to do | Method | Endpoint |
|---------------------|--------|----------|
| List all employees | `GET` | `/api/v1/employees` |
| Create an employee | `POST` | `/api/v1/employees` |
| Update/Delete employee | `PUT/DELETE` | `/api/v1/employees/:id` |
| List all projects | `GET` | `/api/v1/projects` |
| Create a project | `POST` | `/api/v1/projects` |
| View project details | `GET` | `/api/v1/projects/:id` |
| **Generate allocation suggestions** | `GET` | `/api/v1/projects/:id/draft-allocation` |
| **Commit approved roster** | `POST` | `/api/v1/projects/:id/commit` |
| Get all allocations (Gantt) | `GET` | `/api/v1/allocations` |
| Get capacity data (Heatmap) | `GET` | `/api/v1/capacity` |

---

## 📁 Project Structure

```
resource_manager/
│
├── 🖥️ Frontend (React + Vite)
│   ├── src/pages/Dashboard.jsx      ← Stats overview
│   ├── src/pages/Employees.jsx      ← CRUD + seniority badges + department
│   ├── src/pages/Projects.jsx       ← CRUD + priority + demand complexity
│   ├── src/pages/ProjectDetail.jsx  ← ⭐ HITL review UI
│   ├── src/pages/GanttChart.jsx     ← Timeline visualisation
│   └── src/pages/Heatmap.jsx        ← Capacity grid
│
├── ⚙️ Backend (Flask)
│   ├── routes/employees.py          ← Employee API (with seniority, department)
│   ├── routes/projects.py           ← Project API (with priority, complexity)
│   ├── routes/allocations.py        ← ⭐ Draft + Commit API
│   │
│   ├── services/embedding.py        ← Skills → 768-dim Vectors (Gemini)
│   ├── services/matcher.py          ← Vector search + seniority filter
│   ├── services/solver.py           ← ⭐ Multi-objective OR-Tools solver
│   └── services/xai.py             ← AI justifications (Gemini Flash)
│
└── 🗄️ Database
    └── schema.sql                   ← Tables + pgvector indexes
```

---

## 💡 Key Design Decisions

1. **AI suggests, humans decide** — The solver generates an optimal draft, but only a manager can commit it. This is called *Human-in-the-Loop (HITL)*.

2. **Alternatives pool** — For each assignment, we show the top-5 runners-up so managers can easily swap if they know something the AI doesn't (e.g. team dynamics, personal preferences).

3. **Explainable AI** — Every suggestion comes with a plain-English justification. No black-box decisions.

4. **Vector search > keyword search** — Using embeddings means `"React"` matches with `"Frontend Development"` even though the words are completely different.

5. **Multi-objective optimization** — The solver balances skill match, experience fit, cost, and overqualification to find the best *overall* assignment — not just the cheapest or highest-match one.

6. **Seniority-aware matching** — Demands specify a minimum seniority floor and complexity level. The matcher pre-filters candidates, and the solver penalizes overqualification to prevent assigning leads to intern-level tasks.

7. **Transactional commits** — When the roster is committed, it's all-or-nothing. Either every allocation is saved, or none are. No partial states.

8. **Graceful AI degradation** — If the Gemini API is rate-limited or unavailable, the system immediately falls back to score-based justifications instead of retrying endlessly.
