# S.A.L.T. Wiki

**Server Administration & Logistics Toolkit**

> **CONFIRMED:** This Wiki describes public STABLE revision [`d42d2c7157eae71fb9dd8850a2d19704766d9756`](https://github.com/Kitty-Shackleford/SALT/tree/d42d2c7157eae71fb9dd8850a2d19704766d9756). Source code is the technical authority. Statements not verified against that revision are labeled `NEEDS REVIEW`.

S.A.L.T. is a self-hosted web dashboard and Discord bot for administering Nitrado-hosted DayZ servers on Xbox, PlayStation, Switch, and PC. It combines server operations, Discord automation, player services, mission-file tooling, analytics, and optional AI-assisted configuration workflows.

S.A.L.T. performs real provider and Discord actions. Start with dedicated test credentials and a non-production server whenever possible.

## Start here

- [[Installation and Configuration|Installation-and-Configuration]] — prerequisites, deployment, first-time setup, upgrades, and secrets handling.
- [[Operations and Usage|Operations-and-Usage]] — common operator workflows, integrations, and operational safety.
- [[Architecture, Development, and Glossary|Architecture-Development-and-Glossary]] — system boundaries, repository layout, contribution checks, and terminology.
- [[Status, Known Limitations, and Roadmap|Status-Known-Limitations-and-Roadmap]] — verified product status and durable limitations.

## Supported deployment modes

- **Full:** web dashboard, Discord bot, PostgreSQL, schedulers, and workers.
- **Bot-only:** Discord bot and database-backed bot features without the website or Discord OAuth pages.
- **Local development:** an isolated Compose project configured through `.env.local`.

## Documentation boundaries

- The [README](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/README.md) is the concise project front door and setup reference.
- This Wiki records durable knowledge about public STABLE; it is not a private-development mirror.
- [GitHub Issues](https://github.com/Kitty-Shackleford/SALT/issues) track active work.
- Git history and releases record what was actually published.
- Never post credentials, environment files, raw logs, player data, backups, mission configuration, or private infrastructure details in an issue or discussion.

## License and security

S.A.L.T. is licensed under AGPL-3.0-or-later. Review [SECURITY.md](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/SECURITY.md) before reporting a vulnerability; do not disclose sensitive security details publicly.
