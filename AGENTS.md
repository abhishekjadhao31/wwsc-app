# AGENTS.md

## Cursor Cloud specific instructions

### Product overview
WWSC (World Wide Surgical Cotton Management System) is a single Next.js 15 application (App Router + Turbopack) that serves both the React frontend and REST API routes. It manages invoices, quotations, and product items for a surgical cotton business with Indian GST tax calculations. See `SETUP.md` for API endpoint documentation.

### Required services
| Service | Purpose | How to start |
|---------|---------|-------------|
| MongoDB 7.0 | Data store for all entities | `mongod --dbpath /tmp/mongodb/data --port 27017 --bind_ip 127.0.0.1 --fork --logpath /tmp/mongodb/mongod.log` |
| Next.js dev server | Frontend + API | `npm run dev` (port 3000) |

### Environment variables
Copy from `SETUP.md` into `.env.local`. The only required variable is `MONGODB_URI=mongodb://localhost:27017/wwsc-app`.

### Common commands
- **Install deps**: `npm install --legacy-peer-deps` (peer dep conflicts require this flag)
- **Lint**: `npm run lint`
- **Build**: `npm run build`
- **Dev server**: `npm run dev`
- **Health check**: `curl http://localhost:3000/api/health`

### Non-obvious gotchas
- `npm install` without `--legacy-peer-deps` fails due to peer dependency conflicts between React 19 and some type packages. Always use the flag.
- MongoDB must be running before starting the dev server; otherwise all API routes return 500 errors. The health endpoint (`/api/health`) will report `database: "connected"` when MongoDB is reachable.
- The build command uses Turbopack (`next build --turbopack`). 
- There are no automated tests in the repository.
