# Campus Connect - CSUN Social App

University social platform exclusively for CSUN students, faculty, and staff.

## Quick Start
```bash
# Clone repository
git clone https://github.com/your-org/campusconnect.git
cd campusconnect

# Start with Docker (recommended)
download docker
docker compose up --build

# Access applications
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
```

## Project Structure
```
campus/connect/
    backend/            # Express.js API (Node.js 18, Typescript)
    frontend/           # Next.js 16 app (React 19, Typescript)
    docs/               # Project documentation
    docker-compose.yml
```

## Documentation

- **[Backend Documentation](./backend/README.md)** - API, testing, development
- **[Frontend Documentation](./frontend/README.md)** - Components, pages, styling
- **[Deployment Guide](./docs/DEPLOYMENT.md)** - Production deployment
- **[Contributing Guide](./docs/CONTRIBUTING.md)** - Development guidelines

## Tech Stack

### Backend
- Node.js 18 + Express 5 + TypeScript
- PostgreSQL + Prisma ORM
- JWT Authentication
- Zod Validation
- Jest Testing

### Frontend
- Next.js 16 + React 19 + TypeScript
- Tailwind CSS
- shadcn/ui Components

### Infrastructure
- Docker + Docker Compose
- Vercel (Frontend)
- Railway (Backend)
- Supabase (Database)

## Team

- **Ivan Juarez** - DevOps/Full-Stack Lead
- WRITE UR NAME HERE :D