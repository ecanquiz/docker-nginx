# VPS Server Setup Guide (Phase 2 - Cloud)

This document outlines the steps to configure a fresh Virtual Private Server (VPS) to host the application infrastructure.

**Server Specs used in this guide:**
- **OS:** AlmaLinux 9 (RHEL-based) / Ubuntu 22.04 (Debian-based)
- **VPS IP:** `<YOUR_VPS_IP>`
- **User:** `root`

---

## 1. System Update & Basic Tools

Connect to your server via SSH: `ssh root@<YOUR_VPS_IP>`

Identify your OS to run the correct commands:
```bash
cat /etc/os-release
```

### For Ubuntu (Debian-based)

```bash
apt update && apt upgrade -y
apt install -y curl git nano ufw
```

### For AlmaLinux / Rocky / CentOS (RHEL-based)

```bash
dnf update -y
dnf install -y curl git nano firewalld
```

## 2. Firewall Configuration

Configure the firewall to allow SSH (to avoid lockout) and HTTP/HTTPS traffic.

### For Ubuntu (UFW)

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status
```

### For AlmaLinux (firewalld)

```bash
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
firewall-cmd --list-all
```

>⚠️ IMPORTANT PROVIDER NOTE:
>
>Many VPS providers (Hetzner, DigitalOcean, AWS) have a Cloud Firewall in their web control panel. You MUST also open ports 22 (SSH), 80 (HTTP), and 443 (HTTPS) there. If the provider blocks it, the OS firewall won't matter.

## 3. Docker Installation

The official Docker script detects the OS and installs the correct packages automatically.

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

Enable and start the Docker service:

```bash
systemctl start docker
systemctl enable docker
```

Verify installation:

```bash
docker --version
docker compose version
```

## 4. Login to GitHub Container Registry (GHCR)

Since the application images (Nest, Nuxt) are private, the server must authenticate to pull them. Use a GitHub Personal Access Token (PAT) with `read:packages` permissions.

```bash
export GHCR_PAT="<YOUR_GITHUB_TOKEN>"
echo "$GHCR_PAT" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin

# or more directly
echo "<YOUR_GITHUB_TOKEN>" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin
```

(Expected output: `Login Succeeded`)

## 5. Create the Shared Network

All containers will communicate through this network.

```bash
docker network create app-network
```

## 6. Install Certbot (for SSL)

To obtain free SSL certificates from Let's Encrypt:

### For Ubuntu

```bash
apt install -y certbot python3-certbot-nginx
```

### For AlmaLinux (requires EPEL repository)

```bash
dnf install -y epel-release
dnf install -y certbot python3-certbot-nginx
```

## 7. Security Hardening (Optional but Recommended)

### Install Fail2ban (brute-force protection)

```bash
# Ubuntu
apt install -y fail2ban
# AlmaLinux
dnf install -y fail2ban

systemctl enable fail2ban
systemctl start fail2ban
```

### Disable root password login (use SSH keys only)

```bash
nano /etc/ssh/sshd_config
# Set: PermitRootLogin prohibit-password
systemctl restart sshd
```
