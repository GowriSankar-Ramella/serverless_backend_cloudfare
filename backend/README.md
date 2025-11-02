# Backend (Cloudflare Worker)

Minimal Cloudflare Worker backend using Hono and Prisma. The repository is located under `backend/` and the application entry is `backend/src/index.ts`.

## Quick links

- Configuration: `backend/wrangler.jsonc`
- App entry: `backend/src/index.ts` (uses Hono)
- Prisma schema: `backend/prisma/schema.prisma`
- Prisma config: `backend/prisma.config.ts`
- Migrations: `backend/prisma/migrations/` (example: `20251101050034_init_schema/migration.sql`)
- Scripts & deps: `backend/package.json`

## Requirements

- Node.js 18+ and npm
- Wrangler (Cloudflare CLI) for local dev and deploy
- A PostgreSQL-compatible database reachable from your Worker (set via `DATABASE_URL`)

## Environment

Create a `.env` (do NOT commit) in `backend/` or set secrets via your deployment platform. Required variables:

- `DATABASE_URL` — Postgres connection string
- `JWT_SECRET` — secret used to sign JWTs

Optional/helper variables (set as needed):

- `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN` — used by Wrangler if deploying from CI or local

## Setup (first time)

Run these from the `backend/` folder:

```powershell
npm install
# generate Prisma Client
npx prisma generate
# apply migrations to the target database
npx prisma migrate deploy
```

## Local development

Start the Worker locally (see `package.json` scripts):

```powershell
npm run dev
```

This runs `wrangler dev` and proxies requests to your Worker for local testing.

## Deploy

Build and deploy to Cloudflare Workers:

```powershell
npm run deploy
```

This runs `wrangler deploy --minify` (see `package.json`).

## Cloudflare bindings & types

Generate Cloudflare types (if configured in `wrangler.jsonc`):

```powershell
npm run cf-typegen
```

Then pass the generated bindings to `Hono` if you need typed `Bindings`:

```ts
// backend/src/index.ts
const app = new Hono<{ Bindings: CloudflareBindings }>();
```

## API (implemented in `backend/src/index.ts`)

- POST /api/v1/user/signup — create user, returns JWT
- POST /api/v1/user/signin — authenticate, returns JWT
- Protected routes (require `Authorization: Bearer <token>`):
  - POST /api/v1/blog — create blog (authenticated)
  - PUT /api/v1/blog/:id — update blog (authenticated)
  - GET /api/v1/blog/bulk — list blogs
  - GET /api/v1/blog/:id — get single blog

## Notes

- The app uses Prisma Client (see `prisma.config.ts`) and may include Prisma extensions referenced in `package.json`.
- Ensure `DATABASE_URL` is reachable from your deployment environment. For Cloudflare Workers you typically use an external/manged Postgres provider.
- For schema changes: edit `backend/prisma/schema.prisma`, then create and apply migrations under `backend/prisma/migrations`.

## Try it

From `backend/`:

```powershell
# start local dev server
npm run dev

# deploy
npm run deploy
```
