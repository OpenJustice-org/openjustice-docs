# Monitoring & logging

Guide for monitoring OpenJustice production deployments with logging, error tracking, performance monitoring, and alerting.

## Overview

Monitoring lets you:
- **See system health** -- know when services are down
- **Track performance** -- identify bottlenecks
- **Detect errors** -- catch issues before users report them
- **Monitor security** -- detect suspicious activity
- **Meet compliance requirements** -- audit logging

**What you'll set up:**
- Application logging (Winston/Pino)
- System metrics (CPU, memory, disk)
- Database monitoring (PostgreSQL)
- Error tracking (optional: Sentry)
- Uptime monitoring
- Log aggregation and alerting

## Logging Architecture

```
Application Logs → Winston/Pino → Files → Logrotate
                                  ↓
System Metrics  → PM2/Docker    → Logs → Log Aggregation
                                  ↓
Audit Logs     → Database       → Reports
                                  ↓
Error Tracking → Sentry (optional)
```

## Step 1: Application Logging

### 1.1 Backend Logging (NestJS)

OpenJustice uses NestJS built-in logging. Configure log levels:

**Development (.env):**
```bash
LOG_LEVEL=debug
LOG_PRETTY=true
```

**Production (.env):**
```bash
LOG_LEVEL=warn
LOG_PRETTY=false  # JSON logs for parsing
```

### 1.2 View Application Logs

**PM2 deployment:**
```bash
# Real-time logs
pm2 logs openjustice-api

# Last 100 lines
pm2 logs openjustice-api --lines 100

# Error logs only
pm2 logs openjustice-api --err

# Export logs
pm2 logs openjustice-api --lines 1000 > /var/log/openjustice/export-$(date +%Y%m%d).log
```

**Docker deployment:**
```bash
# Real-time logs
docker compose logs -f api

# Last 100 lines
docker compose logs --tail=100 api

# Export logs
docker compose logs --since 24h api > /var/log/openjustice/api-$(date +%Y%m%d).log
```

### 1.3 Log Rotation

**PM2 log rotation:**
```bash
# Install PM2 log rotate module
pm2 install pm2-logrotate

# Configure rotation
pm2 set pm2-logrotate:max_size 100M
pm2 set pm2-logrotate:retain 30
pm2 set pm2-logrotate:compress true
```

**System log rotation:**
```bash
sudo nano /etc/logrotate.d/openjustice
```

```
/var/log/openjustice/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 openjustice openjustice
    sharedscripts
    postrotate
        pm2 reloadLogs > /dev/null 2>&1 || true
    endscript
}
```

## Step 2: System Monitoring

### 2.1 Install Netdata (Recommended)

Netdata provides real-time system monitoring with built-in dashboards.

```bash
# Install Netdata
bash <(curl -Ss https://my-netdata.io/kickstart.sh) --stable-channel --disable-telemetry

# Start Netdata
sudo systemctl start netdata
sudo systemctl enable netdata
```

**Access dashboard:**
- http://your-server-ip:19999

**Secure Netdata:**
```bash
# Configure authentication
sudo nano /etc/netdata/netdata.conf
```

```ini
[web]
    bind to = 127.0.0.1
```

**Access via Nginx reverse proxy:**
```nginx
# Add to Nginx config
location /netdata/ {
    proxy_pass http://127.0.0.1:19999/;
    proxy_set_header Host $host;
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

### 2.2 PM2 Monitoring

```bash
# Real-time monitoring
pm2 monit

# Process list
pm2 list

# Detailed info
pm2 show openjustice-api

# Memory/CPU usage
pm2 describe openjustice-api
```

**PM2 Plus (optional, cloud monitoring):**
```bash
# Link PM2 to cloud dashboard
pm2 plus
# Follow prompts to create account
```

### 2.3 Docker Monitoring

```bash
# Real-time stats
docker stats

# Container resource usage
docker stats --no-stream

# Disk usage
docker system df
```

## Step 3: Database Monitoring

### 3.1 PostgreSQL Monitoring

**Check connection stats:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    count(*) as total_connections,
    sum(CASE WHEN state = 'active' THEN 1 ELSE 0 END) as active,
    sum(CASE WHEN state = 'idle' THEN 1 ELSE 0 END) as idle
FROM pg_stat_activity
WHERE datname = 'openjustice_production';
"
```

**Monitor slow queries:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    pid,
    now() - pg_stat_activity.query_start AS duration,
    query,
    state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 seconds'
AND state = 'active'
ORDER BY duration DESC;
"
```

**Enable query logging (postgresql.conf):**
```ini
log_min_duration_statement = 1000  # Log queries > 1 second
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
log_statement = 'ddl'  # Log DDL statements
```

**Restart PostgreSQL:**
```bash
sudo systemctl restart postgresql
```

**View PostgreSQL logs:**
```bash
sudo tail -f /var/log/postgresql/postgresql-15-main.log
```

### 3.2 Database Performance

**Check table sizes:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;
"
```

**Check index usage:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
"
```

## Step 4: Application Health Checks

### 4.1 Health Check Endpoint

OpenJustice provides health check endpoint:

```bash
curl https://api.openjustice.yourpolice.gov/api/v1/health
```

**Expected response:**
```json
{
  "status": "ok",
  "info": {
    "database": { "status": "up" },
    "redis": { "status": "up" },
    "storage": { "status": "up" }
  },
  "details": {
    "database": { "status": "up" },
    "redis": { "status": "up" },
    "storage": { "status": "up" }
  }
}
```

### 4.2 Automated Health Monitoring

**Create monitoring script:**
```bash
sudo nano /usr/local/bin/check-openjustice-health.sh
```

```bash
#!/bin/bash
# OpenJustice Health Check Script

API_URL="https://api.openjustice.yourpolice.gov/api/v1/health"
ALERT_EMAIL="admin@yourpolice.gov"

response=$(curl -s -o /dev/null -w "%{http_code}" "$API_URL")

if [ "$response" != "200" ]; then
    echo "OpenJustice API health check failed with HTTP $response" | \
        mail -s "OpenJustice Health Alert" "$ALERT_EMAIL"
    exit 1
fi

health_status=$(curl -s "$API_URL" | jq -r '.status')

if [ "$health_status" != "ok" ]; then
    echo "OpenJustice health check returned status: $health_status" | \
        mail -s "OpenJustice Health Alert" "$ALERT_EMAIL"
    exit 1
fi

exit 0
```

```bash
sudo chmod +x /usr/local/bin/check-openjustice-health.sh

# Add to crontab (every 5 minutes)
sudo crontab -e
```

Add:
```
*/5 * * * * /usr/local/bin/check-openjustice-health.sh
```

## Step 5: Uptime Monitoring

### 5.1 UptimeRobot (Free External Monitoring)

1. Sign up at https://uptimerobot.com
2. Create HTTP(S) monitors:
   - **API:** https://api.openjustice.yourpolice.gov/api/v1/health
   - **Web:** https://openjustice.yourpolice.gov
3. Configure alerts (email/SMS)
4. Set check interval (1-5 minutes)

### 5.2 Blackbox Exporter (Self-Hosted)

**Install Blackbox Exporter:**
```bash
# Download
wget https://github.com/prometheus/blackbox_exporter/releases/download/v0.24.0/blackbox_exporter-0.24.0.linux-amd64.tar.gz

# Extract
tar xvf blackbox_exporter-0.24.0.linux-amd64.tar.gz
sudo mv blackbox_exporter-0.24.0.linux-amd64/blackbox_exporter /usr/local/bin/

# Create config
sudo nano /etc/blackbox.yml
```

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      preferred_ip_protocol: "ip4"
      valid_status_codes: [200]
```

## Step 6: Error Tracking (Optional - Sentry)

### 6.1 Set Up Sentry Account

1. Sign up at https://sentry.io (free tier available)
2. Create new project "OpenJustice"
3. Get DSN (Data Source Name)

### 6.2 Configure Backend

**Install Sentry SDK:**
```bash
cd openjustice-server
npm install @sentry/node @sentry/profiling-node
```

**Add to main.ts:**
```typescript
import * as Sentry from '@sentry/node';

if (process.env.SENTRY_DSN) {
  Sentry.init({
    dsn: process.env.SENTRY_DSN,
    environment: process.env.NODE_ENV,
    tracesSampleRate: 0.1,
  });
}
```

**Add to .env:**
```bash
SENTRY_DSN=https://your-sentry-dsn@sentry.io/project-id
```

### 6.3 Configure Frontend (Optional)

```bash
cd openjustice-client
npm install @sentry/nextjs
```

Configure as per Sentry Next.js documentation.

## Step 7: Audit Log Monitoring

### 7.1 Audit Log Queries

**Failed login attempts (last 24 hours):**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    created_at,
    details->>'badge' as badge,
    ip_address,
    details->>'error' as error
FROM audit_logs
WHERE action = 'login'
  AND success = false
  AND created_at > NOW() - INTERVAL '24 hours'
ORDER BY created_at DESC;
"
```

**Recent case modifications:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    al.created_at,
    o.badge as officer,
    al.action,
    al.entity_type,
    al.entity_id
FROM audit_logs al
LEFT JOIN officers o ON al.officer_id = o.id
WHERE al.entity_type = 'case'
  AND al.created_at > NOW() - INTERVAL '24 hours'
ORDER BY al.created_at DESC
LIMIT 50;
"
```

### 7.2 Audit Log Alerts

**Create alert for suspicious activity:**
```bash
sudo nano /usr/local/bin/check-openjustice-audit-alerts.sh
```

```bash
#!/bin/bash
# Audit Log Alert Script

DB_NAME="openjustice_production"
DB_USER="openjustice_user"
ALERT_EMAIL="security@yourpolice.gov"

# Check for excessive failed logins (>5 in 1 hour)
failed_logins=$(sudo -u postgres psql -d "$DB_NAME" -t -c "
SELECT COUNT(*)
FROM audit_logs
WHERE action = 'login'
  AND success = false
  AND created_at > NOW() - INTERVAL '1 hour';
")

if [ "$failed_logins" -gt 5 ]; then
    echo "Alert: $failed_logins failed login attempts in the last hour" | \
        mail -s "OpenJustice Security Alert" "$ALERT_EMAIL"
fi
```

```bash
sudo chmod +x /usr/local/bin/check-openjustice-audit-alerts.sh

# Run hourly
sudo crontab -e
```

Add:
```
0 * * * * /usr/local/bin/check-openjustice-audit-alerts.sh
```

## Step 8: Performance Monitoring

### 8.1 Response Time Monitoring

**Create response time check:**
```bash
sudo nano /usr/local/bin/check-response-time.sh
```

```bash
#!/bin/bash
# Response Time Monitoring

API_URL="https://api.openjustice.yourpolice.gov/api/v1/health"
THRESHOLD=2000  # milliseconds
ALERT_EMAIL="admin@yourpolice.gov"

response_time=$(curl -o /dev/null -s -w '%{time_total}' "$API_URL")
response_time_ms=$(echo "$response_time * 1000" | bc | cut -d. -f1)

if [ "$response_time_ms" -gt "$THRESHOLD" ]; then
    echo "API response time: ${response_time_ms}ms (threshold: ${THRESHOLD}ms)" | \
        mail -s "OpenJustice Performance Alert" "$ALERT_EMAIL"
fi
```

### 8.2 Database Performance Monitoring

**Install pg_stat_statements extension:**
```bash
sudo -u postgres psql -d openjustice_production -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"
```

**Configure postgresql.conf:**
```ini
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

**Query slow queries:**
```bash
sudo -u postgres psql -d openjustice_production -c "
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    max_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
"
```

## Step 9: Alert Configuration

### 9.1 Email Alerts

**Install mailutils:**
```bash
sudo apt install -y mailutils

# Test email
echo "Test email from OpenJustice" | mail -s "Test" admin@yourpolice.gov
```

**Configure Postfix (if needed):**
```bash
sudo dpkg-reconfigure postfix
# Select "Internet Site"
# System mail name: yourpolice.gov
```

### 9.2 Slack Alerts (Optional)

**Create Slack webhook:**
1. Go to https://api.slack.com/apps
2. Create new app
3. Enable Incoming Webhooks
4. Create webhook URL

**Send alerts to Slack:**
```bash
# Alert function
send_slack_alert() {
    local message="$1"
    local webhook_url="YOUR_SLACK_WEBHOOK_URL"

    curl -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"$message\"}" \
        "$webhook_url"
}

# Usage
send_slack_alert "OpenJustice API is down!"
```

## Step 10: Monitoring Dashboard

### 10.1 Create Simple Monitoring Page

**Create status page:**
```bash
sudo nano /var/www/html/status.html
```

```html
<!DOCTYPE html>
<html>
<head>
    <title>OpenJustice Status</title>
    <meta http-equiv="refresh" content="60">
    <style>
        body { font-family: Arial; padding: 20px; }
        .status { padding: 10px; margin: 10px 0; border-radius: 5px; }
        .ok { background: #d4edda; color: #155724; }
        .error { background: #f8d7da; color: #721c24; }
    </style>
</head>
<body>
    <h1>OpenJustice System Status</h1>
    <div id="status"></div>
    <script>
        async function checkStatus() {
            try {
                const response = await fetch('https://api.openjustice.yourpolice.gov/api/v1/health');
                const data = await response.json();
                const statusDiv = document.getElementById('status');

                if (data.status === 'ok') {
                    statusDiv.innerHTML = '<div class="status ok">All Systems Operational</div>';
                } else {
                    statusDiv.innerHTML = '<div class="status error">System Issues Detected</div>';
                }
            } catch (error) {
                document.getElementById('status').innerHTML =
                    '<div class="status error">Unable to reach API</div>';
            }
        }

        checkStatus();
        setInterval(checkStatus, 60000);
    </script>
</body>
</html>
```

## Monitoring Checklist

**Application:**
- [ ] Application logs configured
- [ ] Log rotation enabled
- [ ] Error tracking set up (Sentry)
- [ ] Health checks automated

**System:**
- [ ] System monitoring installed (Netdata)
- [ ] CPU/Memory/Disk monitored
- [ ] Process monitoring (PM2/Docker)
- [ ] Uptime monitoring configured

**Database:**
- [ ] Connection monitoring
- [ ] Slow query logging enabled
- [ ] Performance metrics collected
- [ ] Table size monitoring

**Security:**
- [ ] Audit log monitoring
- [ ] Failed login alerts
- [ ] Suspicious activity alerts
- [ ] Security log retention

**Alerts:**
- [ ] Email alerts configured
- [ ] Critical alerts defined
- [ ] Alert recipients verified
- [ ] Alert response plan documented

## Troubleshooting

### High CPU Usage

```bash
# Check process CPU
top -u openjustice

# PM2 process info
pm2 describe openjustice-api

# Check slow database queries
sudo -u postgres psql -d openjustice_production -c "
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
"
```

### High Memory Usage

```bash
# Check memory
free -m

# Check process memory
ps aux --sort=-%mem | head -n 10

# PM2 memory usage
pm2 describe openjustice-api
```

### Disk Space Issues

```bash
# Check disk usage
df -h

# Find large files
sudo du -h /var/log | sort -rh | head -n 20

# Clean old logs
sudo find /var/log -name "*.gz" -mtime +30 -delete
```

## Next Steps

Monitoring configured! Continue to:

1. **[Backup & Restore](backup-restore.md)** — Configure backups
2. **[Creating Officers](../administration/creating-officers.md)** — Enroll users
3. **[Role Management](../administration/role-management.md)** — Manage permissions

---

**Note:** Set up alerts before issues occur, and review metrics regularly to identify trends and potential problems.
