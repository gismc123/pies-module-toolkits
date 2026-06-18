# TASK_001: Docker Compose Service Definition

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Infrastructure
**Priority**: Critical
**Estimated Effort**: 2–3 hours
**Depends On**: None

---

## Description

Define the complete Docker Compose configuration for the "Your Best Self" application. The stack is fully self-hosted: a React/Vite frontend served by nginx, and a PocketBase backend (auth + SQLite database). nginx proxies PocketBase routes so everything is reachable through a single port (903), which Cloudflare tunnels to https://pies.nexmolab.us.

## Implementation Notes

**`docker-compose.yml`** (production):
- Service: `frontend` — nginx serves the built React app and proxies PocketBase routes
  - Port mapping: `903:80` (host port 903 → nginx port 80; Cloudflare proxies port 903 to https://pies.nexmolab.us)
  - Depends on: `pocketbase`
- Service: `pocketbase` — PocketBase binary serving auth + SQLite database
  - Not exposed on host (internal only); nginx proxies to it
  - Volume: `pb_data:/pb/pb_data` (persistent SQLite + uploads)

**`docker-compose.dev.yml`** (development override):
- Service: `frontend` — Vite dev server with hot reload
  - Port: `5173:5173`
  - Volume mount: `./frontend/src:/app/src` (live reload without rebuilds)
- Service: `pocketbase` — PocketBase dev instance
  - Port: `8090:8090` (accessible directly at localhost:8090 for admin UI setup)

**`frontend/Dockerfile`**:
- Stage 1 (`builder`): `node:20-alpine`, `npm ci`, `npm run build` → `/app/dist`
- Stage 2 (`runner`): `nginx:alpine`, copy dist, copy `nginx.conf`

**`pocketbase/Dockerfile`**:
- `FROM alpine:3.19`
- Download PocketBase binary for linux/amd64 from GitHub releases
- `EXPOSE 8090`
- `CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8090", "--dir=/pb/pb_data"]`

**`frontend/nginx.conf`**:
- Proxy `/api/` → `http://pocketbase:8090/api/` — PocketBase REST API
- Proxy `/_/` → `http://pocketbase:8090/_/` — PocketBase admin UI
- `try_files $uri $uri/ /index.html` — SPA routing fix (React Router), applied after proxy rules
- Gzip compression for JS/CSS/HTML
- Cache headers: immutable for `assets/` (hashed filenames), no-cache for `index.html`
- Headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`

**`.env.example`** (root level — document all required vars):
```
VITE_POCKETBASE_URL=http://localhost:8090
VITE_APP_NAME=Your Best Self
```
In production, set `VITE_POCKETBASE_URL=https://pies.nexmolab.us` — nginx proxies `/api/` on the same domain so no cross-origin issues.
Never commit `.env` — ensure `.gitignore` excludes it.

## UX & Content Notes

No user-facing impact. This is pure infrastructure.

## Acceptance Criteria

- [ ] `docker-compose -f docker-compose.yml -f docker-compose.dev.yml up` starts Vite dev server at `localhost:5173` and PocketBase admin UI at `localhost:8090/_/`
- [ ] `docker-compose up` builds and serves the production build at `localhost:903`
- [ ] PocketBase admin UI is accessible at `localhost:903/_/` in production
- [ ] SPA routing works: navigating to `/physical/assessment` directly doesn't 404
- [ ] API calls to `/api/` are proxied correctly to PocketBase (verify in browser network tab)
- [ ] PocketBase data persists across container restarts (pb_data volume survives `docker-compose down`)
- [ ] Gzip is confirmed on production build (check response headers)
- [ ] `.env.example` documents all environment variables with descriptions
- [ ] `.env` is in `.gitignore`

## Source Reference

Architecture decision: fully self-hosted stack (nginx + PocketBase) eliminates all external service dependencies. PocketBase provides SQLite, auth, and a REST API in a single binary — no separate database server needed.
