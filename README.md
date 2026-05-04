# 🖥️ Homelab Infrastructure & Cybersecurity Playground

A self-hosted homelab environment built on Proxmox, focused on learning cybersecurity, networking, and infrastructure management.

This project documents a hands-on approach to understanding real-world systems — including containerization, reverse proxying, DNS management, monitoring, and secure remote access.

---

## 🚀 Overview

The lab is built on a single-node setup using a repurposed enterprise machine:

- **Host:** Dell OptiPlex  
- **CPU:** Intel i5-6500  
- **RAM:** 16GB DDR4  
- **Storage:** 256GB SSD  
- **Hypervisor:** Proxmox VE  

The infrastructure is fully local (LAN-based), with remote access handled via VPN.

---

## 🧱 Architecture
  [ ISP Modem ]
  ↓
  [ Router ]
  ↓
  [ Proxmox Host - 192.168.50.100 ]
  ↓
┌──────────────────────────────┐
│ LXC                          │
├──────────────────────────────┤
│ AdGuard (DNS)                │
│ Core Services (Docker)       │
│ Storage & Tools              │
│ Tailscale (VPN)              │
└──────────────────────────────┘


---

## 📦 Services

### 🧠 DNS & Network

- **AdGuard Home**
  - Local DNS resolver
  - Custom domain: `*.lan → 192.168.50.98`
  - Average response time: ~4ms

---

### ⚙️ Core Services (Docker)

Hosted inside a dedicated LXC container:

- **Nginx Proxy Manager**
  - Reverse proxy for all services
  - Access via local domains (e.g. `service.lan`)

- **Uptime Kuma**
  - Service monitoring (HTTP / ping / Docker)
  - Discord webhook notifications

- **Homepage**
  - Dashboard with system stats and service links

- **Watchtower**
  - Automatic container updates

---

### 📁 Storage & Utility

- **Seafile** (not yet in production use)
- **Stirling PDF**
- **IT-Tools**
- **MeTube**

---

### 🔐 Remote Access

- **Tailscale VPN**
  - Secure remote access with 2FA
  - Integrated with local DNS

---

## 🔒 Security

- Root login via SSH disabled on all machines  
- SSH access via key-based authentication only  
- Separate sudo user for administration  
- Proxmox protected with 2FA (TOTP + recovery keys)  
- No open ports on router (LAN-only exposure)  
- VPN required for remote access  

---

## 💾 Backups

- Manual full-system backups (Proxmox `.vma` dumps)  
- Stored offline (USB drive)  
- No automated backup strategy (yet)  

---

## ⚠️ Limitations & Future Improvements

This is a learning environment, not production-grade infrastructure.

Planned improvements:

- [ ] Automated backup system (e.g. Proxmox Backup Server)
- [ ] SSL/TLS via Let's Encrypt (DNS Challenge)
- [ ] Secrets management (environment variables / vault)
- [ ] Network segmentation (VLANs)
- [ ] Centralized logging and alerting
- [ ] Infrastructure as Code (Ansible / Terraform)

---

## 🧪 Why I Built This

The goal of this homelab is to move beyond theory and understand:

- how services communicate in real environments  
- how DNS, reverse proxies, and containers interact  
- how to design and secure infrastructure from scratch  

This project is part of a broader learning path in cybersecurity and DevOps.

---

## 🛠️ Tech Stack

- **Virtualization:** Proxmox VE  
- **Containers:** LXC + Docker  
- **Networking:** AdGuard Home, Tailscale  
- **Reverse Proxy:** Nginx Proxy Manager  
- **Monitoring:** Uptime Kuma  
- **Automation:** Watchtower  

---

## 📚 Learning Focus

- Cybersecurity fundamentals (TryHackMe, Security+)  
- Networking and infrastructure design  
- Linux administration  
- Self-hosted service management  

---

## 👤 Author

Maciej Adamiok  
https://github.com/duch500
