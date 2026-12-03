# Job Queue

The plugin and daemons communicate through three dedicated database tables
(`wp_mm_webp_queue`, `wp_mm_compress_queue`, `wp_mm_meta_queue`). The plugin
inserts job rows; daemons claim, process, and finish rows via WP-CLI.

**The interface contract is `JOB_QUEUE_SPEC.md` (repo root)** — table schema,
job types, status lifecycle, trigger vocabulary, and tool invocations. An
identical copy lives in the plugin repo; the two must stay in sync. Do not
duplicate payload examples here.

## Job Lifecycle

1. **Plugin** inserts a row (`status=pending`) via `MM_DB::insert_job()`
2. **Daemon** claims the row (`status=processing`) via `MM_DB::claim_next_job()`
3. **Daemon** processes the file (ExifTool / jpegtran / cwebp / ffmpeg)
4. **Daemon** finishes (`status=completed` or `failed`) via `MM_DB::finish_job()`

## Job Queue Tables

| Table | Queue | Daemon | Job Types |
|-------|-------|--------|-----------|
| `wp_mm_webp_queue` | WebP generation | `metamanager-webp-daemon` | `webp` |
| `wp_mm_compress_queue` | Lossless compression | `metamanager-compress-daemon` | `compress` |
| `wp_mm_meta_queue` | Metadata embedding | `metamanager-meta-daemon` | `import`, `metadata` |

## Runtime Files

`wp-content/metamanager-jobs/` contains only operational files, not job queues:

```
├── compress-daemon.pid    PID file for compress daemon
├── meta-daemon.pid        PID file for meta daemon
├── webp-daemon.pid        PID file for WebP daemon
├── compress-status.json   Daemon status (queue depth, last completed)
├── meta-status.json       Daemon status (queue depth, last completed)
└── webp-status.json       Daemon status (queue depth, last completed)
```

## Queue Polling

Each daemon polls its queue table every 60 seconds:

```sql
SELECT * FROM wp_mm_compress_queue
WHERE status = 'pending'
ORDER BY submitted_at ASC, id ASC
LIMIT 1
```

Atomic claim prevents double-processing:

```sql
UPDATE wp_mm_compress_queue
SET status = 'processing'
WHERE id = ? AND status = 'pending'
```

## See Also

- `JOB_QUEUE_SPEC.md` — full table schema and lifecycle
- [Daemon Reference](03-daemon-reference.md) — tool delegation and patterns
- [Troubleshooting](06-troubleshooting.md) — stuck job recovery
