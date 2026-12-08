# Troubleshooting Quick Reference

This is a quick-reference guide for common errors encountered during deployment. For full context and solutions, see `DEPLOYMENT_MICROSERVICES.md`.

| Error | Likely Cause | Quick Fix |
|-------|--------------|-----------|
| `ENOTFOUND postgres` | Postgres is down or not on `app-network`. | `docker ps` → check if `Restarting`. Restart Postgres. |
| Postgres stuck in `Restarting` | Postgres 18 changed volume path. | Update volume to `/var/lib/postgresql` and remove old `pgdata`. |
|Database `<DATABASE_NAME>` does not exist|`POSTGRES_DB` was added to `.env` after the container had already been initialized.|`docker exec -it postgres psql -U postgres -c "CREATE DATABASE \"<DATABASE_NAME>\";"`|
| `password authentication failed` | Volume `pgdata` has old password. | `docker exec -it postgres psql -U postgres -c "ALTER USER postgres WITH PASSWORD 'secret';"` |
| `crypto.subtle is undefined` | Browser blocks crypto on HTTP. | Use Chrome flag or configure SSL (production). |
| `502 Bad Gateway` on Nuxt | Nuxt listening on wrong port. | Ensure `PORT=3000` in `nuxt-app` environment. |
| `404 Not Found` on `/api/*` | Nginx routes `/api/` to Nest instead of Nuxt. | Comment out `location /api/` in `nginx.conf.template`. |
| `can't access property "user"` | Encrypted error not decrypted. | Ensure plugin uses `JSON.parse` on decrypted response. |
| `apt: command not found` | OS is AlmaLinux, not Ubuntu. | Use `dnf` instead of `apt`. |
| `No match for argument: certbot` | EPEL repo not enabled. | `dnf install -y epel-release` then retry. |
| Certbot fails to validate | Nginx still running on port 80. | `docker compose down` before running Certbot. |
```

