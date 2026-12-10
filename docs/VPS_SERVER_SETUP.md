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

## 7. Security Hardening

### 7.1 Why is this necessary?

When you expose a VPS to the internet, automated bots will immediately start scanning ports and attempting brute-force attacks against SSH. A typical log entry looks like this:

```text
Last failed login: Thu Dec 10 14:26:01 UTC 2026 from 77.239.124.50 on ssh:notty
There were 4537 failed login attempts since the last successful login.
```

This is **not a sign of compromise** (the attempts failed), but it is a sign that your server needs protection. Without hardening, a weak or reused password could be guessed, and the bot could gain access.

The following steps implement **Fail2ban** to automatically block attacking IPs and (optionally) change the SSH port to reduce noise.

### 7.2 Install Fail2ban (brute-force protection)

Fail2ban monitors SSH logs and, after a configurable number of failed attempts, uses the firewall to ban the offending IP for a period of time.

**For Ubuntu (Debian-based)**
```bash
apt update
apt install -y fail2ban
```

**For AlmaLinux (RHEL-based)**
```bash
dnf install -y epel-release
dnf install -y fail2ban fail2ban-firewalld
```

>⚠️ Note: On AlmaLinux, `fail2ban-firewalld` is required so Fail2ban can communicate with firewalld to add/remove bans.

### 7.3 Configure Fail2ban

Create a local configuration file that overrides the defaults. This file is not overwritten on updates.

```bash
nano /etc/fail2ban/jail.local
```

Paste the following configuration:

```ini
[DEFAULT]
# Never ban localhost or yourself
ignoreip = 127.0.0.1/8 ::1

# Ban duration (1 hour)
bantime  = 1h

# Time window for counting failures (10 minutes)
findtime = 10m

# Number of failures before banning
maxretry = 5

# Incremental banning for repeat offenders (optional but recommended)
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 1w

[sshd]
enabled = true
port    = ssh
backend = systemd
```

What this does:
- After 5 failed login attempts within 10 minutes, the IP is banned for 1 hour.
- If the same IP tries again after the ban, the ban duration doubles (2h, 4h, etc.) up to 1 week.

### 7.4 Enable and start Fail2ban

```bash
systemctl enable --now fail2ban
systemctl status fail2ban
```

Check the status of the SSH jail:

```bash
fail2ban-client status sshd
```

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 11
|  |- Total failed:     433
|  `- Journal matches:  _SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned: 3
   |- Total banned:     3
   `- Banned IP list:   77.239.124.148 77.239.124.50 195.178.110.26
```

If you see `Currently banned` with a non-zero value, Fail2ban is already protecting your server.

### 7.5 (Optional) Change the SSH port

>⚠️ **WARNING:** This step is optional and carries a risk of locking yourself out. **Do not attempt it unless you have console/VNC access to your VPS provider's control panel.** If you make a mistake, you will need that access to recover.

Changing the SSH port from the default `22` reduces the noise from automated scanners by 99%. Bots target port 22 exclusively, so a different port means they won't even knock on your door.

**Step 1: Open the new port in the firewall**

```bash
# For AlmaLinux (firewalld)
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --reload

# For Ubuntu (ufw)
ufw allow 2222/tcp
```

**Step 2: Edit the SSH configuration**

```bash
nano /etc/ssh/sshd_config
```

Find the line `#Port 22` and change it to:

```text
Port 2222
```

Save and exit.

**Step 3: Restart SSH**

```bash
systemctl restart sshd
```

**Step 4:** Test immediately in a new terminal

Do **not** close your current session. Open a new terminal and try:

```bash
ssh -p 2222 root@<YOUR_VPS_IP>
```

If it works, you can safely close the old session. If it fails, revert the changes in `/etc/ssh/sshd_config` and restart `sshd` from the still-open session.

### 7.6 (Optional) Disable root password login (use SSH keys only)

This is the **most secure** configuration, but it requires you to have an SSH key pair set up and configured on the server. If you don't have one, do not attempt this step.

```bash
nano /etc/ssh/sshd_config
```

Set:

```text
PermitRootLogin prohibit-password
```

Restart SSH:

```bash
systemctl restart sshd
```

>⚠️ **WARNING:** If you disable password login without a working SSH key, you will be locked out of your server permanently (unless you have console access).

### 7.7 Summary of actions

Action|Risk|Benefit|
|-|-|-|
|Install Fail2ban|Low|Automatically blocks brute-force attackers.|
|Configure Fail2ban|Low|Customizes ban thresholds and durations.|
|Enable Fail2ban|Low|Activates protection immediately.|
|Change SSH port (optional)|Medium (lockout risk)|Reduces 99% of automated attacks.|
|Disable root password (optional)|High (lockout risk)|Maximum security, but requires SSH keys.|

For most deployments, **steps 7.2 through 7.4 are sufficient**. The optional steps (7.5 and 7.6) should only be attempted if you have a clear recovery plan (console access via your VPS provider).

