# Campus Connect

A social platform for CSUN students, faculty, and staff. Built as our class project.

Repo: https://github.com/ivanenriquejuarez/ccaudit

For deployment to staging/prod, see [DEPLOY.md](./DEPLOY.md).

---

## Quick Start

You'll need Docker Desktop installed. Then:

```bash
# 1. Clone the repo
git clone https://github.com/ivanenriquejuarez/ccaudit.git
cd ccaudit

# 2. Copy the env templates
cp campus-connect-server/.env.example campus-connect-server/.env
cp campus-connect-client/.env.example campus-connect-client/.env

# 3. Fill in the secrets in those .env files
#    (ask Ivan if you don't have them yet)

# 4. Start everything
docker compose up --build
```

When it's running:
- Web app: http://localhost:3000
- API: http://localhost:8000

To stop it: `docker compose down`. Add `-v` if you want to wipe the volumes too.

---

## What's in here

```
ccaudit/
├── campus-connect-server/   API (Node.js, Express, Prisma)
├── campus-connect-client/   Web app (Next.js)
├── campus-connect-expo/     Mobile app (Expo / React Native)
├── docs/                    setup, architecture, workflows
├── workflows/               GitHub Actions
├── docker-compose.yml       runs everything locally
├── .env.example             root-level env template
├── DEPLOY.md                deployment guide
└── README.md
```

---

## Running without Docker

If you'd rather run things directly:

### Backend
```bash
cd campus-connect-server
npm install
npx prisma generate
npm run dev
```

### Web client
```bash
cd campus-connect-client
npm install
npm run dev
```

### Mobile app
```bash
cd campus-connect-expo
npm install
npx expo start
```

---

## Tech we're using

**Backend:** Node.js 18, Express 5, TypeScript, Prisma, PostgreSQL (Supabase), JWT auth, Jest

**Web client:** Next.js 16, React 19, TypeScript, Tailwind, shadcn/ui

**Mobile:** Expo, React Native, TypeScript

**Infra:** Docker, GitHub Actions, Vercel (web), Railway (API), Supabase (DB), EAS (mobile)

---

## Branching

We use Git Flow:

- `main` is production. Don't push directly.
- `develop` is the integration branch. Features get merged here first.
- Feature branches: `feature/<short-name>` off `develop`
- Bug fixes: `fix/<short-name>`
- Hotfixes (against prod): `hotfix/<short-name>` off `main`

Commit messages follow Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`. Example: `feat(auth): add password reset`.

Releases are tagged on `main` using semver (`v0.5.0`, `v0.5.1`, etc). See [docs/CHANGELOG.md](./docs/CHANGELOG.md) for what's changed.

More details in [docs/WORKFLOWS.md](./docs/WORKFLOWS.md).

---

## Testing

```bash
# Backend
cd campus-connect-server && npm test

# Web client
cd campus-connect-client && npm test
```

CI runs the same tests on every PR (see `workflows/test.yml`).

---

## Troubleshooting

**"Port already in use"** -> something's already on 3000 or 8000. Either stop it, or run `docker compose down` if it's a leftover container.

**"Module not found" after pulling new code** -> dependencies probably changed:
```bash
docker compose down -v
docker compose up --build
```

**Prisma client out of date** -> `cd campus-connect-server && npx prisma generate`

---

## More docs

- [docs/SETUP.md](./docs/SETUP.md) - dev setup walkthrough
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) - how the pieces fit together
- [docs/WORKFLOWS.md](./docs/WORKFLOWS.md) - git workflow, code review, sprints
- [docs/CHANGELOG.md](./docs/CHANGELOG.md) - release history
- [DEPLOY.md](./DEPLOY.md) - deployment guide

---

## Team

Ivan Juarez

## License

See [LICENSE](./LICENSE).