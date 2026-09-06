# Installation and Configuration

> **CONFIRMED:** Verified against public STABLE revision [`d42d2c7157eae71fb9dd8850a2d19704766d9756`](https://github.com/Kitty-Shackleford/SALT/tree/d42d2c7157eae71fb9dd8850a2d19704766d9756).

## Requirements

For Docker deployment:

- Docker Engine with Docker Compose v2
- a Discord application and bot
- a Nitrado account with at least one DayZ service
- a Nitrado long-life API token for that account
- a trusted HTTPS reverse proxy for a production web deployment

For source development, use Node.js 22 (`>=22 <23`), npm, and PostgreSQL 15 or the supplied local Docker stack.

## Production installation

```bash
git clone https://github.com/Kitty-Shackleford/SALT.git
cd SALT
cp .env.example .env
```

Complete `.env` only on the deployment host. Never commit it or paste its contents into chat, issues, pull requests, screenshots, or logs.

Configure the Discord application and register each OAuth callback URL used by the dashboard or player portal. Use the matching public HTTPS origins in `DASHBOARD_URL` and `PLAYER_PORTAL_URL`.

Build and start the full application:

```bash
docker compose up -d --build backend bot
```

The Compose stack starts PostgreSQL and runs the one-shot database initializer before the backend and bot become available. The backend binds to `127.0.0.1:3000`; keep it behind the trusted reverse proxy rather than exposing it directly.

Register slash commands after installation and whenever command definitions change:

```bash
docker compose run --rm bot node deploy-commands.js
```

Then invite the bot, register the Nitrado token through the private `/register-token` interaction, sign in through Discord OAuth, enable only the intended services, and configure status/feed channels and access roles.

See the exact [production walkthrough](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/README.md#production-walkthrough).

## Bot-only mode

Set `DEPLOYMENT_MODE=bot`, then start the bot:

```bash
docker compose up -d --build bot
```

The web dashboard, browser administration pages, and Discord OAuth flows are unavailable in this mode.

## Local development

Install both dependency boundaries and generate an isolated local configuration:

```bash
npm ci
npm ci --prefix bot
npm run local:setup
npm run local:up
npm run local:commands
```

Useful commands:

```bash
npm run local:ps
npm run local:logs
npm run local:down
```

`local:setup` creates an ignored mode-`0600` `.env.local` and does not print generated secret values. Local mode still makes real provider calls when credentials are supplied, so use dedicated test accounts and disposable services.

## Upgrades and database safety

S.A.L.T. supports PostgreSQL only. Before an upgrade:

1. stop the backend and bot;
2. create and verify a PostgreSQL backup;
3. update the application and dependencies;
4. start the application and observe initialization logs;
5. run `npm run db:smoke-test`.

**CONFIRMED LIMITATION:** automatic conversion of legacy Schema V1 databases is intentionally disabled because the historical redesign migration was not data-safe on PostgreSQL. Do not bypass the guard. Use a separately validated import process with a verified backup.

See the [PostgreSQL migration guide](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/docs/MIGRATION.md).

## Secrets and least privilege

- Keep Discord, Nitrado, GitHub, AI-provider, session, encryption, and database credentials server-side.
- Prefer fine-grained GitHub tokens restricted to required repositories and permissions.
- Grant the Discord bot only permissions needed by enabled features.
- Generate separate values for session and encryption secrets.
- Never troubleshoot by printing tokens, cookies, authorization headers, decrypted values, or connection strings.
