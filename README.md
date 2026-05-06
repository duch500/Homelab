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

---

## Infrastructure

### Proxmox Host
- 2FA enabled on root account (TOTP, recovery keys stored offline)
- Root SSH login disabled
- Key-based SSH only, scoped to trusted machines
- Monthly full backup to USB drive (`.vma` dumps)

### LXC 1 — DNS & Updates (Ubuntu)
**Purpose:** Network-wide ad blocking and DNS management

- **AdGuard Home** — DNS resolver with `*.lan` rewrite rules pointing to the reverse proxy; avg. response time ~4ms, ~18k queries/day, ~2k blocked/day
- **unattended-upgrades** — automatic security updates

### LXC 2 — Core Services (Ubuntu)
**Purpose:** Central hub for monitoring, proxying, and dashboard

- **Nginx Proxy Manager** — reverse proxy, routes `*.lan` domains to appropriate containers
- **Uptime Kuma** — monitors all services via HTTP/ping; sends alerts to a dedicated Discord channel on failure
- **Watchtower** — automatically pulls and updates Docker images
- **Homepage** — dashboard displaying all services, host stats, temperatures, weather, and quick links
- **unattended-upgrades** — automatic security updates

Services are organized into folders, each with its own `docker-compose.yml`. A Bash script handles starting and stopping all stacks.

### LXC 3 — Storage & Tools (Debian 13)
**Purpose:** File storage and utility services

- **Seafile** — self-hosted cloud storage (40 GB allocated); currently used for learning
- **Stirling PDF** — PDF manipulation tools; disabled when idle via shell alias to conserve RAM
- **IT-Tools** — collection of developer/sysadmin utilities
- **MeTube** — media downloader
- **Watchtower** — automatic Docker updates
- **unattended-upgrades** — automatic security updates

### LXC 4 — VPN Gateway (Tailscale)
**Purpose:** Secure remote access

- **Tailscale** — WireGuard-based VPN with 2FA; allows remote connection to the home network from any device
- DNS configured to use internal AdGuard Home for `*.lan` resolution when connected remotely

---

## Security Hardening

- Root SSH login disabled on **all** containers and the Proxmox host
- SSH key authentication only — no passwords
- 2FA on Proxmox root (TOTP) with offline recovery keys
- 2FA on Tailscale remote access
- Router firewall — no open inbound ports
- Automatic security updates on all machines (`unattended-upgrades`)
- Watchtower keeps all Docker services up to date

---

## Why I Built This

I started this project to move beyond theory and get hands-on experience with real infrastructure. Running a home lab forces you to actually understand how DNS resolution works, why reverse proxies matter, how VPNs operate at a network level, and what system hardening looks like in practice — not just on paper.

This lab supports my path toward CompTIA Security+ and a career in cybersecurity.

---

## What's Next

- [ ] Let's Encrypt certificates via DNS Challenge in Nginx Proxy Manager
- [ ] Automated off-site backups (replacing manual USB dumps)
- [ ] VLAN segmentation to isolate the server from the rest of the home network
- [ ] Secrets management (environment variables / Docker secrets instead of plain-text configs)
- [ ] Expand RAM to 16 GB DDR4 *(in transit)*

---

## Author

Maciej Adamiok — [github.com/duch500](https://github.com/duch500) · [TryHackMe](https://tryhackme.com/p/riktusempra05) · [LinkedIn](https://linkedin.com/in/MaciejAdamiok)
