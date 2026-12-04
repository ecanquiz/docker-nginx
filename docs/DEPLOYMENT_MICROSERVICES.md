# Microservices Deployment Guide (VPS)

Complete guide to deploy the E-Commerce platform on a VPS using a distributed microservices architecture.

## 📖 Table of Contents
- Architecture Overview
- VPS Preparation
- Repository Structure
- Environment Variables
- Database Initialization (3 Methods)
- Local Testing (Simulating the Cloud)
- Troubleshooting
- Next Steps (Production)

## 1. Architecture Overview

The application is composed of 6 independent containers, all connected through a shared Docker network called `app-network`.

```text
┌─────────────────────────────────────────────────────────────┐
│                    USER BROWSER                             │
│              http://<YOUR_DOMAIN>                           │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       NGINX                                 │
│                    (Reverse Proxy)                          │
│                       :80, :443                             │
└───────────────────────────┬─────────────────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
    ┌──────────────────┐      ┌──────────────────┐
    │   Nuxt (SSR)     │      │   NestJS API     │
    │   :3000          │      │   :3001          │
    └──────────────────┘      └──────────────────┘
              │                           │
              └─────────────┬─────────────┘
                            │
                   ┌────────▼────────┐
                   │  app-network    │
                   └────────┬────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
   ┌────▼────┐        ┌────▼────┐        ┌────▼─────┐
   │Postgres │        │  Redis  │        │ Mailhog  │
   └─────────┘        └─────────┘        └──────────┘
```

|Container|Image|Role|
|-|-|-|
|`postgres`|`postgres:17-alpine`|Relational database|
|`redis`|`redis:latest`|Cache / Sessions|
|`mailhog`|`mailhog/mailhog`|Email testing (development)|
|`nest-api`|`ghcr.io/<USER>/nest-api:<TAG>`|REST API|
|`nuxt-app`|`ghcr.io/<USER>/nuxt-app:<TAG>`|Frontend (SSR + Client)|
|`nginx`|`nginx:alpine`|Reverse Proxy|

>⚠️ Important: Only Nginx exposes ports to the internet (`80`, `443`). All other containers are internal.

## 2. VPS Preparation

### 2.1 System Update & Essential Tools

```bash
# Ubuntu / Debian
apt update && apt upgrade -y
apt install -y curl git nano ufw

# AlmaLinux / Rocky / CentOS
dnf update -y
dnf install -y curl git nano firewalld
```

### 2.2 Firewall

```bash

# Ubuntu (UFW)
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status

# AlmaLinux (firewalld)
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

>⚠️ Note: Some VPS providers (Hetzner, DigitalOcean, AWS) also have a Cloud Firewall in their panel. You must open ports 22, 80, and 443 there as well.

### 2.3 Docker Installation

```bash

curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
systemctl start docker
systemctl enable docker
docker --version
docker compose version
```

### 2.4 Login to GitHub Container Registry (GHCR)

Since the application images are private, the server must authenticate to pull them.

```bash
export GHCR_PAT="<YOUR_GITHUB_TOKEN>"
echo "$GHCR_PAT" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin

# or more directly

echo "<YOUR_GITHUB_TOKEN>" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin
```

>Generate a Personal Access Token (PAT) with `read:packages` permissions.

### 2.5 Create the Shared Network

```bash
docker network create app-network
```

## 3. Repository Structure

Each service lives in its own folder inside `/root/microservices/`.

```bash
mkdir -p /root/microservices/{postgres,redis,mailhog,nest-api,nuxt-app,nginx}
```

### 3.1 Clone Repositories

```bash

# Infrastructure
cd /root/microservices/postgres && git clone <POSTGRES_REPO_URL> .
cd /root/microservices/redis && git clone <REDIS_REPO_URL> .
cd /root/microservices/mailhog && git clone <MAILHOG_REPO_URL> .
cd /root/microservices/nginx && git clone <NGINX_REPO_URL> .

# Applications (only docker-compose.yml and .env are needed)
cd /root/microservices/nest-api && git clone <NEST_REPO_URL> .
rm -rf src/ test/ package.json package-lock.json tsconfig*.json Dockerfile .github/ .gitignore

cd /root/microservices/nuxt-app && git clone <NUXT_REPO_URL> .
rm -rf app/ server/ public/ components/ package.json package-lock.json nuxt.config.ts Dockerfile .github/ .gitignore
```

### 3.2 Expected Folder Structure

```text

/root/microservices/
├── postgres/
│   ├── docker-compose.yml
│   └── .env
├── redis/
│   ├── docker-compose.yml
│   └── .env
├── mailhog/
│   └── docker-compose.yml
├── nest-api/
│   ├── docker-compose.yml
│   └── .env
├── nuxt-app/
│   ├── docker-compose.yml
│   └── .env
└── nginx/
    ├── docker-compose.yml
    ├── nginx.conf.template
    └── .env
```

## 4. Environment Variables

### 4.1 Postgres `.env`

```env
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<SECURE_PASSWORD>
POSTGRES_DB=<DATABASE_NAME>
PGDATA=pgdata
```

### 4.2 Redis `.env`

```env
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=<SECURE_PASSWORD>
```

### 4.3 Mailhog

>No `.env` file is required. Configuration is static.

### 4.4 NestJS `.env`

```env
NODE_ENV=production
PORT=3001
API_VERSION=<v1>

DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=<DATABASE_NAME>
DB_USERNAME=<DB_USER>
DB_PASSWORD=<SECURE_PASSWORD>

REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=<SECURE_PASSWORD>

MAIL_HOST=mailhog
MAIL_PORT=1025

JWT_SECRET=<SECURE_JWT_SECRET>
JWT_EXPIRES_IN=1h

ENC_KEY=<SECURE_ENC_KEY>
ENCRYPTION_ENABLED=true
```

### 4.5 Nuxt `.env`

```env
NEST_API_URL=http://nest-api:3001
NUXT_PUBLIC_NEST_API_URL=http://<YOUR_DOMAIN>/api
NUXT_PUBLIC_NEST_WS_URL=ws://<YOUR_DOMAIN>

NUXT_PUBLIC_ENC_KEY=<SECURE_ENC_KEY>
NUXT_PUBLIC_ENCRYPTION_ENABLED=true
```

### 4.6 Nginx `.env`

```env
NGINX_PORT=80
NGINX_SSL_PORT=443

NUXT_UPSTREAM=nuxt-app:3000
NEST_UPSTREAM=nest-api:3001

API_VERSION=<v1>
SERVER_NAME=<YOUR_DOMAIN>

NODE_ENV=production
```

## 5. Database Initialization (3 Methods)

The production `Dockerfile` only copies `dist/` and installs production dependencies. It lacks `tsx` and the `src/` folder, so **migrations cannot run inside the production container**.

Choose one of the following methods:

### 🅰️ Method A: Ephemeral "Migrator" Container

Builds a temporary image, runs migrations, and destroys it.

```bash
bash

# 1. Clone the source code
cd /root
git clone <NEST_REPO_URL> e-commerce-nest
cd e-commerce-nest

# 2. Build the migrator image
docker build -t nest-migrator -f Dockerfile.dev .

# 3. Run migrations
docker run --rm \
  --network app-network \
  --env-file /root/microservices/nest-api/.env \
  -e DB_HOST=postgres \
  -e REDIS_HOST=redis \
  -e MAIL_HOST=mailhog \
  nest-migrator npm run migration:run

# 4. Run seeders (choose one)
docker run --rm --network app-network --env-file /root/microservices/nest-api/.env \
  -e DB_HOST=postgres -e REDIS_HOST=redis -e MAIL_HOST=mailhog \
  nest-migrator npm run db:seed:dev    # Fake data (staging)

docker run --rm --network app-network --env-file /root/microservices/nest-api/.env \
  -e DB_HOST=postgres -e REDIS_HOST=redis -e MAIL_HOST=mailhog \
  nest-migrator npm run db:seed         # Essential data (production)

# 5. Cleanup
cd /root
rm -rf e-commerce-nest
docker rmi nest-migrator
```

### 🅱️ Method B: SSH Tunnel (Run migrations from local machine)

Executes migrations from your local machine, connecting through an encrypted SSH tunnel.

```bash
# 1. Open the tunnel (on your local machine)
ssh -L 5433:localhost:5432 root@<YOUR_VPS_IP>
```

>Keep this terminal open.

```bash
# 2. Update local .env temporarily
# In ~/path/to/e-commerce-nest/.env
DB_HOST=localhost
DB_PORT=5433
```

```bash
# 3. Run migrations (on your local machine)
cd ~/path/to/e-commerce-nest
npm run migration:run
npm run db:seed:dev   # or db:seed
```

```bash
# 4. Restore local .env to original values
# 5. Close the tunnel: Ctrl + C
```

### 🅲 Method C: Run in a Development Container (Not Recommended for Production)

>⚠️ Warning: Consumes excessive RAM and causes downtime. Only for quick testing.

```bash
cd /root/microservices/nest-api
docker compose -f docker-compose.dev.yml run --rm nest-api npm run migration:run
docker compose -f docker-compose.dev.yml run --rm nest-api npm run db:seed:dev
```

### ✅ Verify Migrations

```bash
ssh root@<YOUR_VPS_IP>
docker exec -it postgres psql -U postgres -d <DATABASE_NAME> -c "SELECT COUNT(*) FROM users;"
```

## 6. Local Testing (Simulating the Cloud)

Before pointing a real domain to the VPS, you can simulate it locally using two methods.

### 6.1 Option A: `/etc/hosts` (Simulate the Domain)

```bash
sudo cp /etc/hosts /etc/hosts.backup
sudo nano /etc/hosts
```

Add this line:

```text
<YOUR_VPS_IP> yourdomain.test
```

Verify:

```bash
ping -c 1 yourdomain.test
```

Then visit `http://yourdomain.test`.

>For Chrome users: Enable the flag `chrome://flags/#unsafely-treat-insecure-origin-as-secure` and add `http://yourdomain.test`. This is required because `crypto.subtle` is blocked on non-HTTPS domains.
>
>For Firefox users: Create a new String preference in `about:config` called `dom.securecontext.allowlist` with value `yourdomain.test`.

Cleanup: Remove the line from `/etc/hosts` when done.

### 6.2 Option B: SSH Tunnel (Simulate localhost)

```bash
ssh -L 8080:localhost:80 root@<YOUR_VPS_IP>
```

>Keep this terminal open.

Visit `http://localhost:8080`.

>⚠️ Note: `crypto.subtle` works on `localhost` (it's considered secure by browsers), so no flags are needed.

Cleanup: Press `Ctrl + C` to close the tunnel.

## 7. Troubleshooting

### 7.1 `ENOTFOUND postgres` (NestJS cannot find Postgres)

Cause: Postgres is not running, or it's on a different network.

**Solution:**

```bash
docker ps | grep postgres
```

If it says `Restarting`, check logs:

```bash
docker logs postgres
```

Ensure both containers are on `app-network`:

```bash
docker network inspect app-network
```

7.2 Postgres stuck in `Restarting` (Version 18 Issue)

Cause: `postgres:latest` (v18+) changed the data volume path from `/var/lib/postgresql/data` to `/var/lib/postgresql`.

**Solution:**

1. Update `docker-compose.yml`:

```yaml
volumes:
  - './${PGDATA}:/var/lib/postgresql'
```

2. Remove old data and restart:

```bash
rm -rf pgdata
docker compose down
docker compose up -d
```

### 7.3 Database `<DATABASE_NAME>` does not exist

Cause: `POSTGRES_DB` was added to `.env` after the container had already been initialized.

**Solution:**

```bash
# Option A: Recreate from scratch
rm -rf pgdata
docker compose down
docker compose up -d

# Option B: Create manually
docker exec -it postgres psql -U postgres -c "CREATE DATABASE \"<DATABASE_NAME>\";"
```

### 7.4 `crypto.subtle is undefined` (Encryption fails in browser)

**Cause:** Browsers block the Web Crypto API on non-secure origins (HTTP). Only localhost and HTTPS are considered secure.

**Solution:**

- **Development:** Use the Chrome flag `chrome://flags/#unsafely-treat-insecure-origin-as-secure`.

- **Production:** Configure SSL with Let's Encrypt (Certbot).

### 7.5 `502 Bad Gateway` on Nuxt

**Symptom:** Nginx throws 502, but Nest works.

**Cause:** Nuxt is listening on port `3001` instead of `3000`.

**Solution:**

```bash
docker compose logs nuxt-app
```

If it says `Listening on http://0.0.0.0:3001`, ensure `PORT=3000` is explicitly set in the `environment`: block of the `nuxt-app` service in `docker-compose.yml`.

### 7.6 `404 Not Found` on `/api/*` routes

**Cause:** Nginx is forwarding `/api/*` to NestJS instead of Nuxt/Nitro, or the rewrite rule is duplicated.

**Solution:** In the current architecture, `/api/` routes go to Nuxt (Nitro), which then calls NestJS internally. Ensure the `location /api/` block is **commented out** in `nginx.conf.template`.

## 7.7 Login returns `200 OK` but shows `can't access property "user"`

**Cause:** The backend is returning an encrypted error (e.g., 401), and the frontend is not decrypting it before reading `.user`.

**Solution:** Ensure the encryption plugin (`01-encryption.client.ts`) handles errors and calls `JSON.parse` on the decrypted response.

## 8. Next Steps (Production)

### 8.1 Domain & DNS

1. Purchase a domain (Namecheap, Cloudflare, etc.).
2. Create an A record pointing to `<YOUR_VPS_IP>`.
3. Wait for propagation (15 min – 24 hours).

### 8.2 Update Environment Variables

```bash
# Nginx .env
SERVER_NAME=yourdomain.com

# Nuxt .env
NUXT_PUBLIC_NEST_API_URL=https://yourdomain.com/api
NUXT_PUBLIC_NEST_WS_URL=wss://yourdomain.com

# Restart affected containers
docker compose -f /root/microservices/nginx/docker-compose.yml up -d
docker compose -f /root/microservices/nuxt-app/docker-compose.yml up -d
```

### 8.3 SSL with Let's Encrypt (Certbot)

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Certbot will automatically:

- Obtain a free SSL certificate.
- Configure Nginx to use HTTPS.
- Set up automatic renewal.

### 8.4 Security Hardening

```bash
# Install Fail2ban (brute-force protection)
apt install -y fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Disable root password login (use SSH keys only)
nano /etc/ssh/sshd_config
# Set: PermitRootLogin prohibit-password
systemctl restart sshd
```

### 8.5 Backups

```bash
# Backup the database
docker exec postgres pg_dump -U postgres <DATABASE_NAME> > backup_$(date +%Y%m%d).sql

# Backup Docker volumes
tar -czf volumes_backup_$(date +%Y%m%d).tar.gz /var/lib/docker/volumes/
```

**Last updated: 2026-12-04**

**Status: ✅ Ready for Production (pending domain + SSL)**