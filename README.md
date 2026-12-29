# 🚀 HACKSPIRE: LUMINA Platform

> **The platform behind HACKSPIRE: LUMINA, from participant invites to final submissions.**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python%203.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Google Cloud Run](https://img.shields.io/badge/Google%20Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

[![Participant App](https://img.shields.io/badge/Live-Participant%20App-brightgreen?style=for-the-badge)](https://app.hackspirelumina.com)
[![Landing Page](https://img.shields.io/badge/Live-Landing%20Page-blue?style=for-the-badge)](https://hackspirelumina.com)

---

## 📝 Overview

HACKSPIRE: LUMINA is a hackathon organised by CLICQ UNITEN. Running one means managing accounts, teams, deadlines, announcements and submissions, which quickly gets messy in spreadsheets.

This platform puts all of it in one place. Participants form teams and submit their work, while organisers run the whole event from an admin panel.

- **70+** REST API endpoints
- **13** database tables
- **2** user roles: participant and admin

---

## ✨ Features

### 👩‍💻 Participants
- Activate an account from an email invite
- Create a team of up to 5, invite people or request to join
- Submit project links for each round before the deadline
- Follow the countdown, timeline, materials and announcements
- Get notifications for team and event updates

### 🛠️ Admins
- Import participants and the event timeline from Excel
- Approve or reject teams, with approval locking the team
- Manage deadlines, bootcamps, materials and announcements
- Publish finalists and winners, and export submissions for judging
- Review admin actions in an audit log

---

## 🏗️ Technical Architecture

```mermaid
flowchart TD
    P["Participants"] --> FE["React 19 web app"]
    AD["Admins"] --> FE
    LP["Public landing page"] --> API
    FE -->|"HTTPS and JWT"| API["FastAPI backend<br/>Google Cloud Run"]
    API --> R["Routers: auth, teams, submissions, admin"]
    R --> S["Services: business rules"]
    S --> DB[("Supabase PostgreSQL")]
    S --> AUTH["Supabase Auth"]
    S --> ST["Supabase Storage"]
    S --> MAIL["Brevo email"]
```

### 🔁 CI/CD

```mermaid
flowchart LR
    A["Push to main"] --> B["GitHub Actions"] --> C["Run pytest"] --> D["Build Docker image"] --> E["Artifact Registry"] --> F["Deploy to Cloud Run"]
```

The deploy job runs only after the test job passes. GitHub signs in to Google Cloud with Workload Identity Federation, so no service account key is stored.

### 🗄️ Data model

| Area | Tables |
|---|---|
| **People and teams** | `profiles`, `teams`, `team_members`, `join_requests` |
| **Submissions and results** | `submissions`, `finalists`, `winners` |
| **Event content** | `event_settings`, `timeline_items`, `materials`, `announcements` |
| **System** | `notifications`, `audit_log` |

### 🔐 Security

- JWT authentication with role checks on admin routes
- Rate limits on authentication and the public contact form
- Upload size limits, security headers and a fixed list of allowed origins
- Consistent error responses that don't expose internal details

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.13, FastAPI, SQLAlchemy 2 (async), Pydantic, SlowAPI |
| **Frontend** | React 19, TypeScript, Vite, TanStack Query, React Router, Axios |
| **Database** | PostgreSQL on Supabase, or SQLite for local development |
| **Auth, storage and email** | Supabase Auth, Supabase Storage, Brevo |
| **DevOps** | Docker, GitHub Actions, Artifact Registry, Google Cloud Run |

---

## 🚀 Getting Started

**You need:** Python 3.13 and Node.js 22+.

### Backend

```bash
git clone https://github.com/FoxlyTenTen/HackspireBE.git
cd HackspireBE
python -m venv .venv
.venv\Scripts\activate          # macOS or Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env          # macOS or Linux: cp .env.example .env
uvicorn app.main:app --reload
```

Without `DATABASE_URL`, the API uses a local SQLite file. Interactive API docs: http://localhost:8000/docs

The web app runs on port 5175, so add this line to `.env`:

```env
CORS_ORIGINS=["http://localhost:5175"]
```

### Frontend

```bash
cd frontend
npm install
copy .env.example .env
npm run dev
```

### Tests

```bash
pytest
```

---

## 📁 Project Structure

```
HackspireBE/
├── app/
│   ├── routers/      # API endpoints by feature
│   ├── services/     # Business logic and integrations
│   ├── schemas/      # Request and response models
│   ├── db/           # SQLAlchemy models and session
│   └── core/         # Config, security, limits, errors
├── frontend/         # Participant and admin web app
├── tests/
├── Dockerfile
└── .github/workflows/deploy-backend.yml
```

---

## 👤 Author

**Mohd Adli Syukri**, Technical Team Lead and Backend Developer · [GitHub](https://github.com/FoxlyTenTen) · [LinkedIn](https://www.linkedin.com/in/adli-syukri-8a782a28a)
