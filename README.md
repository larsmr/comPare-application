# comPare

Route-based performance comparison platform for events, clubs, and teams.

## Architecture

```
comPare/
├── apps/
│   ├── api/         # NestJS backend (PostgreSQL + PostGIS, Redis, BullMQ)
│   └── web/         # Next.js 14 frontend (Mapbox GL JS, Zustand, Framer Motion)
├── packages/
│   └── shared/      # Shared TypeScript types (competition, replay, leaderboard)
├── docker/          # Dockerfiles + Nginx config
├── docker-compose.yml      # Local dev
├── docker-compose.prod.yml # Production
└── DEPLOYMENT.md    # Full deployment guide
```

## Quick Start (Local Dev)

### Prerequisites

- Node.js 20+, pnpm 9+, Docker + Docker Compose

### 1. Clone and install

```bash
git clone https://github.com/your-org/compare.git
cd compare
pnpm install
```

### 2. Environment

```bash
cp .env.example .env
# Edit .env — set NEXT_PUBLIC_MAPBOX_TOKEN at minimum
```

### 3. Start infrastructure

```bash
docker compose up postgres redis -d
```

### 4. Init database

```bash
# Enable PostGIS
docker exec -it compare_postgres psql -U compare -d compare_db -c "CREATE EXTENSION IF NOT EXISTS postgis;"

# Run migrations
pnpm db:migrate
```

### 5. Start dev servers

**Important:** Run from the project root so both API and web start:

```bash
# From comPare/ (project root) — starts both API and web
pnpm dev
# API: http://localhost:4000/api/v1
# Web: http://localhost:3000
# Swagger: http://localhost:4000/api/docs
```

If you run `pnpm dev` from `apps/web` only the frontend starts; login and API calls will fail with `ECONNREFUSED` because the API on port 4000 is not running.

## Key URLs

| URL | Description |
|-----|-------------|
| `http://localhost:3000` | Next.js frontend |
| `http://localhost:4000/api/v1` | NestJS REST API |
| `http://localhost:4000/api/docs` | Swagger UI |
| `http://localhost:4000/api/v1/health` | Health check |

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `ECONNREFUSED` / `Failed to proxy http://localhost:4000/...` | API not running | Run `pnpm dev` from project root, or start API separately: `pnpm --filter @compare/api dev` |
| `ECONNRESET` on login/proxy | API crashed or restarted during request | Ensure Postgres and Redis are running (`docker compose up postgres redis -d`); retry |

## Replay Flow

1. Create a competition (POST `/api/v1/competitions`)
2. Invite participants via invite token
3. Each participant uploads a GPX file (POST `/api/v1/activities/upload`)
4. Participants attach their activity (PUT `/api/v1/competitions/:id/attach-activity/:activityId`)
5. Open the competition page: `/dashboard/competitions/:id`

## Commercial Segments

| Segment | Plan | Price |
|---------|------|-------|
| Mosjonister | EVENT | 50–200 kr per participant |
| Clubs/Teams | PRO | 149 kr/mo |
| Enterprise | TEAM | 499 kr/mo |

## Tech Stack

**Frontend:** Next.js 14, TypeScript, Tailwind CSS, Mapbox GL JS, Zustand, Framer Motion

**Backend:** NestJS, PostgreSQL + PostGIS, Prisma ORM, Redis, BullMQ, Stripe

See [DEPLOYMENT.md](DEPLOYMENT.md) for full production deployment guide.
