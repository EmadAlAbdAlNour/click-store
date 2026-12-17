# Repository Tree

This is a maintained source-code map of the current Click Store repository. Generated files, local environment files, runtime uploads, database files, and backups are intentionally excluded.

```text
.
├── .gitignore
├── ARCHITECTURE.md
├── PROJECT.md
├── TREE_WITH_DESCRIPTIONS.md
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── scripts/
│   │   └── postgres-smoke.js
│   ├── src/
│   │   ├── db/
│   │   ├── middleware/
│   │   ├── modules/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   └── tests/
│       └── api-smoke.test.js
└── frontend/
    ├── .env.example
    ├── package.json
    ├── package-lock.json
    ├── public/
    ├── scripts/
    │   └── check-storefront-semantic.mjs
    ├── src/
    │   ├── app/
    │   ├── features/
    │   └── shared/
    ├── index.html
    ├── tailwind.config.js
    ├── vite.config.js
    └── vercel.json
```

## Runtime boundaries

| Path | Policy |
| --- | --- |
| `backend/.env`, `frontend/.env` | Local secrets; never commit |
| `backend/storage/uploads/` | Runtime media; keep outside Git |
| `frontend/dist/` | Generated production build |
| `**/node_modules/` | Installed dependencies |
| `_backups/`, `backups/` | Local backup archives; keep outside Git |
| `*.db`, `*.sqlite*`, `*.dump`, `*.sql`, `*.zip` | Local data/export artifacts; keep outside Git |
