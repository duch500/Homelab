# Home Lab — Proxmox VE

A self-hosted home lab built on a repurposed Dell OptiPlex, running Proxmox VE with multiple LXC containers. Designed to learn infrastructure management, networking, and cybersecurity concepts hands-on.

> **Note:** This repository contains documentation only. No credentials, IP addresses, or sensitive configuration files are committed.

---

## Hardware

| Component | Spec |
|-----------|------|
| Machine | Dell OptiPlex |
| CPU | Intel Core i5-6500 |
| RAM | 16 GB DDR4 |
| Storage | 256 GB SSD |
| Hypervisor | Proxmox VE |
| Storage backend | LVM |

---

## Network Overview

```
ISP Coax → Modem → Router → Dell OptiPlex (Proxmox host)
```

- Router ports closed — no external exposure
- Internal DNS via AdGuard Home with `*.lan` rewrite
- Remote access via Tailscale VPN (2FA required)
- Reverse proxy via Nginx Proxy Manager — services accessible by name (e.g. `agh.lan`) instead of IP:port
- Internal TLS via wildcard certificate issued by a self-hosted step-ca CA (`*.lan`)

---

## Infrastructure

### Proxmox Host — `192.168.50.100`
- 2FA enabled on root account (TOTP, recovery keys stored offline)
- Root SSH login disabled
- Key-based SSH only, scoped to trusted machines
- Monthly full backup to USB drive (`.vma` dumps)

---

### LXC 99 — DNS (Ubuntu)
**Purpose:** Network-wide ad blocking and DNS management

| Service | Description |
|---------|-------------|
| **AdGuard Home** | DNS resolver with `*.lan` rewrite rules pointing to the reverse proxy; avg. ~4 ms response time, ~18k queries/day, ~2k blocked/day |
| **unattended-upgrades** | Automatic security updates |

---

### LXC 98 — Core Services (Ubuntu)
**Purpose:** Central hub for monitoring, proxying, and dashboard

| Service | Description |
|---------|-------------|
| **Nginx Proxy Manager** | Reverse proxy — routes `*.lan` domains to the appropriate containers |
| **Uptime Kuma** | Monitors all services via HTTP/ping; sends alerts to a dedicated Discord channel on failure |
| **Homepage** | Dashboard displaying all services, host stats, temperatures, weather, and quick links |

---

### LXC 95 — Storage & Tools (Debian)
**Purpose:** File storage and utility services

Services are organized into separate folders, each with its own `docker-compose.yml`. Two shell scripts handle lifecycle management:
- `start.sh` — brings up all Docker Compose stacks in this container
- `stop.sh` — tears down all stacks

| Service | Description |
|---------|-------------|
| **ConvertX** | File format converter |
| **IT-Tools** | Collection of developer/sysadmin utilities |
| **MeTube** | Media downloader |
| **Seafile** | Self-hosted cloud storage (40 GB allocated); currently used for learning |
| **Stirling PDF** | PDF manipulation tools; disabled when idle via shell alias to conserve RAM |
| **Watchtower** | Automatic Docker image updates |

---

### LXC 94 — Internal CA (inactive)
**Purpose:** Self-hosted certificate authority for internal TLS

- Runs **step-ca** — issued the wildcard `*.lan` certificate used by Nginx Proxy Manager
- Currently **inactive**; will be restarted when the certificate approaches expiry for renewal
- No services depend on it being online outside of certificate issuance

---

### LXC 90 — VPN Gateway
**Purpose:** Secure remote access

| Service | Description |
|---------|-------------|
| **Tailscale** | WireGuard-based VPN with 2FA; allows remote connection to the home network from any device |

DNS is configured to use internal AdGuard Home for `*.lan` resolution when connected remotely.

---

### Temporary Containers (Project-scoped)

These containers were added for a specific university project. Their configuration may change as the project evolves.

#### LXC 61 — Photo Management
| Service | Description |
|---------|-------------|
| **Immich** | Self-hosted photo and video backup; mounts media storage from LXC 63 via SMB |

#### LXC 60 — Media Server
| Service | Description |
|---------|-------------|
| **Jellyfin** | Media streaming server; mounts media from LXC 63 via SMB |
| **Navidrome** | Music streaming server; mounts music library from LXC 63 via SMB |

#### LXC 63 — File Server (shared storage backend)
**Purpose:** Centralized file storage shared across media-related containers

| Service | Description |
|---------|-------------|
| **Samba** | SMB share — exposes storage volumes consumed by Immich, Jellyfin, and Navidrome |
| **FileBrowser** | Web UI for browsing and managing files on the SMB share |

---

## Security Hardening

- Root SSH login disabled on **all** containers and the Proxmox host
- SSH key authentication only — no passwords
- 2FA on Proxmox root (TOTP) with offline recovery keys
- 2FA on Tailscale remote access
- Router firewall — no open inbound ports
- Internal TLS via wildcard certificate from self-hosted step-ca CA
- Automatic security updates on all machines (`unattended-upgrades`)
- Watchtower keeps all Docker services up to date

---

## Why I Built This

I started this project to move beyond theory and get hands-on experience with real infrastructure. Running a home lab forces you to actually understand how DNS resolution works, why reverse proxies matter, how VPNs operate at a network level, and what system hardening looks like in practice — not just on paper.

This lab supports my path toward CompTIA Security+ and a career in cybersecurity.

---

## What's Next

- [ ] Expand storage with additional HDDs for Jellyfin and Immich media libraries
- [ ] VLAN segmentation to isolate the server from the rest of the home network
- [ ] Automated off-site backups (replacing manual USB dumps)
- [ ] Secrets management (environment variables / Docker secrets instead of plain-text configs)

---

## Author

Maciej Adamiok — [github.com/duch500](https://github.com/duch500) · [TryHackMe](https://tryhackme.com/p/riktusempra05) · [LinkedIn](https://linkedin.com/in/MaciejAdamiok)
