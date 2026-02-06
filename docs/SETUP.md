# Development Setup Guide

## Prerequisites

- Node.js 18+
- Docker Desktop
- Git
- VS Code (recommended)

## Quick Start (5 minutes)
```bash
# 1. Clone repository
git clone https://github.com/your-org/campusconnect.git
cd campusconnect

# 2. Start with Docker
docker compose up

# 3. Access applications
# Frontend: http://localhost:3000
# Backend: http://localhost:8000
```

## First-Time Setup

### Backend Environment
```bash
# Copy environment template
cp backend/.env.example backend/.env

# Add your credentials
# - DATABASE_URL (Supabase)
# - JWT_SECRET
# - SENDGRID_API_KEY
```

### Frontend Environment
```bash
cp frontend/.env.example frontend/.env
```

## Without Docker (Local Development)

### Backend
```bash
cd backend
npm install
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Troubleshooting

**Port already in use:**
```bash
docker compose down
```

**Module not found:**
```bash
docker compose down -v
docker compose up
```

## Versions ##
x.x.x
| | |
| | | - - Patch: Small changes, bug fixes
| |
| | - - - Minor: New features, sprints
|   
| - - - - Major: Production release, breaking changes