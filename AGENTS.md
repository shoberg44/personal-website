# AGENTS.md

Instructions for all AI coding agents (Claude Code, Cursor, Codex, Antigravity, and other harnesses) working in this repository.

## Architecture Reference

- Read [docs/overview/architecture.md](docs/overview/architecture.md) before proposing or implementing changes.
- Keep all new services, routes, and frontend modules aligned with the documented structure and access tiers (`public`, `family`, `admin`).

## Human Approval First

1. **Plan before acting:** Before creating new services, changing architecture, adding dependencies, or modifying auth/RBAC/infrastructure files, present a concise plan and wait for explicit human approval.
2. **Ask on ambiguity:** If requirements, stack choices, or security boundaries are unclear, ask the user rather than assuming.
3. **No silent privilege or security changes:** Never weaken RBAC checks, expose internal Docker/host sockets, or make private family/admin endpoints or assets public without explicit approval.
4. **Keep changes scoped:** Only modify files directly relevant to the approved task. Do not refactor unrelated code or alter existing documentation unless requested.
