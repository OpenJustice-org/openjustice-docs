# SSL/TLS certificates

Guide for setting up SSL/TLS certificates with Let's Encrypt for OpenJustice production deployment.

## Overview

This guide covers SSL/TLS certificate installation using Let's Encrypt (free, automated) for securing OpenJustice with HTTPS.

**What you'll set up:**
- Certbot for Let's Encrypt
- SSL certificates for domain(s)
- Nginx with SSL/TLS
- Automatic certificate renewal
- Security best practices

**Estimated time:** 30 minutes

**Prerequisites:**
- Ubuntu 22.04 server with Nginx installed
- Domain names configured with DNS pointing to server IP
- Firewall allowing HTTP (80) and HTTPS (443)
- Nginx site configuration ready

## Why SSL/TLS is required

OpenJustice handles **sensitive criminal justice data:**
- Criminal records
- Personal identification information (NIN, photos, biometrics)
- Case evidence and documentation
- Officer credentials

**SSL/TLS provides:**
- **Encryption:** All data encrypted in transit
- **Authentication:** Verifies server identity
- **Integrity:** Prevents data tampering
- **Compliance:** Required for data protection laws (GDPR, Malabo Convention)

## Step 1: Pre-Flight Checks

### 1.1 Verify DNS Configuration

```bash
# Check A records for your domains
dig +short api.openjustice.yourpolice.gov
dig +short openjustice.yourpolice.gov

# Should return your server's IP address
```

**If DNS not configured:**
```bash
# Add DNS A records in your DNS provider:
# api.openjustice.yourpolice.gov → YOUR_SERVER_IP
# openjustice.yourpolice.gov → YOUR_SERVER_IP
# www.openjustice.yourpolice.gov → YOUR_SERVER_IP (optional)
```

**DNS propagation:**
- Can take 5 minutes to 48 hours
- Use https://dnschecker.org to verify globally

### 1.2 Verify Nginx Configuration

```bash
# Test Nginx config
sudo nginx -t

# Check sites enabled
ls -la /etc/nginx/sites-enabled/

# Ensure HTTP (port 80) is listening
sudo netstat -tulpn | grep :80
```

### 1.3 Verify Firewall

```bash
# Check UFW status
sudo ufw status

# Ensure HTTP and HTTPS allowed
sudo ufw allow 'Nginx Full'
```

### 1.4 Temporary HTTP Configuration

Before obtaining certificates, create temporary HTTP-only Nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/openjustice-temp
```

```nginx
# Temporary HTTP configuration for Let's Encrypt verification
server {
    listen 80;
    server_name api.openjustice.yourpolice.gov openjustice.yourpolice.gov www.openjustice.yourpolice.gov;

    location ~ /.well-known/acme-challenge {
        allow all;
        root /var/www/html;
    }

    location / {
        return 200 "OpenJustice SSL Setup In Progress";
        add_header Content-Type text/plain;
    }
}
```

```bash
# Enable temporary configuration
sudo ln -sf /etc/nginx/sites-available/openjustice-temp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test HTTP access
curl http://api.openjustice.yourpolice.gov
curl http://openjustice.yourpolice.gov
```

## Step 2: Install Certbot

### 2.1 Install Certbot and Nginx Plugin

```bash
# Install Certbot and Nginx plugin
sudo apt update
sudo apt install -y certbot python3-certbot-nginx

# Verify installation
certbot --version
```

### 2.2 Verify Certbot Installation

```bash
# Check Certbot plugins
certbot plugins

# Should show nginx plugin available
```

## Step 3: Obtain SSL Certificates

### 3.1 Interactive Certificate Request

```bash
# Request certificates for all domains
sudo certbot --nginx -d api.openjustice.yourpolice.gov -d openjustice.yourpolice.gov -d www.openjustice.yourpolice.gov
```

**You'll be prompted for:**

1. **Email address:** For renewal notifications and security notices
   ```
   Enter email: admin@yourpolice.gov
   ```

2. **Terms of Service:** Must agree
   ```
   (A)gree/(C)ancel: A
   ```

3. **Share email with EFF:** Optional
   ```
   (Y)es/(N)o: N
   ```

**Let's Encrypt will:**
1. Verify domain ownership via HTTP challenge
2. Generate private key and CSR
3. Obtain signed certificate
4. Configure Nginx automatically

**Successful output:**
```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/api.openjustice.yourpolice.gov/fullchain.pem
Key is saved at: /etc/letsencrypt/live/api.openjustice.yourpolice.gov/privkey.pem
This certificate expires on 2025-08-15.
```

### 3.2 Non-Interactive (Automated) Certificate Request

For automation or scripts:

```bash
sudo certbot --nginx \
  -d api.openjustice.yourpolice.gov \
  -d openjustice.yourpolice.gov \
  -d www.openjustice.yourpolice.gov \
  --non-interactive \
  --agree-tos \
  --email admin@yourpolice.gov \
  --redirect
```

**Flags:**
- `--non-interactive`: No prompts
- `--agree-tos`: Accept terms automatically
- `--email`: Contact email
- `--redirect`: Automatically redirect HTTP to HTTPS

### 3.3 Certificate Files Location

```bash
# List certificates
sudo certbot certificates

# Certificate files (for api.openjustice.yourpolice.gov):
# /etc/letsencrypt/live/api.openjustice.yourpolice.gov/
#   ├── fullchain.pem    → Full certificate chain (use in Nginx)
#   ├── privkey.pem      → Private key (keep secure!)
#   ├── cert.pem         → Server certificate only
#   └── chain.pem        → Intermediate certificates
```

**File permissions:**
```bash
# Verify secure permissions
sudo ls -l /etc/letsencrypt/live/api.openjustice.yourpolice.gov/

# Should be:
# -rw-r--r-- root root (public files)
# -rw------- root root (privkey.pem - private!)
```

## Step 4: Configure Nginx with SSL

### 4.1 Remove Temporary Configuration

```bash
sudo rm /etc/nginx/sites-enabled/openjustice-temp
```

### 4.2 Production Nginx Configuration with SSL

Certbot automatically updates Nginx configuration, but here's the manual configuration for reference:

```bash
sudo nano /etc/nginx/sites-available/openjustice
```

**Complete production SSL configuration:**

```nginx
# HTTP to HTTPS redirect for API
server {
    listen 80;
    listen [::]:80;
    server_name api.openjustice.yourpolice.gov;
    return 301 https://$server_name$request_uri;
}

# HTTPS API server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name api.openjustice.yourpolice.gov;

    # SSL certificates
    ssl_certificate /etc/letsencrypt/live/api.openjustice.yourpolice.gov/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.openjustice.yourpolice.gov/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/api.openjustice.yourpolice.gov/chain.pem;

    # Modern SSL configuration (Mozilla SSL Configuration Generator)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;

    # SSL session caching
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logging
    access_log /var/log/nginx/openjustice-api-access.log;
    error_log /var/log/nginx/openjustice-api-error.log;

    # Proxy to backend
    location / {
        proxy_pass http://localhost:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    client_max_body_size 100M;
}

# HTTP to HTTPS redirect for Web
server {
    listen 80;
    listen [::]:80;
    server_name openjustice.yourpolice.gov www.openjustice.yourpolice.gov;
    return 301 https://openjustice.yourpolice.gov$request_uri;
}

# HTTPS Web application
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name openjustice.yourpolice.gov www.openjustice.yourpolice.gov;

    # SSL certificates
    ssl_certificate /etc/letsencrypt/live/openjustice.yourpolice.gov/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openjustice.yourpolice.gov/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/openjustice.yourpolice.gov/chain.pem;

    # SSL configuration (same as API)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logging
    access_log /var/log/nginx/openjustice-web-access.log;
    error_log /var/log/nginx/openjustice-web-error.log;

    # Proxy to Next.js
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    client_max_body_size 10M;
}
```

### 4.3 Enable and Test

```bash
# Enable site
sudo ln -sf /etc/nginx/sites-available/openjustice /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

## Step 5: Verify SSL Configuration

### 5.1 Test HTTPS Access

```bash
# Test API
curl -I https://api.openjustice.yourpolice.gov

# Test Web
curl -I https://openjustice.yourpolice.gov

# Both should return HTTP/2 200 OK
```

### 5.2 Test HTTP to HTTPS Redirect

```bash
# Test redirect
curl -I http://api.openjustice.yourpolice.gov

# Should return HTTP 301 with Location: https://...
```

### 5.3 Check Certificate Details

```bash
# View certificate info
echo | openssl s_client -servername api.openjustice.yourpolice.gov -connect api.openjustice.yourpolice.gov:443 2>/dev/null | openssl x509 -noout -text
```

### 5.4 Online SSL Testing

**Test SSL configuration:**
- https://www.ssllabs.com/ssltest/
- Enter: `api.openjustice.yourpolice.gov`
- Target grade: **A or A+**

**Check for:**
- ✅ Certificate valid and trusted
- ✅ Strong cipher suites
- ✅ TLS 1.2 and 1.3 enabled
- ✅ HSTS enabled
- ✅ OCSP stapling working

## Step 6: Automatic Certificate Renewal

### 6.1 Test Renewal Process

Let's Encrypt certificates expire after **90 days**. Certbot automatically renews them.

```bash
# Dry run renewal test (doesn't actually renew)
sudo certbot renew --dry-run

# Should show: "Congratulations, all simulated renewals succeeded"
```

### 6.2 Verify Renewal Timer

```bash
# Check systemd timer
sudo systemctl status certbot.timer

# Should show: Active (running)
```

**Certbot timer runs twice daily** to check and renew certificates if needed.

### 6.3 Manual Renewal (if needed)

```bash
# Force renewal
sudo certbot renew --force-renewal

# Reload Nginx after renewal
sudo systemctl reload nginx
```

### 6.4 Renewal Hooks

Create post-renewal hook to reload Nginx:

```bash
sudo nano /etc/letsencrypt/renewal-hooks/post/reload-nginx.sh
```

```bash
#!/bin/bash
systemctl reload nginx
```

```bash
# Make executable
sudo chmod +x /etc/letsencrypt/renewal-hooks/post/reload-nginx.sh
```

### 6.5 Monitor Renewal

```bash
# Check renewal logs
sudo journalctl -u certbot.timer -n 50

# Check Certbot logs
sudo cat /var/log/letsencrypt/letsencrypt.log
```

## Step 7: Security Hardening

### 7.1 Diffie-Hellman Parameters

Generate strong DH parameters for better security:

```bash
# Generate 4096-bit DH params (takes 5-10 minutes)
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 4096
```

**Add to Nginx SSL configuration:**

```nginx
ssl_dhparam /etc/ssl/certs/dhparam.pem;
```

### 7.2 HSTS Preloading

Submit your domain to HSTS preload list:

1. Ensure HSTS header in Nginx:
   ```nginx
   add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
   ```

2. Visit https://hstspreload.org/
3. Enter domain: `openjustice.yourpolice.gov`
4. Submit for preloading

**Benefits:**
- Prevents SSL stripping attacks
- Enforces HTTPS at browser level
- Included in major browsers' preload lists

### 7.3 Certificate Transparency Monitoring

Monitor certificates via Certificate Transparency logs:

- https://crt.sh/ — Search for `yourpolice.gov`
- Alerts for unauthorized certificate issuance

## Step 8: Multi-Certificate Setup (Advanced)

### 8.1 Separate Certificates per Domain

Instead of one cert for all domains:

```bash
# API certificate
sudo certbot --nginx -d api.openjustice.yourpolice.gov

# Web certificate
sudo certbot --nginx -d openjustice.yourpolice.gov -d www.openjustice.yourpolice.gov
```

**Benefits:**
- Certificate revocation impacts only one service
- Different renewal schedules possible
- Cleaner certificate management

### 8.2 Wildcard Certificates

For multiple subdomains:

```bash
# Requires DNS validation (not HTTP)
sudo certbot certonly --manual --preferred-challenges dns -d '*.openjustice.yourpolice.gov' -d openjustice.yourpolice.gov
```

**Note:** Wildcard certs require manual DNS TXT record setup.

## Troubleshooting

### Issue: Certificate verification failed

**Cause:** DNS not propagated or pointing to wrong IP

**Solution:**
```bash
# Verify DNS
dig +short api.openjustice.yourpolice.gov

# Wait for DNS propagation (up to 48 hours)
# Use https://dnschecker.org
```

### Issue: Port 80 connection refused

**Cause:** Firewall blocking HTTP

**Solution:**
```bash
# Allow HTTP
sudo ufw allow 80/tcp

# Check Nginx listening
sudo netstat -tulpn | grep :80
```

### Issue: Too many certificates issued

**Cause:** Let's Encrypt rate limit (5 certs per week per domain)

**Solution:**
- Use staging environment for testing: `--staging`
- Wait 7 days for rate limit reset
- Use DNS validation instead of HTTP

### Issue: Certificate renewal failed

**Check logs:**
```bash
sudo cat /var/log/letsencrypt/letsencrypt.log
```

**Common causes:**
- Nginx misconfiguration
- Domain expired or DNS changed
- Firewall blocking HTTP/HTTPS

**Solution:**
```bash
# Test renewal manually
sudo certbot renew --dry-run

# Fix any errors shown
```

### Issue: Mixed content warnings

**Cause:** Frontend loading resources over HTTP

**Solution:**
- Ensure all resources use HTTPS or protocol-relative URLs
- Check browser console for mixed content errors
- Update hardcoded HTTP URLs to HTTPS

## SSL Certificate Checklist

Before going live:

**Certificate Installation:**
- [ ] Certbot installed
- [ ] Certificates obtained for all domains
- [ ] Nginx configured with SSL
- [ ] HTTP to HTTPS redirect working

**Security Configuration:**
- [ ] TLS 1.2 and 1.3 enabled (TLS 1.0/1.1 disabled)
- [ ] Strong cipher suites configured
- [ ] HSTS header enabled
- [ ] Security headers configured
- [ ] OCSP stapling enabled

**Testing:**
- [ ] HTTPS access verified
- [ ] SSL Labs test passed (A or A+)
- [ ] Certificate expiry checked (90 days)
- [ ] HTTP redirect tested

**Automation:**
- [ ] Renewal timer verified active
- [ ] Renewal dry-run successful
- [ ] Post-renewal hooks configured
- [ ] Renewal monitoring in place

## Certificate Expiry Monitoring

### Set Up Expiry Alerts

Create monitoring script:

```bash
sudo nano /usr/local/bin/check-ssl-expiry.sh
```

```bash
#!/bin/bash
# Check SSL certificate expiry

DOMAIN="api.openjustice.yourpolice.gov"
EXPIRY_DATE=$(echo | openssl s_client -servername $DOMAIN -connect $DOMAIN:443 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
EXPIRY_EPOCH=$(date -d "$EXPIRY_DATE" +%s)
NOW_EPOCH=$(date +%s)
DAYS_LEFT=$(( ($EXPIRY_EPOCH - $NOW_EPOCH) / 86400 ))

if [ $DAYS_LEFT -lt 30 ]; then
    echo "WARNING: SSL certificate for $DOMAIN expires in $DAYS_LEFT days!"
    # Send alert email
    echo "SSL certificate expires in $DAYS_LEFT days" | mail -s "SSL Expiry Alert" admin@yourpolice.gov
fi
```

```bash
sudo chmod +x /usr/local/bin/check-ssl-expiry.sh

# Add to crontab (daily check)
sudo crontab -e
```

Add:
```
0 9 * * * /usr/local/bin/check-ssl-expiry.sh
```

## Next Steps

SSL/TLS configured! Continue to:

1. **[Production Deployment](production-deployment.md)** — Deploy application
2. **[Monitoring](monitoring.md)** — Set up monitoring and alerts
3. **[Backup & Restore](backup-restore.md)** — Configure backups

Or explore:
- **[Docker Deployment](docker-deployment.md)** — Containerized deployment with SSL

---

**Security note:** Always use HTTPS for OpenJustice. Never deploy without SSL/TLS in production -- criminal justice data must be protected from interception.
