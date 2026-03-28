# Deployment Guides

Guides for deploying OpenJustice in production and development environments.

## Overview

These guides cover how to deploy, configure, and maintain OpenJustice in production environments across different African countries. Whether deploying for a national police force or a regional pilot program, they provide step-by-step instructions for secure, scalable deployments.

## Guide Categories

### Production Deployment
- **[Production Deployment Checklist](production-deployment.md)** — Complete production deployment with security hardening
- **[Environment Setup](environment-setup.md)** — Ubuntu 22.04 server setup with PostgreSQL, Redis, and Nginx
- **[SSL/TLS Certificates](ssl-certificates.md)** — Let's Encrypt setup with auto-renewal
- **[Docker Deployment](docker-deployment.md)** — Multi-container Docker Compose setup

### Operations & Maintenance
- **[Monitoring & Logging](monitoring.md)** — Logging, error tracking, performance monitoring, and alerting
- **[Backup & Restore](backup-restore.md)** — Database backup strategies and disaster recovery

## Deployment Scenarios

### Scenario 1: National Police Force Deployment
**Scale:** 500+ officers, 10+ stations, 24/7 operation
**Requirements:** High availability, disaster recovery, multi-region
**Recommended guides:**
1. [Environment Setup](environment-setup.md)
2. [Production Deployment](production-deployment.md)
3. [Monitoring](monitoring.md)
4. [Backup & Restore](backup-restore.md)

### Scenario 2: Regional Pilot Deployment
**Scale:** 50-200 officers, 2-5 stations, business hours
**Requirements:** Cost-effective, simple maintenance
**Recommended guides:**
1. [Docker Deployment](docker-deployment.md)
2. [SSL Certificates](ssl-certificates.md)
3. [Monitoring](monitoring.md)

### Scenario 3: Development/Staging Environment
**Scale:** 10-20 developers, testing only
**Requirements:** Quick setup, easy reset
**Recommended guides:**
1. [Docker Deployment](docker-deployment.md)
2. See [Getting Started](../../02-getting-started/README.md) for local development

## Infrastructure Requirements

### Minimum Production Requirements

**Server:**
- 4 vCPUs
- 8 GB RAM
- 100 GB SSD storage
- Ubuntu 22.04 LTS

**Database:**
- PostgreSQL 15+
- 4 GB RAM minimum
- 50 GB storage minimum

**Object Storage:**
- S3-compatible storage (MinIO/AWS S3)
- 100 GB minimum for evidence files

**Network:**
- Static IP address
- Domain name with DNS control
- HTTPS/TLS required

### Recommended Production Requirements

**Application Server:**
- 8 vCPUs
- 16 GB RAM
- 200 GB SSD storage
- Ubuntu 22.04 LTS

**Database Server (dedicated):**
- 8 vCPUs
- 16 GB RAM
- 200 GB SSD storage with daily backups
- PostgreSQL 15+ with replication

**Redis Cache:**
- 2 vCPUs
- 4 GB RAM
- Redis 7+

**Object Storage:**
- 500 GB - 2 TB S3-compatible storage
- CDN for evidence file delivery (optional)

**Load Balancer:**
- Nginx or cloud load balancer
- SSL/TLS termination
- DDoS protection

## Pre-Deployment Checklist

Before starting deployment, ensure you have:

### Required Access
- [ ] Root/sudo access to production server
- [ ] Database admin credentials
- [ ] Domain name with DNS control
- [ ] S3 storage credentials
- [ ] Email service for notifications (optional)

### Security Preparation
- [ ] Generated secure JWT secrets
- [ ] Generated secure encryption key
- [ ] Database passwords rotated
- [ ] SSH key pairs created
- [ ] Firewall rules planned

### Application Readiness
- [ ] Backend built and tested
- [ ] Frontend built and tested
- [ ] Database migrations tested
- [ ] Seed data prepared
- [ ] Country-specific configuration completed

### Compliance & Legal
- [ ] Data protection compliance verified
- [ ] Privacy policy reviewed
- [ ] Terms of service reviewed
- [ ] Audit logging enabled

## Deployment Architecture Options

### Option 1: Single Server (Small Deployments)
```
┌─────────────────────────────────────┐
│       Ubuntu 22.04 Server           │
│                                     │
│  ┌──────────┐  ┌──────────┐       │
│  │  API     │  │  Web     │       │
│  │  (4000)  │  │  (3000)  │       │
│  └──────────┘  └──────────┘       │
│                                     │
│  ┌──────────┐  ┌──────────┐       │
│  │ PostgreSQL│  │  Redis   │       │
│  │  (5432)  │  │  (6379)  │       │
│  └──────────┘  └──────────┘       │
│                                     │
│         Nginx (80, 443)            │
└─────────────────────────────────────┘
```

**Best for:**
- Pilot deployments
- < 100 officers
- < 5 stations
- Cost-sensitive deployments

### Option 2: Multi-Server (Medium Deployments)
```
┌─────────────────┐    ┌─────────────────┐
│  App Server 1   │    │  App Server 2   │
│  API + Web      │    │  API + Web      │
└─────────────────┘    └─────────────────┘
         │                      │
         └──────────┬───────────┘
                    │
         ┌──────────▼───────────┐
         │   Load Balancer      │
         │   (Nginx/HAProxy)    │
         └──────────┬───────────┘
                    │
    ┌───────────────┼───────────────┐
    │               │               │
┌───▼────┐    ┌────▼────┐    ┌────▼────┐
│PostgreSQL│  │  Redis  │    │   S3    │
│(Primary) │  │  Cache  │    │ Storage │
└──────────┘  └─────────┘    └─────────┘
```

**Best for:**
- National deployments
- 100-500 officers
- 5-20 stations
- High availability needed

### Option 3: Cloud-Native (Large Deployments)
```
┌────────────────────────────────────────┐
│          Cloud Load Balancer           │
│         (AWS ALB / Azure LB)           │
└───────────────┬────────────────────────┘
                │
    ┌───────────┼───────────┐
    │           │           │
┌───▼────┐  ┌──▼─────┐  ┌──▼─────┐
│  API   │  │  API   │  │  API   │
│ Server │  │ Server │  │ Server │
│  (K8s) │  │  (K8s) │  │  (K8s) │
└────────┘  └────────┘  └────────┘
    │           │           │
    └───────────┼───────────┘
                │
┌───────────────▼──────────────────┐
│   Managed PostgreSQL (RDS/Azure) │
│   Multi-AZ with Read Replicas    │
└──────────────────────────────────┘
                │
    ┌───────────┼───────────┐
    │           │           │
┌───▼────┐  ┌──▼─────┐  ┌──▼─────┐
│ Redis  │  │  S3    │  │  CDN   │
│ Cluster│  │ Storage│  │ (CloudFront)│
└────────┘  └────────┘  └────────┘
```

**Best for:**
- Multi-country deployments
- 500+ officers
- 20+ stations
- Mission-critical systems

## Deployment Process Overview

### Phase 1: Preparation (1-2 days)
1. Provision infrastructure (servers, database, storage)
2. Configure DNS records
3. Generate security credentials
4. Review country-specific customizations

### Phase 2: Infrastructure Setup (1-2 days)
1. Install operating system and dependencies
2. Configure firewall and security groups
3. Set up PostgreSQL with encryption
4. Configure Redis for caching
5. Set up S3-compatible storage

### Phase 3: Application Deployment (1 day)
1. Deploy backend API
2. Run database migrations
3. Seed initial data (roles, permissions, stations)
4. Deploy frontend web application
5. Configure Nginx reverse proxy

### Phase 4: SSL/TLS Setup (0.5 days)
1. Generate SSL certificates (Let's Encrypt)
2. Configure HTTPS
3. Set up auto-renewal
4. Test SSL configuration

### Phase 5: Testing & Validation (1-2 days)
1. Test authentication flow
2. Verify all API endpoints
3. Test file uploads to S3
4. Validate offline sync
5. Performance testing

### Phase 6: Monitoring & Backup (1 day)
1. Configure logging
2. Set up error tracking
3. Configure monitoring dashboards
4. Set up automated backups
5. Test restore procedures

### Phase 7: Go-Live (0.5 days)
1. Create production admin accounts
2. Train initial users
3. Monitor system health
4. Document any issues

**Total estimated time:** 5-8 days for complete production deployment.

## Security Hardening Checklist

Required security measures for production:

### System Security
- [ ] SSH key-only authentication (disable password login)
- [ ] Firewall configured (UFW/iptables)
- [ ] Automatic security updates enabled
- [ ] Fail2ban installed and configured
- [ ] Root login disabled

### Application Security
- [ ] HTTPS/TLS enforced
- [ ] Strong JWT secrets (32+ bytes)
- [ ] Database passwords rotated
- [ ] Encryption key secured
- [ ] CORS properly configured
- [ ] Rate limiting enabled
- [ ] Helmet.js security headers

### Database Security
- [ ] PostgreSQL SSL/TLS enabled
- [ ] Database firewall rules restricted
- [ ] Principle of least privilege applied
- [ ] Regular backups automated
- [ ] Backup encryption enabled

### Monitoring Security
- [ ] Audit logging enabled
- [ ] Failed login monitoring
- [ ] Intrusion detection alerts
- [ ] Log retention policy configured

## Support & Troubleshooting

### Common Deployment Issues

**Issue:** Port already in use
**Solution:** Check running services with `sudo lsof -i :PORT` and stop conflicting services

**Issue:** Database connection refused
**Solution:** Verify PostgreSQL is running, check firewall rules, validate DATABASE_URL

**Issue:** SSL certificate errors
**Solution:** Ensure DNS is properly configured, wait for DNS propagation

**Issue:** File uploads failing
**Solution:** Verify S3 credentials, check bucket permissions, test connectivity

### Getting Help

For deployment support:
1. Check [Troubleshooting Guide](../troubleshooting/README.md)
2. Review deployment logs
3. Consult community forums
4. Open GitHub issue with deployment logs

## Next Steps

Ready to deploy? Start with:

1. **[Environment Setup](environment-setup.md)** — Set up Ubuntu 22.04 server
2. **[Production Deployment](production-deployment.md)** — Deploy OpenJustice
3. **[SSL Certificates](ssl-certificates.md)** — Enable HTTPS

Or explore alternative deployment:
- **[Docker Deployment](docker-deployment.md)** — Containerized deployment

After deployment:
- **[Monitoring](monitoring.md)** — Set up monitoring and alerts
- **[Backup & Restore](backup-restore.md)** — Configure automated backups

---

**Multi-Country Note:** These deployment guides are designed to work across all African countries. Country-specific customization is handled through configuration files and environment variables, not infrastructure changes.
