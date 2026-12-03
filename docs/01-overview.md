# Overview

Metamanager Server provides OS-level daemons, systemd services, and Debian packaging for the [Metamanager WordPress plugin](https://github.com/richardkentgates/metamanager-plugin).

## Architecture at a Glance

```
WordPress (PHP)                     OS (Bash daemons)
────────────────                    ─────────────────────────────────────
Upload / scan / edit media file
(image, video, audio, PDF)
       │
       ├── On upload or scan: enqueue_import_job() inserts an
       │   'import' row — daemon reads embedded tags (EXIF/IPTC/
       │   XMP, ID3, QuickTime, Vorbis, GPS) and returns them
       │   as JSON. WP-Cron applies to WP fields, never overwrites.
       │
       ▼
Insert job row into DB              Daemon polls database every 60s
  wp_mm_webp_queue                         │
  wp_mm_compress_queue              ◄──────┘
  wp_mm_meta_queue                         │
                                          ▼
                                   Claim job (status → processing)
                                   Process file:
                                     jpegtran / optipng / cwebp  (image compression)
                                     ffmpeg                       (video remux)
                                     ExifTool                     (metadata — all types)
                                          │
                                          ▼
                                   Update row (status → completed / failed)
                                          │
WP-Cron (every 60s)        ◄─────────────┘
reads job history,
updates dashboard
       │
       ▼
History table updated
(Metamanager → Dashboard)
```

## Key Concepts

- **Database is the contract** — Plugin inserts job rows, daemons claim/process/update them
- **DB polling** — Daemons poll their queue table every 60 seconds for pending jobs
- **Atomic claim** — `UPDATE ... SET status='processing' WHERE status='pending'` prevents double-processing
- **Three independent queues** — WebP, Compression, Metadata each have their own table and daemon
- **No plugin coupling** — Daemons only care about the database

## Components

| Component | Purpose |
|-----------|---------|
| `metamanager-compress-daemon.sh` | Lossless image/video compression |
| `metamanager-meta-daemon.sh` | Metadata read/write via ExifTool |
| `metamanager-webp-daemon.sh` | WebP generation via cwebp |
| `metamanager-install.sh` | Server installer (deps, systemd, setup) |
| `debian/` | `.deb` packaging for apt distribution |

## Job Queue Tables

| Table | Queue | Daemon |
|-------|-------|--------|
| `wp_mm_webp_queue` | WebP generation | `metamanager-webp-daemon` |
| `wp_mm_compress_queue` | Lossless compression | `metamanager-compress-daemon` |
| `wp_mm_meta_queue` | Metadata embedding | `metamanager-meta-daemon` |

## Further Reading

- [Installation](02-installation.md)
- [Daemon Reference](03-daemon-reference.md)
- [systemd Services](04-systemd.md)
- [Job Queue Contract](05-job-queue.md)
- [Troubleshooting](06-troubleshooting.md)
