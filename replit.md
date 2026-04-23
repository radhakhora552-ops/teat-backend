# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Auth & Database**: Firebase Admin SDK (Firestore + Firebase Auth)
- **Validation**: Zod (v3)
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Environment Variables / Secrets

- `FIREBASE_SERVICE_ACCOUNT_KEY` — Firebase service account JSON (paste as a single-line string)

## API Server (`artifacts/api-server`)

Express 5 + TypeScript backend served at `/api`, connected to Firebase.

### Endpoints

#### Health
- `GET /api/healthz` — health check

#### Auth
- `POST /api/signup` — create user in Firebase Auth + store profile in Firestore
  - Body: `{ email, password, displayName? }`
  - Returns: `{ uid, email, displayName }`
- `POST /api/login` — verify user exists, return Firebase custom token
  - Body: `{ email, password }`
  - Returns: `{ uid, email, displayName, token }`

#### Users
- `GET /api/users` — list all users from Firestore, ordered by creation date

### Architecture

```
src/
  app.ts                   # Express app (logging, CORS, JSON, error handler)
  index.ts                 # Server startup (reads PORT env var)
  lib/
    logger.ts              # pino structured logger
    firebase.ts            # Firebase Admin SDK init (Auth + Firestore)
  middlewares/
    errorHandler.ts        # Global error handling middleware
  routes/
    index.ts               # Route aggregator
    health.ts              # Health check route
    auth.ts                # POST /signup, POST /login
    users.ts               # GET /users
```

### OpenAPI Spec
Defined in `lib/api-spec/openapi.yaml`. Run codegen after spec changes.

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
