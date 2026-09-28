# Developer Onboarding & Setup Guide

This guide walks through setting up the local development environment for both backend and frontend.

---

## Prerequisites
- **Python 3.12+**
- **Node.js 18.x or 20.x** with `npm 9.x+`
- **SQLite** (local default) or **MySQL 8** (production)

---

## Backend Setup

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Configure environment
cp .env.example .env

# Run database migrations
alembic upgrade head

# Start development server
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

---

## Frontend Setup

```bash
cd frontend
npm install

# Configure environment
cp .env.example .env

# Start dev server
npm run dev
```

---

## Verification Commands

```bash
# Backend pytest suite
cd backend && .venv/bin/pytest tests/ -v

# Frontend quality checks
cd frontend
npm run type-check
npm run lint
npm run test
npm run build
```
