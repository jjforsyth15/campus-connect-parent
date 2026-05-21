# Campus Connect User Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Installation and Setup](#installation-and-setup)
3. [Architecture Overview](#architecture-overview)
4. [Development Workflow](#development-workflow)
5. [Feature Guides](#feature-guides)
6. [Troubleshooting](#troubleshooting)

---

## 1. Introduction

Campus Connect is a comprehensive platform designed for CSUN students to manage campus life, including:
- Marketplace for buying and selling textbooks and items
- Event discovery and management
- Social networking with fellow students
- Study group coordination
- Club and organization management

This guide provides detailed instructions for developers and users working with the Campus Connect platform.

---

## 2. Installation and Setup

### Prerequisites

Before starting, ensure you have the following installed on your system:
- **Node.js** (version 18 or higher)
- **npm** (version 9 or higher)
- **Docker** and **Docker Compose**
- **Git**
- **PostgreSQL** (optional if using Supabase)

### Repository Structure

Campus Connect uses a multi-repository architecture with three main repositories:

1. **campus-connect-parent**: Orchestration repository containing Docker Compose configuration and documentation
2. **campus-connect-server**: Backend API built with Express and TypeScript
3. **campus-connect-client**: Frontend application built with Next.js 16 and React

### Initial Setup Steps

#### Step 1: Clone the Parent Repository

```bash
# Clone the parent repository which contains Docker orchestration
git clone https://github.com/jjforsyth15/campus-connect-parent.git
cd campus-connect-parent
```

#### Step 2: Clone the Submodules

The client and server repositories are included as Git submodules. Initialize them:

```bash
# Initialize and clone all submodules
git submodule init
git submodule update

# Alternatively, clone with submodules in one command
git clone --recurse-submodules https://github.com/jjforsyth15/campus-connect-parent.git
```

#### Step 3: Environment Configuration

Each repository requires environment variables. Create `.env` files in both the server and client directories.

**Server Environment Variables** (campus-connect-server/.env):

```bash
# Database Configuration
DATABASE_URL="postgresql://username:password@host:port/database"

# JWT Authentication
JWT_SECRET="your-secret-key-here"
JWT_EXPIRES_IN="7d"

# Email Service (Brevo SMTP)
SMTP_HOST="smtp-relay.brevo.com"
SMTP_PORT=587
SMTP_USER="your-email@example.com"
SMTP_KEY="your-brevo-api-key"
SMTP_FROM="noreply@campusconnect.com"

# Application Configuration
NODE_ENV="development"
PORT=8000
CORS_ORIGIN="http://localhost:3000"

# Frontend URL for email links
FRONTEND_URL="http://localhost:3000"
```

**Client Environment Variables** (campus-connect-client/.env.local):

```bash
# Backend API URL
NEXT_PUBLIC_API_URL="http://localhost:8000"

# Authentication
NEXT_PUBLIC_JWT_SECRET="your-secret-key-here"
```

#### Step 4: Install Dependencies

Install dependencies for both the server and client:

```bash
# Install server dependencies
cd campus-connect-server
npm install

# Install client dependencies
cd ../campus-connect-client
npm install
```

#### Step 5: Database Setup

The server uses Prisma ORM for database management. Set up the database:

```bash
# Navigate to the server directory
cd campus-connect-server

# Generate Prisma Client
npx prisma generate

# Run database migrations
npx prisma migrate deploy

# Optional: Seed the database with sample data
npx prisma db seed
```

#### Step 6: Start the Application

Use Docker Compose from the parent directory to start both services:

```bash
# Navigate back to parent directory
cd ~/campus-connect/campus-connect-parent

# Build and start all services
docker compose up --build

# Or run in detached mode
docker compose up -d --build
```

The application will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/api-docs

### Verification

Verify the installation by:
1. Opening http://localhost:3000 in your browser
2. Registering a new account
3. Checking that you receive a verification email
4. Logging in and exploring the marketplace feature

---

## 3. Architecture Overview

### Technology Stack

**Frontend (campus-connect-client):**
- Next.js 16 (React 19)
- TypeScript
- TailwindCSS for styling
- Axios for API requests
- React Hooks for state management

**Backend (campus-connect-server):**
- Node.js with Express
- TypeScript
- Prisma ORM
- PostgreSQL database (hosted on Supabase)
- JWT for authentication
- Brevo for email services

**Infrastructure:**
- Docker for containerization
- Docker Compose for orchestration
- Git submodules for repository management

### Directory Structure

```
campus-connect-parent/
├── docker-compose.yml          # Orchestrates backend and frontend containers
├── README.md                   # Project overview
├── docs/                       # Documentation directory
│   ├── api.md                  # API endpoint documentation
│   └── user_guide.md           # This file
├── campus-connect-server/      # Backend submodule
│   ├── src/
│   │   ├── modules/            # Feature modules (auth, marketplace, events)
│   │   ├── middleware/         # Express middleware (auth, validation, error handling)
│   │   ├── utils/              # Utility functions (Prisma client, email service)
│   │   └── types/              # TypeScript type definitions
│   ├── prisma/
│   │   ├── schema.prisma       # Database schema
│   │   └── migrations/         # Database migration files
│   └── package.json
└── campus-connect-client/      # Frontend submodule
    ├── src/
    │   ├── app/                # Next.js app directory (pages and layouts)
    │   ├── components/         # Reusable React components
    │   ├── lib/                # Utility functions and API clients
    │   └── types/              # TypeScript type definitions
    └── package.json
```

### Database Schema

The application uses PostgreSQL with the following main tables:

**Users Table:**
- Stores user authentication and profile information
- Fields: id, email, password (hashed), firstName, lastName, profilePicture

**MarketplaceListing Table:**
- Stores items for sale
- Fields: id, title, description, price, originalPrice, images, condition, category, status, sellerId

**MarketplaceFavorite Table:**
- Stores user favorites for marketplace listings
- Fields: id, userId, listingId

**Event Table:**
- Stores campus events
- Fields: id, title, description, date, location, organizerId

Refer to `campus-connect-server/prisma/schema.prisma` for the complete schema.

### API Architecture

The backend follows a modular architecture:

1. **Routes**: Define HTTP endpoints and apply middleware
2. **Controllers**: Handle HTTP requests and responses
3. **Services**: Contain business logic and database operations
4. **Middleware**: Handle authentication, validation, and error handling
5. **Types**: Define TypeScript interfaces for type safety

Example flow for marketplace listing:
```
GET /api/v1/marketplace
  → marketplace.routes.ts (defines endpoint)
  → marketplace.controller.ts (handles request)
  → marketplace.service.ts (queries database via Prisma)
  → Returns JSON response
```

---

## 4. Development Workflow

### Git Workflow

Campus Connect uses a feature branch workflow:

1. **Base Branches:**
   - `campus-connect-server`: Uses `develop` as the base branch
   - `campus-connect-parent`: Uses `main` as the base branch
   - `campus-connect-client`: Uses `develop` as the base branch

2. **Creating a Feature Branch:**

```bash
# For server features
cd campus-connect-server
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name

# For parent documentation
cd ../
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
```

3. **Making Changes:**
   - Write code and commit frequently with descriptive messages
   - Follow conventional commit format: `type: description`
   - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

4. **Pushing Changes:**

```bash
git add .
git commit -m "feat: add new marketplace filter functionality"
git push origin feature/your-feature-name
```

5. **Creating Pull Requests:**
   - Go to the GitHub repository
   - Create a pull request from your feature branch to the base branch
   - Add a clear description of changes
   - Request review from team members
   - Merge after approval

### Running in Development Mode

**Without Docker (for faster development):**

```bash
# Terminal 1: Start the backend
cd campus-connect-server
npm run dev

# Terminal 2: Start the frontend
cd campus-connect-client
npm run dev
```

**With Docker (production-like environment):**

```bash
cd campus-connect-parent
docker compose up --build
```

### Making Database Changes

When modifying the database schema:

1. **Edit the Prisma Schema:**

```bash
# Edit schema file
nano campus-connect-server/prisma/schema.prisma
```

2. **Create a Migration:**

```bash
cd campus-connect-server
npx prisma migrate dev --name descriptive_migration_name
```

3. **Apply Migration in Production:**

```bash
npx prisma migrate deploy
```

4. **Generate Prisma Client:**

```bash
npx prisma generate
```

### Testing

**Running Backend Tests:**

```bash
cd campus-connect-server
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

**Running Frontend Tests:**

```bash
cd campus-connect-client
npm test
```

### Code Quality

The project uses ESLint and Prettier for code quality:

```bash
# Lint code
npm run lint

# Fix linting issues automatically
npm run lint:fix

# Format code with Prettier
npm run format
```

---

## 5. Feature Guides

### Marketplace Feature

The marketplace allows students to buy and sell textbooks and items.

**Key Components:**

1. **Listing Creation:**
   - Navigate to `/marketplace`
   - Click "Add Listing" button
   - Fill in title, description, price, condition, and category
   - Upload up to 5 images
   - Submit listing

2. **Browsing Listings:**
   - View all active listings on the marketplace page
   - Filter by category (textbooks, electronics, furniture, etc.)
   - Filter by price range using min/max inputs
   - Search by keywords in title or description
   - Filter by item condition (new, like new, excellent, good, fair, poor)

3. **Favorites:**
   - Click the heart icon on any listing to add to favorites
   - View all favorites at `/marketplace/favorites`
   - Click heart again to remove from favorites

4. **Contacting Sellers:**
   - Click "Contact Seller" button on any listing
   - Write a message in the modal
   - Message is sent to seller's email address
   - Seller can respond directly via email

**Color-Coded Condition Badges:**
- Green: New condition
- Blue: Like New condition
- Yellow: Excellent or Good condition
- Red: Fair or Poor condition

**Design Features:**
- CSUN red theme throughout (primary color: #A80532)
- Professional card-based layout
- Glassmorphism effects on modals
- Responsive design for mobile and desktop

### Authentication Flow

1. **Registration:**
   - Navigate to `/login` and click "Sign Up"
   - Enter email (must be @my.csun.edu), password, first name, last name
   - Receive verification email
   - Click link in email to verify account

2. **Email Verification:**
   - Navigate to link from email
   - Account is verified automatically
   - Redirected to login page

3. **Login:**
   - Enter email and password
   - JWT token is stored in browser
   - Redirected to dashboard

4. **Password Reset:**
   - Click "Forgot Password" on login page
   - Enter email address
   - Receive reset link via email
   - Click link and enter new password

### Events Feature

Students can discover and attend campus events.

**Creating an Event:**
1. Navigate to `/events`
2. Click "Create Event"
3. Fill in event details (title, description, date, time, location)
4. Submit event

**Browsing Events:**
- View upcoming events on the events page
- Filter by date range
- Search by keyword
- RSVP to events

### Profile Management

Users can manage their profile information:

1. Navigate to `/profile`
2. Edit profile picture
3. Update bio and major
4. Add social media links
5. View your active marketplace listings

---

## 6. Troubleshooting

### Common Issues and Solutions

#### Issue: Docker containers fail to start

**Symptoms:**
```
Error: Port 8000 is already in use
Error: Container name already exists
```

**Solution:**
```bash
# Stop all running containers
docker compose down

# Remove all containers, networks, and volumes
docker compose down --volumes

# If issues persist, remove all Docker resources
docker system prune -a --volumes -f

# Rebuild and restart
docker compose up --build
```

#### Issue: Database connection errors

**Symptoms:**
```
Error: Can't reach database server
PrismaClientInitializationError
```

**Solution:**
1. Verify DATABASE_URL in `.env` file is correct
2. Check that PostgreSQL/Supabase is running
3. Ensure database credentials are valid
4. Test connection manually:
```bash
cd campus-connect-server
npx prisma db push
```

#### Issue: Prisma schema and database out of sync

**Symptoms:**
```
Error: Invalid input value for enum
Error: Column does not exist
```

**Solution:**
```bash
cd campus-connect-server

# Reset database (WARNING: deletes all data)
npx prisma migrate reset

# Or apply pending migrations
npx prisma migrate deploy

# Regenerate Prisma Client
npx prisma generate
```

#### Issue: Frontend cannot connect to backend

**Symptoms:**
- API requests return 404 or CORS errors
- Console shows "Network Error" messages

**Solution:**
1. Verify backend is running on port 8000
2. Check NEXT_PUBLIC_API_URL in client `.env.local`
3. Verify CORS_ORIGIN in server `.env` matches frontend URL
4. Clear browser cache and restart frontend

#### Issue: Authentication token expired

**Symptoms:**
```
Error: 401 Unauthorized
Error: jwt expired
```

**Solution:**
1. Log out and log back in to get a fresh token
2. Check JWT_EXPIRES_IN setting in server `.env`
3. Clear browser localStorage and cookies

#### Issue: Missing dependencies

**Symptoms:**
```
Error: Cannot find module 'pino-pretty'
Error: Module not found
```

**Solution:**
```bash
# Install missing dependencies
cd campus-connect-server
npm install

cd ../campus-connect-client
npm install

# Rebuild Docker images
cd ../
docker compose build --no-cache
```

#### Issue: Git submodule issues

**Symptoms:**
```
fatal: not a git repository
Submodule folder is empty
```

**Solution:**
```bash
# Initialize submodules
git submodule init
git submodule update

# If issues persist, re-clone with submodules
cd ..
rm -rf campus-connect-parent
git clone --recurse-submodules https://github.com/jjforsyth15/campus-connect-parent.git
```

#### Issue: Email verification not working

**Symptoms:**
- No verification email received
- Email sends but link is broken

**Solution:**
1. Check SMTP credentials in server `.env`
2. Verify SMTP_HOST is `smtp-relay.brevo.com`
3. Check spam/junk folder for emails
4. Verify FRONTEND_URL matches your actual frontend URL
5. Test email service:
```bash
cd campus-connect-server
npm run test:email
```

#### Issue: Build fails with TypeScript errors

**Symptoms:**
```
Error: Type 'string' is not assignable to type 'number'
Error: Property does not exist on type
```

**Solution:**
1. Update TypeScript definitions:
```bash
npm install @types/node@latest @types/react@latest
```
2. Clear TypeScript cache:
```bash
rm -rf node_modules/.cache
```
3. Rebuild:
```bash
npm run build
```

### Performance Optimization

**If the application is running slowly:**

1. **Database Indexing:**
   - Ensure proper indexes exist in Prisma schema
   - Check query performance using Prisma Studio

2. **Docker Resource Allocation:**
   - Increase Docker memory limit in Docker Desktop settings
   - Allocate more CPU cores

3. **Frontend Optimization:**
   - Enable Next.js production mode: `npm run build && npm start`
   - Use React DevTools Profiler to identify slow components

4. **Backend Optimization:**
   - Enable Prisma query logging to identify slow queries
   - Add database indexes for frequently queried fields

### Getting Help

If you encounter issues not covered in this guide:

1. **Check existing GitHub issues:**
   - Server repo: https://github.com/jjforsyth15/campus-connect-server/issues
   - Client repo: https://github.com/jjforsyth15/campus-connect-client/issues
   - Parent repo: https://github.com/jjforsyth15/campus-connect-parent/issues

2. **Create a new issue:**
   - Include error messages
   - Describe steps to reproduce
   - Mention your environment (OS, Node version, Docker version)

3. **Contact the development team:**
   - Email: campusconnect-dev@csun.edu
   - Slack: #campus-connect channel

4. **Review documentation:**
   - API documentation: `/docs/api.md`
   - Architecture documentation: `/docs/ARCHITECTURE.md`
   - Setup guide: `/docs/SETUP.md`

---

## Appendix: Useful Commands

### Docker Commands

```bash
# View running containers
docker ps

# View container logs
docker logs campusconnect-backend
docker logs campusconnect-frontend

# Stop all containers
docker compose down

# Remove all containers and volumes
docker compose down --volumes

# Rebuild containers without cache
docker compose build --no-cache

# Start containers in background
docker compose up -d
```

### Git Commands

```bash
# Update submodules
git submodule update --remote

# Check status of all repositories
git status
cd campus-connect-server && git status
cd ../campus-connect-client && git status

# Pull latest changes
git pull origin main
cd campus-connect-server && git pull origin develop
cd ../campus-connect-client && git pull origin develop
```

### Prisma Commands

```bash
# Open Prisma Studio (database GUI)
npx prisma studio

# View database schema
npx prisma db pull

# Push schema changes without migrations
npx prisma db push

# Reset database (deletes all data)
npx prisma migrate reset
```

### NPM Commands

```bash
# Install all dependencies
npm install

# Update dependencies
npm update

# Check for outdated packages
npm outdated

# Remove node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

---

**Document Version:** 1.0.0  
**Last Updated:** March 1, 2026  
**Maintained by:** Campus Connect Development Team

For questions or suggestions about this guide, please open an issue on GitHub or contact the development team.
