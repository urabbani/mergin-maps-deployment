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

## User Management

All user management scripts are located in `~/` on the server.

### List Users

```bash
./list-users.sh
```

Output shows: ID, Username, Email, Active status, Admin status

### Create User + Add to Project

```bash
./add-surveyor.sh <username> <email> <password> <project_name> [role]
```

**Roles:**
- `reader` - Can view and sync only
- `editor` - Can edit and sync
- `writer` - Can edit, sync, and upload (default)
- `owner` - Full control including settings

**Examples:**
```bash
# Create surveyor with writer access to leftbank project
./add-surveyor.sh surveyor1 surveyor@gmail.com mypass123 leftbank

# Create surveyor with owner access
./add-surveyor.sh surveyor2 surveyor2@gmail.com pass456 leftbank owner
```

### Remove User from Project

Keeps the user account but removes project access.

```bash
./rm-project-member.sh <username> <project_name>
```

**Example:**
```bash
./rm-project-member.sh surveyor1 leftbank
```

### Delete User Entirely

⚠️ **Warning:** This permanently deletes the user account and removes them from all projects.

```bash
# Preview what will be deleted (SAFE)
./rm-user.sh <username>

# Actually delete the user (PERMANENT)
./rm-user.sh <username> --confirm
```

**Example:**
```bash
# Preview
./rm-user.sh surveyor1

# Confirm deletion
./rm-user.sh surveyor1 --confirm
```

### Create User via Flask (Direct)

```bash
docker exec merginmaps-server flask user create <username> <password> --email <email@example.com>
```

Note: This only creates the user. Use `add-surveyor.sh` to also grant project access.

## Version Control

This repository contains the deployment configuration for Mergin Maps CE.
For the source code, see: https://github.com/MerginMaps/server
