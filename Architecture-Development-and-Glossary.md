# Architecture, Development, and Glossary

> **CONFIRMED:** Verified against public STABLE revision [`d42d2c7157eae71fb9dd8850a2d19704766d9756`](https://github.com/Kitty-Shackleford/SALT/tree/d42d2c7157eae71fb9dd8850a2d19704766d9756).

## Runtime architecture

```text
Discord users ──► Discord bot ──────────────┐
                    │                       │
Web users ─────► Express dashboard          ├──► PostgreSQL
                    │                       │
                    └──► Nitrado / GitHub ──┘
```

The backend and bot are separate Node.js processes with separate dependency manifests. They coordinate through PostgreSQL rather than calling each other over HTTP. The frontend is vanilla JavaScript and compiled Tailwind CSS served by Express.

The backend entry point initializes PostgreSQL, creates the Express application, listens, and starts scheduled/background work. Express composition is under `src/app/`; route handlers delegate durable business behavior to services. Middleware order is security-sensitive: sessions and Passport precede authorization and CSRF, and privileged HTML is served through guarded routes rather than unrestricted static delivery.

PostgreSQL is the authoritative persistent store. The database adapter returns row arrays directly; native `pg` pools/clients return `{ rows }`. Migrations are incremental and recorded in `schema_migrations`.

## Repository structure

- `server.js`, `src/app/` — backend bootstrap and Express composition
- `routes/`, `middleware/`, `services/`, `utils/` — HTTP boundaries and shared business logic
- `bot/` — separate Discord process and dependency boundary
- `db/` — schema, adapter, and migrations
- `workers/`, `scheduler.js` — background processing and schedules
- `public/`, `styles/` — browser assets and Tailwind source
- `scripts/` — tests, checks, local tooling, and maintenance commands
- `templates/dayz-server-automation/` — optional user-owned automation kit

## Authorization and integrity decisions

- Authorization binds actor → approved guild → exact server/resource and fails closed.
- Internal server ID is the dashboard authorization key; the Nitrado service ID is provider metadata.
- Provider credentials remain server-side and are never serialized to clients.
- Background jobs persist canonical guild/server identities and revalidate them before consequential work.
- Capability checks are allow-listed; role rank alone must not create new privileges.
- External writes are not blindly retried.
- Financial and other multi-row mutations require transactional, exact-value handling and auditable outcomes.

See the [multi-tenant authorization architecture](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/docs/multi-tenant-authorization.md).

## Development workflow

Before changing code:

1. read relevant source and trace definitions and usages;
2. search for an existing utility or pattern;
3. prefer reuse, then extension, then a focused refactor, and create only when necessary;
4. keep changes scoped to one coherent purpose;
5. preserve backend/bot dependency boundaries and tenant authorization invariants.

Canonical checks:

```bash
npm test
npm run lint
npm run build:css
npm run security:audit
npm audit
npm audit --prefix bot
```

Use the smallest focused checks while developing, then run the canonical suite before proposing publication. Contributions should follow [CONTRIBUTING.md](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/CONTRIBUTING.md).

## Glossary

- **Guild:** Discord community and tenant boundary.
- **Server ID:** internal PostgreSQL server identifier and authorization key.
- **Platform server ID / service ID:** Nitrado's identifier for a hosted service; provider metadata.
- **Player:** human-level record that can own multiple platform identities.
- **Identity:** Xbox, PlayStation, or Steam account belonging to a player.
- **Linked account:** ownership relationship between a Discord user and a platform identity.
- **Server membership:** active authorization association with one exact server; historical activity alone does not imply it.
- **ADM / RPT:** DayZ administrative and runtime log formats used for synchronized operational observations.
- **CE:** DayZ Central Economy.
- **Provider mutation:** state-changing request to an external service such as Nitrado or GitHub.
- **Configured:** declared in current configuration.
- **Runtime-observed:** evidenced by provider state or synchronized logs.
- **Derived:** computed from confirmed inputs.
- **Unknown:** not established by the available evidence.
