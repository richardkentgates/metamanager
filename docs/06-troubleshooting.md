# Troubleshooting

## Daemons Not Running

```bash
# Check status
systemctl status metamanager-compress-daemon
systemctl status metamanager-meta-daemon
systemctl status metamanager-webp-daemon

# If inactive, check logs
journalctl -u metamanager-compress-daemon --since "1 hour ago"
journalctl -u metamanager-meta-daemon --since "1 hour ago"
journalctl -u metamanager-webp-daemon --since "1 hour ago"

# Restart
sudo systemctl restart metamanager-compress-daemon metamanager-meta-daemon metamanager-webp-daemon
```

## Jobs Stuck in Queue

```bash
# Check queue status
wp metamanager queue status

# Check for stuck 'processing' jobs
sudo -u www-data wp --path=/srv/www/wordpress db query \
  "SELECT id, status, submitted_at FROM wp_mm_compress_queue WHERE status='processing'"

# If stuck, reset to pending
sudo -u www-data wp --path=/srv/www/wordpress db query \
  "UPDATE wp_mm_compress_queue SET status='pending' WHERE status='processing' AND id=<ID>"
```

## Permission Denied Errors

```bash
# Check ownership of runtime directory
ls -la /srv/www/wordpress/wp-content/metamanager-jobs/

# Fix ownership
sudo chown -R www-data:www-data /srv/www/wordpress/wp-content/metamanager-jobs/
```

## PID File Exists But Daemon Not Running

```bash
# Check if PID is alive
ps -p $(cat /srv/www/wordpress/wp-content/metamanager-jobs/compress-daemon.pid)

# If not running, remove stale PID file
sudo rm /srv/www/wordpress/wp-content/metamanager-jobs/compress-daemon.pid
sudo systemctl restart metamanager-compress-daemon
```

## Missing Dependencies

```bash
# Check if all tools are installed
which jpegtran optipng cwebp avifenc ffmpeg exiftool jq

# Install missing dependencies
sudo apt install libjpeg-turbo-progs optipng webp ffmpeg libimage-exiftool-perl jq
```

## Daemon Not Processing New Jobs

1. Check if daemon is running: `systemctl status metamanager-compress-daemon`
2. Check queue status: `wp metamanager queue status`
3. Check daemon logs: `journalctl -u metamanager-compress-daemon -f`
4. Check for pending jobs: `wp metamanager queue status`
5. Restart daemon: `sudo systemctl restart metamanager-compress-daemon`

## Plugin Can't Detect Daemon Version

```bash
# Check VERSION file
cat /usr/local/lib/metamanager/VERSION

# Check permissions
ls -la /usr/local/lib/metamanager/VERSION

# Fix permissions
sudo chmod 644 /usr/local/lib/metamanager/VERSION
```
