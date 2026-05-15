# Deployment Guide

This is the deployment guide for **CampusConnect** — covers local dev setup, database stuff, and getting everything up to production.

Repo: https://github.com/ivanenriquejuarez/ccaudit

---

## 1. What's in the stack

| Component | Tech | Where it runs | Port |
|-----------|------|---------------|------|
| Backend API | Node.js 18 + Express 5 + Prisma | Railway / Docker | `8000` |
| Web Client | Next.js 16 + React 19 | Vercel / Docker | `3000` |
| Mobile Client | Expo / React Native | EAS Build | `8081` (dev) |
| Database | PostgreSQL 15 | Supabase | `5432` |

---

## 2. Before you start

Make sure you have:
- Node.js `>= 18.x` and `npm >= 9`
- Docker Desktop `>= 24.x` with the Compose plugin
- A Supabase project — you'll need `DATABASE_URL` and `DIRECT_URL`
- Accounts on Vercel, Railway, and EAS if you're deploying remotely

---

## 3. Environment setup

Copy the `.env` templates and fill them in before you do anything else:

```bash
cp campus-connect-server/.env.example campus-connect-server/.env
cp campus-connect-client/.env.example campus-connect-client/.env
cp campus-connect-expo/.env.example   campus-connect-expo/.env
```

Required server variables: `JWT_SECRET`, `REFRESH_SECRET`, `DATABASE_URL`, `DIRECT_URL`, `SMTP_USER`, `SMTP_KEY`. AWS S3, LiveKit, and Twilio are optional — check `campus-connect-server/.env.example` for the full list.

---

## 4. Running locally with Docker

This is the easiest way to get everything running, especially if you're evaluating or just jumping in:

```bash
# from the repo root
docker compose up --build
```

Once it's up:
- Frontend → http://localhost:3000
- Backend → http://localhost:8000
- Prisma Studio (optional) → `docker compose --profile tools up prisma-studio` → http://localhost:5555

To shut it down: `docker compose down`. Add `-v` if you want to wipe the volumes too.

---

## 5. Database migrations

```bash
cd campus-connect-server

npx prisma migrate deploy   # apply existing migrations (use this in prod)
npx prisma migrate dev      # create + apply new migrations (use this in dev)
npx prisma generate         # regenerate the Prisma client after schema changes
```

---

## 6. Deploying to production

### 6.1 Backend → Railway

1. Create a new Railway project and connect the repo.
2. Set the service root to `campus-connect-server/`.
3. Add all the env variables from `.env.example` to the Railway service.
4. Build command: `npm ci && npx prisma generate && npm run build`
5. Start command: `npm run start`
6. Deploy — Railway will give you a URL like `https://<service>.up.railway.app`.

### 6.2 Frontend → Vercel

1. Import the repo on Vercel, set the project root to `campus-connect-client/`.
2. Set `NEXT_PUBLIC_API_URL` to your Railway backend URL from above.
3. Build command: `npm run build`, output: `.next`
4. Deploy. Pushes to `main` go to production; any other branch gets a preview URL.

### 6.3 Mobile → EAS

```bash
cd campus-connect-expo
npx eas login
npx eas build --platform ios --profile production
npx eas build --platform android --profile production
npx eas submit --platform all
```

---

## 7. Checking that everything works

After deploying, run these to verify each layer:

```bash
# Backend health check
curl -fsS https://<backend-host>/        # should return 200

# Frontend smoke test
curl -fsSI https://<frontend-host>/      # should return 200

# Database connectivity (from inside the backend container)
docker compose exec backend npx prisma db pull
```

You can also run the test suites against the deployed backend:

```bash
cd campus-connect-server && npm test    # Jest + Supertest
cd campus-connect-client && npm test    # Jest
```

---

## 8. Rolling back

- **Railway / Vercel** — redeploy a previous commit from the deployments tab.
- **Database** — restore from Supabase's point-in-time backup, then run `npx prisma migrate deploy` against the restored DB.

---