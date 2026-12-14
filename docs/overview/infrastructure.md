# Infrastructure & Container Decisions

## Monorepo & Multi-Repo Boundaries

- **Monorepo (`personal-website`):** Houses `apps/web`, `services/api`, and `infra/caddy` alongside root Docker Compose files.
- **Separate Repositories:** Major independent domains (e.g., personal cloud storage, smart home controller) live in their own repos and connect to this system over an external-attachable Docker network (`platform-net`) or authenticated HTTP/webhook APIs.

## Container Roles

- **`proxy` (Caddy):** Single entry point on `:80` (and `:443` in production with automatic HTTPS). Routes `/` to `web` and `/api/*` to `api`, and can easily add route blocks for future monorepo or external-repo services.
- **`web` (Svelte + Vite):**
  - *Production (`docker-compose.yml`):* Multi-stage build compiling static assets (`vite build`) served by lightweight Nginx.
  - *Development (`compose.dev.yml`):* Runs the Vite dev server (`vite --host 0.0.0.0 --port 5173`) with `./apps/web` bind-mounted for live Hot Module Replacement (HMR).
- **`api` (Core Backend):** Initialized as a minimal health-check stub (`GET /api/health`) with zero framework lock-in until the long-term backend stack is chosen.
- **`db` (PostgreSQL):** Official `postgres` Alpine image with a named `pgdata` volume and `pg_isready` healthcheck.

## Local Development Hot Reloading

- Running `docker compose -f docker-compose.yml -f compose.dev.yml up` swaps the production `web` container for the Vite dev server with `./apps/web` mounted into `/app`.
- Caddy automatically proxies WebSocket upgrades, so Vite HMR pushes `.svelte` and `.ts` edits straight to your browser while the containers stay running.
- An anonymous volume (`/app/node_modules`) isolates container dependencies from the host filesystem.
