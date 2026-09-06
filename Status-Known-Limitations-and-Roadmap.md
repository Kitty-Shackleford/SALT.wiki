# Status, Known Limitations, and Roadmap

> **CONFIRMED:** Verified against public STABLE revision [`d42d2c7157eae71fb9dd8850a2d19704766d9756`](https://github.com/Kitty-Shackleford/SALT/tree/d42d2c7157eae71fb9dd8850a2d19704766d9756). This page records durable public product constraints, not private engineering findings or an issue backlog.

## Current status

- **IMPLEMENTED:** full web-dashboard and Discord-bot deployment backed by PostgreSQL.
- **IMPLEMENTED:** bot-only deployment for Discord workflows without browser administration.
- **IMPLEMENTED:** guild- and exact-server-scoped authorization with centralized capability checks for current protected paths.
- **IMPLEMENTED:** Nitrado service discovery and management, log synchronization, Discord status/feed workflows, mission-file tooling, player services, economy/community systems, and optional GitHub/AI integrations as described by the public README.
- **IMPLEMENTED:** user-owned GitHub Actions automation kit version 1 with read-only dashboard discovery.

Feature availability can depend on operator role, exact-server assignment, linked identity and active membership, feature flags, DayZ platform, Nitrado service configuration, and optional provider credentials.

## Known limitations

### Legacy database conversion

**Status: CONFIRMED LIMITATION.** Legacy Schema V1 databases are detected, but automatic conversion is intentionally blocked because the historical redesign migration was not data-safe on PostgreSQL. Preserve a verified backup and use a separately validated import process. Do not bypass the guard.

### Radar freshness

**Status: CONFIRMED LIMITATION.** Radar observations are derived from synchronized ADM logs, so they are historical and depend on log availability and synchronization freshness. They are not live GPS.

### GitHub Actions validation scope

**Status: CONFIRMED LIMITATION.** Automation kit version 1 checks XML/JSON syntax and well-formedness. It does not claim semantic DayZ Central Economy validation.

### Workflow dispatch

**Status: CONFIRMED DESIGN BOUNDARY.** The dashboard exposes read-only workflow and run discovery but does not dispatch GitHub Actions workflows. Replay-safe dispatch would require explicit authorization, allow-listed operations, durable idempotency, audit records, and provider-result readback.

### Bot-only mode

**Status: CONFIRMED LIMITATION.** Bot-only deployments do not provide the web dashboard, Discord OAuth, or browser-only administration pages.

## Roadmap policy

- Active work belongs in [GitHub Issues](https://github.com/Kitty-Shackleford/SALT/issues).
- Published milestones and release notes belong in [GitHub Releases](https://github.com/Kitty-Shackleford/SALT/releases).
- A proposal is not a commitment and is never permission to implement or publish it.
- New roadmap entries must be labeled `PLANNED`, `PROPOSED`, `UNDER INVESTIGATION`, `REJECTED`, or `IMPLEMENTED`.
- Private TESTING behavior is not public STABLE behavior until it has been deliberately promoted, tested, reviewed, and published.

## Evidence and maintenance

When documentation conflicts with source, record `WIKI DRIFT DETECTED`, cite both statements, and correct the Wiki deliberately. Do not silently change source to match stale prose. Reverify this page against the current public revision whenever a release changes a listed capability or limitation.
