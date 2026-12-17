# Click Store

A full-stack e-commerce storefront and administration platform built as a JavaScript monorepo.

Click Store combines a React storefront with a staff-facing admin application and an Express API backed by PostgreSQL. The project includes catalog management, customer accounts, wishlists, order processing, POS workflows for authenticated staff, CMS pages, coupons, media handling, analytics, and activity logs.

## Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, React Router 7, Tailwind CSS 3 |
| Backend | Node.js, Express 4, JavaScript ES modules |
| Database | PostgreSQL via `pg` |
| Authentication | JWT with HttpOnly staff/customer cookies |
| Security | Helmet, CORS allowlist, rate limiting, request validation |
| Media | Multer with image type/size restrictions |

## Features

- Responsive storefront with product, category, search, cart, and wishlist experiences.
- Customer registration, login, profile, and order history.
- Staff administration with role-based access.
- Product, category, coupon, CMS page, and media management.
- Online orders and authenticated POS order entry.
- Order status transitions with stock adjustment rules.
- Analytics and administrative activity logs.
- Automated backend API tests and frontend semantic/build checks.

## Repository layout

- `backend/` — Express API, PostgreSQL layer, domain modules, middleware, scripts, and tests.
- `frontend/` — React + Vite storefront and admin interface.
- `ARCHITECTURE.md` — detailed system design and request/data flows.
- `PROJECT.md` — setup, configuration, verification, and operational guidance.
- `TREE_WITH_DESCRIPTIONS.md` — source-code map and runtime boundaries.

## Local development

### Requirements

- Node.js 22+
- npm
- PostgreSQL 16 or compatible

### Setup

1. Clone the repository.
2. Copy the environment templates:

   ```powershell
   Copy-Item backend/.env.example backend/.env
   Copy-Item frontend/.env.example frontend/.env
   ```

3. Configure PostgreSQL in `backend/.env`. Set a unique JWT secret (at least 32 characters) and a strong `ADMIN_BOOTSTRAP_PASSWORD`. Do not use template values in production.
4. Set `VITE_API_URL` in `frontend/.env` to the backend API origin or configured same-origin API path.
5. Install dependencies:

   ```powershell
   npm install --prefix backend
   npm install --prefix frontend
   ```

6. Start the backend and frontend in separate terminals:

   ```powershell
   npm run dev --prefix backend
   npm run dev --prefix frontend
   ```

Default local addresses:
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

Health endpoints: `/health` and `/api/health`.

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

The PostgreSQL smoke test must target a disposable test database, never production.

## Security

- Keep real environment files out of Git.
- Use unique secrets and bootstrap credentials per environment.
- Do not commit runtime uploads, customer/staff media, database exports, or backup archives.
- Restrict production CORS origins to the actual frontend origins.
- Rotate the bootstrap admin password after initial setup.

See [PROJECT.md](PROJECT.md) for the full local workflow and [ARCHITECTURE.md](ARCHITECTURE.md) for implementation details.
