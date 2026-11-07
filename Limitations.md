# Limitations

## Introduction

Laravex is a faithful Elixir port of the Laravel developer experience, but it is not a full reimplementation of every Laravel subsystem. The configuration files mirror Laravel's structure so that moving from one to the other is familiar, but the underlying driver implementations cover only the most portable options. This page documents exactly what is supported and what is not, so you can make informed architectural decisions before building.

> **This page reflects the current source.** Each "Supported" assertion is verified against `lib/laravex/` — not aspirational. Unsupported drivers raise `ArgumentError` at runtime if configured, with a clear message pointing to the supported alternatives.

---

## Database

The database layer uses the `sqlite3` CLI tool directly (no Ecto, no Hex database drivers). The connection module is `Laravex.Database.Connection`.

| Driver / Connection | Status | Notes |
|---|---|---|
| **SQLite** | ✅ Supported | Via `sqlite3` CLI on `PATH`; `DB_CONNECTION=sqlite` |
| MySQL / MariaDB | ❌ Not implemented | Config key exists; raises if used |
| PostgreSQL | ❌ Not implemented | Config key exists; raises if used |
| SQL Server | ❌ Not implemented | Config key exists; raises if used |
| Redis (database) | ❌ Not available | No Redis client; config key only |

The default database file is `database/database.sqlite`. Override with `DB_DATABASE=/path/to/file.sqlite` in `.env`.

---

## Cache

Cache is managed by `Laravex.Cache.Manager`. The supported drivers match Laravel's file-system-friendly options.

| Driver | Status | Env var |
|---|---|---|
| **array** | ✅ Supported | `CACHE_STORE=array` |
| **file** | ✅ Supported | `CACHE_STORE=file` |
| **database** | ✅ Supported | `CACHE_STORE=database` |
| Redis | ❌ Not implemented | No Redis client |
| Memcached | ❌ Not implemented | No Memcached client |
| DynamoDB | ❌ Not implemented | No AWS SDK |
| Octane | ❌ Not available | No Octane equivalent |

Default: `CACHE_STORE=database` (falls back to `array` if `cache` table is missing).

**Available API:** `Laravex.Cache.Manager.put/3`, `get/2`, `forget/1`, `flush/0`, `remember/3`.

---

## Session

Sessions are managed by `Laravex.Session.Store`. ETS is always used as a request-local cache; persistence is driver-dependent.

| Driver | Status | Env var |
|---|---|---|
| **file** | ✅ Supported | `SESSION_DRIVER=file` |
| **database** | ✅ Supported | `SESSION_DRIVER=database` |
| cookie | ❌ Not implemented | — |
| Redis | ❌ Not implemented | No Redis client |
| DynamoDB | ❌ Not implemented | No AWS SDK |

Default: `SESSION_DRIVER=database`. Sessions expire after `SESSION_LIFETIME` minutes (default 120). Garbage collection runs probabilistically (`session.lottery = [2, 100]`).

---

## Mail

Mail is handled by `Laravex.Mail.Mailer`.

| Driver | Status | Env var |
|---|---|---|
| **log** | ✅ Supported | `MAIL_MAILER=log` — writes to the application log |
| **array** | ✅ Supported | `MAIL_MAILER=array` — for testing; accessible via `Mailer.sent/0` |
| SMTP | ❌ Not implemented | No SMTP client |
| AWS SES | ❌ Not implemented | No AWS SDK |
| Postmark | ❌ Not implemented | No HTTP client driver |
| Resend | ❌ Not implemented | No HTTP client driver |
| Sendmail | ❌ Not implemented | No sendmail wrapper |

Default: `MAIL_MAILER=log`. To test mail without sending, call `Laravex.Mail.Mailer.fake/0` and assert with `Laravex.Mail.Mailer.assert_sent/1`.

---

## File Storage

Storage is handled by `Laravex.Filesystem.Storage`.

| Driver | Status | Env var |
|---|---|---|
| **local** | ✅ Supported | `FILESYSTEM_DISK=local` |
| S3 | ❌ Not implemented | No AWS SDK; raises `ArgumentError` if configured |
| FTP / SFTP | ❌ Not available | — |
| Cloudflare R2 | ❌ Not available | — |

Default: `FILESYSTEM_DISK=local`. The public disk (`public/`) maps to `storage/app/public`; run `./artisan storage:link` to expose it via `/storage`.

**Available API:** `put/4`, `get/2`, `exists?/2`, `delete/2`, `size/2`, `copy/3`, `move/3`, `files/2`, `delete_directory/2`, `store/3`, `url/2`, `path/2`, `download/2`.

---

## Queue

Jobs are dispatched through `Laravex.Queue.Worker`.

| Driver | Status | Env var |
|---|---|---|
| **sync** | ✅ Supported | `QUEUE_CONNECTION=sync` — runs job immediately in-process |
| **database** | ✅ Supported | `QUEUE_CONNECTION=database` — persists to `jobs` table (SQLite) |
| **deferred** | ✅ Supported | `QUEUE_CONNECTION=deferred` — in-memory ETS, processed asynchronously |
| Redis | ❌ Not implemented | No Redis client |
| AWS SQS | ❌ Not implemented | No AWS SDK |
| Beanstalkd | ❌ Not implemented | No Beanstalkd client |

Default: `QUEUE_CONNECTION=database`.

---

## Broadcasting

Events are broadcast via `Laravex.Broadcasting.Broadcaster`.

| Driver | Status | Env var |
|---|---|---|
| **log** | ✅ Supported | `BROADCAST_CONNECTION=log` |
| **null** | ✅ Supported | `BROADCAST_CONNECTION=null` |
| **array** | ✅ Supported | `BROADCAST_CONNECTION=array` — for testing |
| Reverb | ❌ Not implemented | No WebSocket server |
| Pusher | ❌ Not implemented | No Pusher client |
| Ably | ❌ Not implemented | No Ably client |

---

## Logging

Logging is handled by `Laravex.Log.Logger`.

| Driver | Status |
|---|---|
| **single** | ✅ Supported — single log file |
| **daily** | ✅ Supported — date-rotated files |
| **monthly** | ✅ Supported — month-rotated files |
| **stderr** | ✅ Supported — writes to standard error |
| **errorlog** | ✅ Supported — Erlang error logger |
| **null** | ✅ Supported — discards all output |
| Slack | ❌ Not implemented |
| Syslog | ❌ Not implemented |
| Papertrail | ❌ Not implemented |
| Fluentd / Logtail | ❌ Not available |

---

## Notifications

Notifications are sent via `Laravex.Notifications.Notifier`. Channels are dispatched based on the `via/1` callback on the notification module.

| Channel | Status |
|---|---|
| **mail** | ✅ Via `Laravex.Mail.Mailer` (log/array only) |
| **database** | ✅ Stored in `notifications` table (SQLite) |
| **log** | ✅ Written to application log |
| **broadcast** | ✅ Via `Laravex.Broadcasting.Broadcaster` (log/null/array) |
| Slack | ❌ Not implemented |
| Vonage (SMS) | ❌ Not implemented |
| Telegram | ❌ Not available |

---

## Other Unsupported Features

| Feature | Status | Notes |
|---|---|---|
| Redis | ❌ Not available | No Redis client across any subsystem |
| WebSockets / Reverb | ❌ Not available | Real-time push not supported |
| Horizon | ❌ Not available | No Laravel Horizon equivalent |
| Telescope | ❌ Not available | No debug assistant |
| Octane | ❌ Not available | Laravex runs as a native OTP application |
| Deferred provider loading | ❌ Not implemented | All providers boot eagerly at startup |
| MySQL / PostgreSQL | ❌ Not implemented | SQLite only |
| Eloquex relationships (all) | ⚠️ Partial | See [[Eloquex-Relationships]] |
| Multi-tenancy / multi-DB | ❌ Not available | Single SQLite connection |
| Rate limiting (Redis-backed) | ❌ Not available | In-process only |

---

## Summary

If you need any of the unsupported drivers, you have three options:

1. **Implement a driver** — most subsystems are small GenServers with a clear `@supported_drivers` guard. Adding a new driver means extending `handle_call/3` and updating the guard.
2. **Use an external service** — call a third-party API directly from your application code.
3. **Migrate to full Laravel** — Laravex's config structure mirrors Laravel's, so moving configuration values is straightforward.

See [[Deployment]] for guidance on running Laravex in production within these constraints.
