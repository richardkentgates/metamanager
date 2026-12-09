# Metamanager Server

OS-level daemons for lossless image compression and EXIF/IPTC/XMP metadata management. Debian package distributed via apt for WordPress installations.

## What It Does

| Daemon | Tool | What it does |
|--------|------|-------------|
| `metamanager-compress-daemon.sh` | jpegtran, optipng, cwebp, avifenc, ffmpeg | Lossless image/video compression |
| `metamanager-meta-daemon.sh` | ExifTool | Metadata read/write (EXIF/IPTC/XMP, ID3, QuickTime, Vorbis) |
| `metamanager-webp-daemon.sh` | cwebp | WebP generation from JPEG/PNG |

All daemons poll the WordPress database via WP-CLI for jobs. No file-based queues.

## Job Queue

Three dedicated database tables:

| Table | Queue | Daemon |
|-------|-------|--------|
| `wp_mm_webp_queue` | WebP generation | `metamanager-webp-daemon` |
| `wp_mm_compress_queue` | Lossless compression | `metamanager-compress-daemon` |
| `wp_mm_meta_queue` | Metadata embedding | `metamanager-meta-daemon` |

The plugin inserts job rows; daemons claim, process, and finish rows via `MM_DB` methods.

## Installation

```bash
# 1. Add the apt repository
wget -qO- https://apt.richardkentgates.com/key.gpg | sudo gpg --batch --yes --dearmor -o /usr/share/keyrings/metamanager.gpg
echo "deb [signed-by=/usr/share/keyrings/metamanager.gpg] https://apt.richardkentgates.com stable main" | sudo tee /etc/apt/sources.list.d/metamanager.list
sudo apt update

# 2. Install the daemon package
sudo apt install metamanager

# 3. Install the WordPress plugin
wp plugin install metamanager --activate

# 4. Verify daemons
systemctl status metamanager-compress-daemon
systemctl status metamanager-meta-daemon
systemctl status metamanager-webp-daemon
```

## Requirements

| Package | Debian/Ubuntu | RHEL/AlmaLinux/Rocky |
|---------|---------------|---------------------|
| jq | `jq` | `jq` |
| ExifTool | `libimage-exiftool-perl` | `perl-Image-ExifTool` |
| jpegtran | `libjpeg-turbo-progs` | `libjpeg-turbo-utils` |
| optipng | `optipng` | `optipng` |
| cwebp | `webp` | `libwebp-tools` |
| ffmpeg | `ffmpeg` | `ffmpeg` |
| avifenc (optional) | `libavif-bin` | — |

## How It Works

1. **Plugin** inserts a job row (`status=pending`) into the appropriate queue table
2. **Daemon** polls the table every 60 seconds, claims the row (`status=processing`)
3. **Daemon** processes the file (ExifTool / jpegtran / cwebp / ffmpeg)
4. **Daemon** finishes the row (`status=completed` or `failed`)

Gating: processing pauses while GCM busy state (backup/maint/update/scan/restore) or MXRoute pending mail is present. Receiving jobs is never blocked.

## Runtime Files

`wp-content/metamanager-jobs/` contains only operational files:

```
├── compress-daemon.pid    PID file for compress daemon
├── meta-daemon.pid        PID file for meta daemon
├── webp-daemon.pid        PID file for WebP daemon
├── compress-status.json   Daemon status (queue depth, last completed)
├── meta-status.json       Daemon status (queue depth, last completed)
└── webp-status.json       Daemon status (queue depth, last completed)
```

## Documentation

- [Overview](docs/01-overview.md)
- [Installation](docs/02-installation.md)
- [Daemon Reference](docs/03-daemon-reference.md)
- [systemd Services](docs/04-systemd.md)
- [Job Queue Contract](docs/05-job-queue.md)
- [Troubleshooting](docs/06-troubleshooting.md)

## License

See [LICENSE](LICENSE).
