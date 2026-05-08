# Mergin Maps CE Deployment

## Deployment Information

- **Server**: portal.srpsid-dss.gos.pk
- **Deployed**: 2025-01-08
- **Mergin Maps Version**: 2025.7.3 (Docker images)
- **Database**: PostgreSQL (external, localhost:5432)

## Access URLs

- **Main Site**: https://portal.srpsid-dss.gos.pk
- **Mergin Maps**: https://portal.srpsid-dss.gos.pk/mergin
- **Admin**: Configured and tested on QGIS and Android

## Docker Configuration

- **Port**: 8082 (internal)
- **Containers**: 6 (server, web, proxy, redis, celery-beat, celery-worker)
- **Compose File**: docker-compose-custom.yml
- **Data Location**: /mnt/c/mergin-data/

## PostgreSQL Database

- **Database Name**: mergin
- **User**: mergin_user
- **Host**: localhost (host.docker.internal from containers)
- **Port**: 5432

## Apache Configuration

- **SSL Certificate**: Let's Encrypt
- **Configuration**: /etc/apache2/sites-enabled/floodrisk.conf
- **Backup**: ~/mergin-deployment-backup/floodrisk.conf

## Quick Commands

```bash
# Check container status
docker compose -f ~/mergin-server/deployment/community/docker-compose-custom.yml ps

# View logs
docker logs merginmaps-server

# Restart services
cd ~/mergin-server/deployment/community
docker compose -f docker-compose-custom.yml restart

# Stop services
docker compose -f docker-compose-custom.yml down

# Start services
docker compose -f docker-compose-custom.yml up -d
```

## Version Control

This repository contains the deployment configuration for Mergin Maps CE.
For the source code, see: https://github.com/MerginMaps/server
