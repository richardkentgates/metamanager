# Architecture

This document describes the server-side components of the Metamanager system: the daemons, systemd services, and how they interact with the WordPress plugin.

## Design Principles

| Principle | In practice |
|-----------|-------------|
| **OS executes, PHP coordinates** | Daemons are bash scripts that poll the WordPress database via WP-CLI for jobs. They claim and finish jobs through `MM_DB` methods. |
| **DB is the contract** | Both the plugin and daemons agree on three dedicated DB tables. The plugin inserts job rows; daemons claim, process, and finish rows via WP-CLI. |
| **Atomic ownership** | `MM_DB::claim_next_job()` uses an atomic UPDATE to prevent two daemons from processing the same row. |
| **Safe defaults** | Daemons write PID files for health checks. systemd provides process supervision and restart-on-failure; concurrency is throttled by MAX_CONCURRENT. |
| **Plugin coupling via WP-CLI** | Daemons interact with WordPress only through `wp eval` calls to `MM_DB` methods. No direct file or database access. |

---

## Directory Layout

```
metamanager/
├── daemons/
│   ├── daemon-common.sh              Shared functions (claim, finish, gating)
│   ├── metamanager-compress-daemon.sh
│   ├── metamanager-meta-daemon.sh
│   └── metamanager-webp-daemon.sh
├── debian/                           .deb packaging
├── docs/
├── JOB_QUEUE_SPEC.md                 Cross-repo contract
└── metamanager-install.sh            Server installer
```

## Runtime Files

```
wp-content/metamanager-jobs/
├── compress-daemon.pid    PID file for compress daemon
├── meta-daemon.pid        PID file for meta daemon
├── webp-daemon.pid        PID file for WebP daemon
├── compress-status.json   Daemon status (queue depth, last completed)
├── meta-status.json       Daemon status (queue depth, last completed)
└── webp-status.json       Daemon status (queue depth, last completed)
```

## Job Queue Tables

| Table | Queue | Daemon |
|-------|-------|--------|
| `wp_mm_webp_queue` | WebP generation | `metamanager-webp-daemon` |
| `wp_mm_compress_queue` | Lossless compression | `metamanager-compress-daemon` |
| `wp_mm_meta_queue` | Metadata embedding | `metamanager-meta-daemon` |

## Processing Flow

```
1. Plugin inserts job row (status=pending)
2. Daemon polls DB every 60s, claims row (status=processing)
3. Daemon processes file (jpegtran/optipng/cwebp/ffmpeg/ExifTool)
4. Daemon finishes row (status=completed or failed)
```

- **Atomic claim**: `UPDATE ... SET status='processing' WHERE status='pending' AND id=?`
- **Gating**: Processing pauses while GCM busy state or MXRoute pending mail is present
- **Error handling**: Failed jobs marked `status='failed'` with `details` JSON

## OS Dependencies

`jq`, `libimage-exiftool-perl`, `libjpeg-turbo-progs`, `optipng`, `libwebp-tools`, `ffmpeg`, `libavif-bin` (optional, for AVIF)
