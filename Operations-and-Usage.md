# Operations and Usage

> **CONFIRMED:** Verified against public STABLE revision [`d42d2c7157eae71fb9dd8850a2d19704766d9756`](https://github.com/Kitty-Shackleford/SALT/tree/d42d2c7157eae71fb9dd8850a2d19704766d9756).

## Operating model

S.A.L.T. is multi-tenant. Every consequential operation must resolve the authenticated actor to an approved Discord guild and then to the exact DayZ server or resource. A client-provided identifier selects a candidate resource; it does not prove authorization.

Use the least-privileged role that supports the task:

- platform administrator for global dashboard maintenance;
- guild owner/admin for guild setup and server registration;
- exact-server admin or moderator for assigned operational capabilities;
- linked player identity plus active server membership for player-scoped features.

Unknown, disabled, mismatched, or ambiguous resources fail closed. Multiple-server guilds require explicit server selection rather than a silent first-server fallback.

## Common operator workflow

1. Connect the guild's Nitrado account through the authenticated dashboard or private Discord interaction.
2. Discover services owned by that verified Nitrado account.
3. Register and enable only the intended DayZ server.
4. Configure Discord status, feed, and moderation channels.
5. Assign exact-server roles and choose an account-link policy.
6. Enable only the feature flags the community uses.
7. Confirm status and log synchronization before enabling dependent feeds or analytics.

Server operations include status inspection, player and activity views, start/stop/restart controls, scheduled tasks, log synchronization, mission-file workflows, backups, and administrative console access. Availability depends on role, feature flags, platform, and provider configuration.

## External integrations

### Nitrado

Nitrado credentials are validated, bound to a guild and provider account, encrypted at rest, and retained server-side. Registered services must belong to that bound account. Provider credentials and raw integration configuration are never returned to browsers.

### GitHub and AI providers

An approved operator can connect a restricted GitHub token for repository-backed suggestions and read-only workflow discovery. Personal OpenAI-compatible provider credentials and supported Copilot credentials are also stored server-side and encrypted at rest.

Only idempotent external reads receive bounded automatic retries. Writes are not blindly retried. Errors returned to clients omit upstream bodies, credentials, headers, stack traces, and connection details.

See [Nitrado and GitHub integrations](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/docs/EXTERNAL_INTEGRATIONS.md).

## User-owned GitHub Actions kit

The optional kit under `templates/dayz-server-automation/` runs in the server owner's repository and calls Nitrado directly. The dashboard is an optional read-only consumer, not a runtime dependency.

Version 1 supports status collection, bounded JSONL history, XML/JSON well-formedness checks, expiring backup artifacts for configured paths, a machine-readable manifest, and an optional static Pages view.

**CONFIRMED LIMITATION:** version 1 validates XML/JSON syntax and well-formedness; it does not claim semantic Central Economy validation. Platform-triggered workflow dispatch is also intentionally absent.

Keep the automation repository private by default. Backup artifacts can contain sensitive configuration and must never be published or committed. Review all generated data before enabling public Pages.

See the [automation kit reference](https://github.com/Kitty-Shackleford/SALT/blob/d42d2c7157eae71fb9dd8850a2d19704766d9756/docs/GITHUB_ACTIONS_AUTOMATION_KIT.md).

## Operational safety

- Test provider mutations on a non-production server first.
- Verify the selected guild and exact server before every mutation.
- Back up before migrations or consequential mission-file changes.
- Treat raw logs, backups, mission files, player identifiers, positions, and administrative activity as potentially sensitive.
- Do not expose the backend port directly to the internet.
- Use structured application logs without printing credentials or provider response bodies.
- A provider failure does not necessarily mean the dashboard itself is unhealthy; inspect the returned integration category and server logs.
