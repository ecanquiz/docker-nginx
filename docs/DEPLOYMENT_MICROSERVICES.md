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

## 2. Repository Structure

Each service lives in its own folder inside `/root/microservices/`.

```bash
mkdir -p /root/microservices/{postgres,redis,mailhog,nest-api,nuxt-app,nginx}
```

### 2.1 Clone Repositories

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

### 2.2 Expected Folder Structure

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

## 3. Environment Variables

### 3.1 Postgres `.env`

```env
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<SECURE_PASSWORD>
POSTGRES_DB=<DATABASE_NAME>
PGDATA=pgdata
```

### 3.2 Redis `.env`

```env
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=<SECURE_PASSWORD>
```

### 3.3 Mailhog

>No `.env` file is required. Configuration is static.

### 3.4 NestJS `.env`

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

### 3.5 Nuxt `.env`

```env
NEST_API_URL=http://nest-api:3001
NUXT_PUBLIC_NEST_API_URL=http://<YOUR_DOMAIN>/api
NUXT_PUBLIC_NEST_WS_URL=ws://<YOUR_DOMAIN>

NUXT_PUBLIC_ENC_KEY=<SECURE_ENC_KEY>
NUXT_PUBLIC_ENCRYPTION_ENABLED=true
```

### 3.6 Nginx `.env`

```env
NGINX_PORT=80
NGINX_SSL_PORT=443

NUXT_UPSTREAM=nuxt-app:3000
NEST_UPSTREAM=nest-api:3001

API_VERSION=<v1>
SERVER_NAME=<YOUR_DOMAIN>

NODE_ENV=production
```

## 4. Database Initialization (3 Methods)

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

## 5. Local Testing (Simulating the Cloud)

Before pointing a real domain to the VPS, you can simulate it locally using two methods.

### 5.1 Option A: `/etc/hosts` (Simulate the Domain)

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

### 5.2 Option B: SSH Tunnel (Simulate localhost)

```bash
ssh -L 8080:localhost:80 root@<YOUR_VPS_IP>
```

>Keep this terminal open.

Visit `http://localhost:8080`.

>⚠️ Note: `crypto.subtle` works on `localhost` (it's considered secure by browsers), so no flags are needed.

Cleanup: Press `Ctrl + C` to close the tunnel.

## 6. Troubleshooting

### 6.1 `ENOTFOUND postgres` (NestJS cannot find Postgres)

**Cause:** Postgres is not running, or it's on a different network.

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

### 6.2 Postgres stuck in `Restarting` (Version 18 Issue)

**Cause:** `postgres:latest` (v18+) changed the data volume path from `/var/lib/postgresql/data` to `/var/lib/postgresql`.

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

### 6.3 Database `<DATABASE_NAME>` does not exist

**Cause:** `POSTGRES_DB` was added to `.env` after the container had already been initialized.

**Solution:**

```bash
# Option A: Recreate from scratch
rm -rf pgdata
docker compose down
docker compose up -d

# Option B: Create manually
docker exec -it postgres psql -U postgres -c "CREATE DATABASE \"<DATABASE_NAME>\";"
```

### 6.4 password authentication failed for user "postgres"

**Cause:** The volume `pgdata` was initialized with a different password (or no password), and the new `.env` password doesn't match.

**Solution:**

```bash
# Force the password to match the .env
docker exec -it postgres psql -U postgres -c "ALTER USER postgres WITH PASSWORD 'secret';"
```

Then restart NestJS:

```bash
docker compose restart nest-api
```

**If the problem persists:**

If the problem persists, the best thing to do is to recreate the Postgres container so that it correctly retrieves the environment variables. This way, the megachargers and seeders will have to run again.

**🧹 Step 1:** Stop and delete the container and its volume

Connect to the VPS and run:

```bash
cd /root/microservices/postgres

# Stop and delete the container (without -v so as not to delete the volume yet)
docker compose down

# Delete the pgdata folder (the bind mount volume)
rm -rf pgdata

# Verify that the folder no longer exists
ls -la
```

**🚀 Step 2: Restart Postgres (with the empty folder)**

```bash
docker compose up -d
```

Postgres will see that the `pgdata` folder is empty, it will initialize again and create the `ecommerce-db` database with the password that is in the `.env` (`secret`).

**🔍 Step 3: Verify that the database was created correctly**

```bash
# View the databases
docker exec -it postgres psql -U postgres -l

# You should see "ecommerce-db" in the list
```

** 🛠️ Paso 4: Correr las migraciones y seeders (desde tu local, vía túnel SSH)**

1. On your local machine, open the tunnel:

```bash
ssh -L 5433:localhost:5432 root@<YOUR_VPS_IP>
```
(Leave this terminal open).

2. In another local terminal, go to your NestJS repo and temporarily update the `.env`:

```env
DB_HOST=localhost
DB_PORT=5433
DB_DATABASE=ecommerce-db
DB_USERNAME=postgres
DB_PASSWORD=secret
```

3. Run migrations and seeders:

```bash
npm run migration:run
npm run db:seed:dev
```

4. Restores the local `.env` to its original values.

5. Close the tunnel (Ctrl + C).

** 🚀 Step 5: Restart NestJS **

```bash
cd /root/microservices/nest-api
docker compose restart nest-api
```

### 6.5 `crypto.subtle is undefined` (Encryption fails in browser)

**Cause:** Browsers block the Web Crypto API on non-secure origins (HTTP). Only localhost and HTTPS are considered secure.

**Solution:**

- **Development:** Use the Chrome flag `chrome://flags/#unsafely-treat-insecure-origin-as-secure`.

- **Production:** Configure SSL with Let's Encrypt (Certbot).

### 6.6 `502 Bad Gateway` on Nuxt

**Symptom:** Nginx throws 502, but Nest works.

**Cause:** Nuxt is listening on port `3001` instead of `3000`.

**Solution:**

```bash
docker compose logs nuxt-app
```

If it says `Listening on http://0.0.0.0:3001`, ensure `PORT=3000` is explicitly set in the `environment`: block of the `nuxt-app` service in `docker-compose.yml`.

### 6.7 `404 Not Found` on `/api/*` routes

**Cause:** Nginx is forwarding `/api/*` to NestJS instead of Nuxt/Nitro, or the rewrite rule is duplicated.

**Solution:** In the current architecture, `/api/` routes go to Nuxt (Nitro), which then calls NestJS internally. Ensure the `location /api/` block is **commented out** in `nginx.conf.template`.

## 6.8 Login returns `200 OK` but shows `can't access property "user"`

**Cause:** The backend is returning an encrypted error (e.g., 401), and the frontend is not decrypting it before reading `.user`.

**Solution:** Ensure the encryption plugin (`01-encryption.client.ts`) handles errors and calls `JSON.parse` on the decrypted response.

## 7. SSL Configuration (Let's Encrypt)

Once the domain is pointing to the VPS:

```bash
# 1. Stop Nginx to free port 80
cd /root/microservices/nginx
docker compose down

# 2. Obtain the certificate (standalone mode)
certbot certonly --standalone -d <YOUR_DOMAIN> -d www.<YOUR_DOMAIN>

# 3. Copy certificates to the Nginx project folder
mkdir -p /root/microservices/nginx/certs
cp /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem /root/microservices/nginx/certs/
cp /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem /root/microservices/nginx/certs/
chmod 644 /root/microservices/nginx/certs/*.pem

# 4. Uncomment the PRODUCTION lines in docker-compose.yml (certs volume)
# and nginx.conf.template (listen 443 ssl + ssl_certificate lines)

# 5. Restart Nginx
docker compose up -d

# 6. Update .env to use HTTPS/WSS
# 6.1 Nginx .env
# SERVER_NAME=yourdomain.com
# 6.1. Nuxt .env
# NUXT_PUBLIC_NEST_API_URL=https://<YOUR_DOMAIN>/api
# NUXT_PUBLIC_NEST_WS_URL=wss://<YOUR_DOMAIN>

# 7. Restart affected containers
cd /root/microservices/ngnix
docker compose down
docker compose up -d
cd /root/microservices/nuxt-app
docker compose down
docker compose up -d
```

**Automatic Renewal**

Certbot automatically sets up a cron job or systemd timer to renew the certificate before it expires (every 90 days). You don't need to do anything manually.

## 8. Production Checklist

- □ VPS firewall allows ports 22, 80, 443.
- □ Docker network `app-network` exists.
- □ All 6 containers are running (`docker ps`).
- □ Database is initialized (migrations + seeders).
- □ `.env` files are configured with production values.
- □ DNS A record points to the VPS IP.
- □ SSL certificate is obtained and configured.
- □ Nginx is serving HTTPS (port 443).
- □ Nuxt `.env` uses `https://` and `wss://`.
- □ PWA is installable on mobile devices.

## 9 Backups (Maintenance)

It is critical to back up both the database and the Docker volumes regularly.

### Backup the Database

```bash
docker exec postgres pg_dump -U postgres <DATABASE_NAME> > backup_$(date +%Y%m%d).sql
```

### Backup Docker Volumes
```
tar -czf volumes_backup_$(date +%Y%m%d).tar.gz /var/lib/docker/volumes/
```

>⚠️ Best Practice: Automate these commands with a `cron` job and store the backups in a remote location (e.g., S3, Backblaze B2) to survive a VPS failure.

**Last updated: 2026-12-08**

**Status: ✅ Ready for Production**
