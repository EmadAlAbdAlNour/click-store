# Click Store — Project Guide

## Product scope

Click Store is a monorepo for an e-commerce storefront and its staff administration system. The frontend is a React single-page application; the backend is an Express API backed by PostgreSQL.

The system includes product and category management, customer accounts, wishlist, online orders, POS order entry for authenticated staff, coupons, CMS pages, media management, analytics, and activity logging.

## Repository layout

- `backend/` — Express API, PostgreSQL access, migrations/schema bootstrap, domain modules, middleware, scripts, and API tests.
- `frontend/` — React + Vite storefront and administration application.
- `ARCHITECTURE.md` — request lifecycle, authentication, backend modules, frontend state, and API surface.
- `TREE_WITH_DESCRIPTIONS.md` — maintained high-level source tree.

Runtime uploads, local environment files, database files, archives, and backups are not source code and must remain outside Git.

## Technology

### Frontend
- React 19, Vite 7, React Router 7
- Axios, Tailwind CSS, Framer Motion, Recharts
- JavaScript ES modules

### Backend
- Node.js ES modules, Express 4
- PostgreSQL through `pg`
- JWT-based staff/customer authentication using HttpOnly cookies
- Helmet, CORS allowlists, rate limiting, Multer upload validation
- JavaScript ES modules

## Prerequisites

- Node.js 22 or newer
- npm
- PostgreSQL 16 or a compatible PostgreSQL server

## Local setup

### 1. Configure the backend

From the repository root:

```powershell
Copy-Item backend/.env.example backend/.env
```

Set a local PostgreSQL connection using either `DATABASE_URL` or the discrete `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, and `PGDATABASE` values.

Replace `JWT_SECRET` with a unique random value of at least 32 characters. Set a unique `ADMIN_BOOTSTRAP_PASSWORD` before the first database bootstrap. Never use example values in a deployed environment.

### 2. Configure the frontend

```powershell
Copy-Item frontend/.env.example frontend/.env
```

Set `VITE_API_URL` to the backend API origin or the configured same-origin API path. The template defaults to `/api`.

### 3. Install dependencies

```powershell
npm install --prefix backend
npm install --prefix frontend
```

### 4. Start the applications

Use separate terminals:

```powershell
npm run dev --prefix backend
npm run dev --prefix frontend
```

The documented local defaults are:
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

The backend exposes health checks at `/health` and `/api/health`.

## Verification

Backend:

```powershell
npm run check --prefix backend
npm test --prefix backend
npm run test:postgres-smoke --prefix backend
```

Frontend:

```powershell
npm run lint --prefix frontend
npm run check:semantic-storefront --prefix frontend
npm run build --prefix frontend
npm run check:all --prefix frontend
```

The PostgreSQL smoke test requires a reachable disposable test database. Do not point tests at production data.

## Security and operational boundaries

- Keep `backend/.env` and `frontend/.env` local; only the example templates belong in Git.
- Use unique, strong secrets and passwords in every environment.
- Do not commit uploaded customer or staff media, database files, backups, or deployment archives.
- Production CORS origins must be explicitly allowlisted.
- The bootstrap admin account is created only when the users table is empty; rotate its password after initial setup.
- The repository's local test fixtures are not production credentials.

## Documentation

Start with [ARCHITECTURE.md](ARCHITECTURE.md) for the detailed system design. This guide describes the supported local workflow; verify provider dashboards and production environment settings independently before operational changes.
