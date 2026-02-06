# System Architecture

## Overview

CampusConnect is a full-stack web application with separate frontend and backend.
```
USER/CSUN
    |
  VERCEL (Frontend Next.js, Port 3000)
    |
  Railway (Backend API, Express, Port 8000)
    |
  Supabase (PostgreSQL Database)
```

## Tech Stack

### Frontend
- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Library:** Material-UI
- **State:** React hooks
- **Deployment:** Vercel

### Backend
- **Runtime:** Node.js 18
- **Framework:** Express 5
- **Language:** TypeScript (strict mode)
- **Database:** PostgreSQL (Supabase)
- **ORM:** Prisma 6
- **Auth:** JWT + bcrypt
- **Validation:** Zod
- **Testing:** Jest + Supertest
- **Deployment:** Railway

### Infrastructure
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Version Control:** Git + GitHub

## Data Flow
```
User -> Frontend -> API Request -> Backend -> Database
                                    |
                                 Validation
                                    |
                                 Business Logic
                                    |
                                 Response
```

## Database Schema

See [Prisma Schema](../backend/prisma/schema.prisma)

**Key Models:**
- User (auth + profile)
- Student/Faculty/Alumni (user types)
- Event
- ConnectionRequest

## Security

- HTTPS only
- JWT tokens (7-day expiry)
- Password hashing (bcrypt, 11 rounds)
- CORS restrictions
- Rate limiting
- Input validation (Zod)
- SQL injection prevention (Prisma)