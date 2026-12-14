# Architecture Overview

High-level system architecture and dataflow for the personal website. Detailed stack, tooling, and operational decisions live in deticated directories under /docs.

## 1. System Boundaries & Access Tiers

1. **Public:** Portfolio and personal landing pages. No authentication required.
2. **Private (`family`):** Authenticated family-only area (shared media, tools, notes).
3. **Ultra-Private (`admin`):** Owner-only server dashboard for viewing live server states, webhook feeds, and triggering scoped server actions.

- **Scale target:** Dozens of users, running on rented cloud compute via Docker.
- **Repository strategy:** Monorepo for core website services (`apps/web`, `services/api`, `infra/caddy`), with separate repositories for major independent domains (e.g., personal cloud storage, smart home controller) connected via a shared Docker network or API/webhooks.

## 2. High-Level Dataflow

```text
Cloudflare (DNS / CDN / optional Zero Trust Access)
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Rented Compute (Docker Compose)                         │
│                                                          │
│  [ proxy ] ──┬── /         ──► [ web ] (Svelte + Vite)   │
│  (Caddy)     └── /api/*    ──► [ api ] (Core Backend)    │
│                                    │                     │
│                    ┌───────────────┼───────────────┐     │
│                    ▼               ▼               ▼     │
│                [ db ]      [ worker / hooks ]  [ agent ] │
│             (PostgreSQL)    (async jobs /      (isolated │
│                              media / cron)      server   │
│                                                 metrics) │
└──────────────────────────────────────────────────────────┘
       ▲
       │  (Shared Docker network / API / Webhooks)
       ▼
[ Separate-Repo Services ] (e.g., Cloud Storage, Smart Home)
```

- **Ingress & Routing (`proxy`):** Caddy terminates public traffic and routes `/` to `web` and `/api/*` to `api` so browser sessions and cookies remain same-origin.
- **Frontend (`web`):** Svelte + TypeScript + Vite SPA communicating with `api` over HTTP and real-time streams.
- **Core Backend (`api`):** Starts as an unopinionated health-check stub (`GET /api/health`). As it grows, it owns auth/session verification, server-side RBAC (`public`, `family`, `admin`), webhook ingestion (`POST /api/webhooks/:source`), and live state streaming (`GET /api/events` via SSE/WebSockets).
- **Database (`db`):** PostgreSQL for users, roles, application state, webhook logs, and audit trails.
- **Future Sidecars (`worker`, `agent`):** Isolated internal-only containers added when async jobs or host/container telemetry are needed, keeping privileged host access separate from the internet-facing `api`.

## 3. Security & Asset Flow

- **RBAC:** Enforced server-side on every API route, realtime stream, and protected asset request.
- **Edge Protection:** Cloudflare DNS proxy for public caching; optional **Cloudflare Access (Zero Trust)** in front of `/admin` routes.
- **Large Media Assets:** Stored in private object storage (e.g., **Cloudflare R2**). Private family assets are never exposed on public CDN URLs; `api` issues short-lived pre-signed URLs (or proxies streams) after verifying the user's session.

## Related Docs

- [Frontend Decisions](frontend.md)
- [Infrastructure & Container Decisions](infrastructure.md)
