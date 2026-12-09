# Daemon Reference

Job table schema and lifecycle live in `JOB_QUEUE_SPEC.md` (repo root) — the
cross-repo contract. This page covers what each daemon does.

All daemons poll the WordPress database via WP-CLI for jobs. They claim,
process, and finish rows through `MM_DB` methods. No file-based queues.

## Compression Daemon (`metamanager-compress-daemon.sh`)

Polls `wp_mm_compress_queue` for pending jobs. Processes JPEG, PNG, and video files.

### Tool Delegation

All tools run under `timeout 120`. Results replace the original only when
smaller — files are never made larger.

| Media type | Tool | Invocation |
|-----------|------|------------|
| JPEG | `jpegtran` | `-copy all -optimize -progressive` — lossless Huffman table reordering + progressive scan |
| PNG | `optipng` | `-o<optimize_level> -preserve -quiet` — lossless DEFLATE optimization (level 0–7 from the job, default 2) |
| WebP | `cwebp` | `-lossless -mt -quiet` — lossless WebP recompression |
| AVIF | `avifenc` | `--min 0 --max 0 --speed 6 --lossless` — lossless AVIF recompression (skipped with a warning if avifenc is absent) |
| Video (mp4 m4v mov avi mkv wmv webm ogv 3gp 3gpp 3g2 3gpp2 ts mts m2ts flv) | `ffmpeg` | `-c copy -map_metadata 0 -movflags +faststart` — lossless container remux (skipped if ffmpeg is absent) |

Other extensions: skipped, marked completed (nothing to do).

---

## Metadata Daemon (`metamanager-meta-daemon.sh`)

Polls `wp_mm_meta_queue` for pending jobs. Reads and writes metadata via ExifTool.

### Job Types

| Job type | Action |
|----------|--------|
| `import` | Read embedded tags via `exiftool -a -G1 -s -j` → result `embedded_tags` map (`"Group:Tag"` keys) |
| `metadata` | Write WordPress field values back to file tags via ExifTool → result JSON |

### Write-back format handling

The logical `metadata` payload (PascalCase keys) is mapped to ExifTool tags per
format category: image (EXIF+IPTC+XMP), mp3 (ID3), quicktime (MP4/MOV/M4A),
vorbis (OGG/FLAC), xmp_only (AVI/WAV/WMV/WMA/PDF). MKV/WebM/OGV are
read-only — embedding is skipped, job completes. The exact per-format tag
mapping is in `JOB_QUEUE_SPEC.md`.

---

## Common Patterns

| Pattern | Detail |
|---------|--------|
| DB polling | Each daemon polls its queue table every 60 seconds for pending jobs |
| Atomic claim | `UPDATE ... SET status='processing' WHERE status='pending' AND id=?` — prevents double-processing |
| Gating | Processing pauses while GCM busy state (backup/maint/update/scan/restore) or MXRoute pending mail is present — receiving jobs is never blocked |
| Queue depth | Daemon writes `*-status.json` (PID + queue depth) to `wp-content/metamanager-jobs/` — used by plugin for health checks |
| PID files | Written to `wp-content/metamanager-jobs/` — used by plugin for health checks |
| Error handling | Failed jobs marked `status='failed'` with `details` JSON containing error message |
| Tool delegation | Each tool handles one format family — no monolithic binary |
| Trap cleanup | `trap 'gcm_busy_clear compress' EXIT` — busy flag cleared on any exit |

## WebP Daemon (`metamanager-webp-daemon.sh`)

Polls `wp_mm_webp_queue` for pending jobs. Generates WebP images from JPEG/PNG sources.

### Tool Delegation

| Media type | Tool | Invocation |
|-----------|------|------------|
| JPEG/PNG | `cwebp` | `-quiet -q 80` — lossy WebP generation at quality 80 |

After generation, the daemon registers the WebP attachment in WordPress via
`register-webp.php`, which copies metadata from the original and triggers
`wp_generate_attachment_metadata` to create all sizes automatically.

The WebP file is created **alongside** the original — it does NOT replace it.
Swapping WebP images into content/widgets is a manual management task.
