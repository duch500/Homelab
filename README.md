# Home Lab - Proxmox VE, OPNsense & VLAN Segmentation

A self-hosted home lab built to learn infrastructure, networking, and security engineering by running them for real - not in a course sandbox. What started as a repurposed Dell OptiPlex running a handful of containers is now a segmented network with its own router, managed switch, NAS, monitoring stack, and off-site backups.

> **Note:** Documentation only. No credentials, keys, addressing plans, or configuration files are committed. Internal topology details are deliberately generalized.

---

## Current Architecture

```
ISP (HFC/DOCSIS) → OPNsense firewall/router → managed switch → { Proxmox host · NAS · Wi-Fi AP · clients }
```

Three physical machines, one managed switch, one access point, seven VLANs.

| Role | Platform |
|------|----------|
| Hypervisor | Proxmox VE on Dell OptiPlex (i5-6500, 32 GB DDR4, 1TB SSD) |
| Firewall / router | OPNsense on a fanless mini-PC (Intel N150, 2.5 GbE) |
| Storage | TrueNAS SCALE on a custom-built NAS (N150 board, 6× SATA, ZFS) |
| Switching | TP-Link Omada managed switch (2.5 GbE + SFP+), controller self-hosted as an LXC |
| Wi-Fi | TP-Link Omada access point, SSID-to-VLAN mapping |
| Power | Line-interactive UPS with NUT - firewall as master, Proxmox and NAS as clients |

---

## Network Segmentation

The network is split into seven VLANs, each with its own subnet, DHCP scope, and firewall policy. All inter-VLAN routing happens on OPNsense; the switch handles layer 2 only.

| VLAN | Purpose |
|------|---------|
| **Admin** | Management access only - hidden SSID plus one dedicated wired access port. No services live here by design. |
| **Home** | Household devices. Reaches the internet and a defined set of self-hosted services; nothing else. |
| **IoT** | Untrusted smart devices. Internet plus forced DNS - no lateral access. |
| **Guest** | Visitor Wi-Fi. Internet plus forced DNS, fully isolated from every internal segment. |
| **Services** | All LXC workloads and the hypervisor management interface. |
| **DMZ** | Reserved for future internet-facing services; isolated by default. |
| **Storage** | NAS only. Reachable from Services for file shares; the hypervisor has a second interface here so bulk storage traffic switches at layer 2 instead of crossing the router. |

Plus a dedicated **out-of-band management link** - a direct point-to-point connection from a laptop to the firewall that bypasses the switch entirely. This exists specifically so a misconfigured switch or VLAN change can never lock me out of my own network. It has earned its keep several times.

### Firewall Policy

Every interface follows the same rule pattern, applied consistently:

```
1. pass    → explicit exceptions (only what this segment genuinely needs)
2. reject  → all other internal networks
3. pass    → internet
```

Deliberate choices behind it:

- **`reject`, not `block`, for internal traffic** - clients get an immediate refusal instead of hanging on timeouts. `block` stays on the WAN side, where silence is the right answer.
- **Default-deny between segments.** Exceptions are per-destination and, where practical, per-port: monitoring scrapes, DNS, and file shares are each their own narrow rule rather than a blanket allow.
- **Management planes are not reachable from user segments.** Firewall GUI/SSH and hypervisor SSH are blocked from non-admin VLANs even where broader service access is permitted.
- **DNS is enforced, not suggested.** Every scope is handed the internal resolver via DHCP, and firewall rules constrain where DNS traffic may go.

---

## Services

All workloads run as LXC containers on Proxmox, most of them Docker Compose stacks inside those containers.

### Core Infrastructure

| Service | Role |
|---------|------|
| **AdGuard Home** | Network-wide DNS filtering and internal name resolution; enforced for every VLAN |
| **Nginx Proxy Manager** | Reverse proxy - services reachable by hostname over HTTPS instead of IP:port |
| **Omada Controller** | Manages the switch and access point (self-hosted, not cloud) |
| **Tailscale** | WireGuard-based remote access with 2FA, running as a subnet router and exit node - the only inbound path into the lab |

### Monitoring & Observability

| Service | Role |
|---------|------|
| **Prometheus** | Metrics collection across the host, every container, the firewall, and the NAS |
| **Grafana** | Dashboards mirroring the alert rule groups |
| **Alertmanager** | Routes alerts to a dedicated notification channel |
| **node_exporter / cAdvisor** | Host, container, and per-VM resource metrics |
| **smartctl_exporter** | Disk health, temperature, and NVMe wear-level tracking |
| **graphite_exporter** | Bridges the NAS's native reporting into Prometheus (ZFS pool state, ARC hit ratio, system load) |
| **Uptime Kuma** | External-style availability checks with alerting |

Alerting is organized into rule groups by domain - availability, host resources, containers, disk SMART, firewall, and NAS - with thresholds tuned from actual incidents rather than defaults. One example: a memory-exhaustion pattern that once hung a container is now caught by a warning at 15% available memory and a critical at 5%, well before SSH stops responding.

### Applications

| Service | Role |
|---------|------|
| **Vaultwarden** | Self-hosted password manager (separate backup schedule from everything else) |
| **Jellyfin / *arr stack** | Media library, backed by NAS file shares |
| **Immich** | Photo and video backup |
| **Seafile** | Self-hosted file sync, with ClamAV scanning on a schedule and automatic quarantine of flagged files |
| **Portainer** | Container management across hosts |
| **Homarr** | Service dashboard |
| **Watchtower** | Automated image updates, talking to the Docker API through a restricted socket proxy rather than a raw socket mount |

---

## Security Practices

- **Network segmentation with default-deny** between VLANs; every allow rule is deliberate and scoped
- **No inbound ports open.** Remote access is exclusively through Tailscale with 2FA
- **SSH hardening across every host** - key-only authentication, no password login, no direct root login
- **2FA on the hypervisor web interface**, with recovery keys stored offline
- **Docker socket never mounted raw** into containers that need Docker API access; a filtering proxy grants only the specific API sections required
- **Valid TLS internally** - wildcard certificate for a registered domain, issued via DNS-01 challenge, terminated at the reverse proxy (replaced an earlier self-hosted CA setup that required trusting a private root on every device)
- **Automated security updates** on all hosts
- **Out-of-band management path** independent of the switching layer
- **Secrets kept out of version control** - this repository is documentation only

---

## Backup Strategy

| Layer | Approach |
|-------|----------|
| **Off-site** | Weekly encrypted push to Backblaze B2 via a custom rclone script - checksum-verified, with retention enforced only if the full run succeeded |
| **Isolation** | The password manager has its own separate bucket and schedule, independent of the main job |
| **Bulk storage** | ZFS on the NAS (RAIDZ1 planned as drives are added) |
| **Config** | Firewall, switch, and controller configurations exported after every change session |

---

## What I Learned Building This

The lab exists to produce the kind of experience that only comes from breaking things you have to fix yourself. A few examples:

**Order of operations matters more than correctness of the end state.** Changing switch port VLAN assignments before relocating the switch's own management VLAN cost me remote access to the device - with the data plane still forwarding perfectly. The lesson generalized: move the management plane first, always, and never rely on the path you are about to modify.

**Diagnostic tooling can lie by omission.** Hours went into three consecutive wrong hypotheses because a packet capture filtered on VLAN tags - which silently hides untagged traffic, the exact thing that turned out to be happening. Now the first capture is always unfiltered.

**Read the actual state; don't infer it from the other end of the cable.** The switch's real port configuration was available the whole time. Guessing it from the router's behaviour was slower and wrong.

**Verification must come from a position that can actually fail.** Testing firewall isolation from an interface with a pass-any rule proves nothing. Every segment gets validated from a real client inside it.

**Silent misconfigurations are the dangerous ones.** A firewall alias pointing at the wrong network meant one VLAN was quietly excluded from every isolation rule - everything looked correct in the rule table. Aliases are now verified by what they actually resolve to, not by their name.

---

## Roadmap

- [x] VLAN segmentation with per-segment firewall policy
- [x] Dedicated firewall/router appliance replacing the ISP device
- [x] Automated off-site backups replacing manual dumps
- [x] Centralized monitoring and alerting
- [x] Publicly-trusted internal TLS
- [ ] Populate the DMZ segment for internet-facing services (with its own DNS resolver and reverse proxy path)
- [ ] Migrate documentation to a source-of-truth CMDB (NetBox) with automated inventory collection
- [ ] Secrets management - move from environment files to a proper secrets store
- [ ] Expand ZFS pool capacity as budget allows
- [ ] Rack-mount consolidation

---

## Why

I'm a computer science student working toward a career in security operations, currently interning in a SOC environment. Reading about network segmentation is not the same as locking yourself out of your own switch at 11 PM and having to reason your way back in over a serial console. This lab is where the theory gets tested - and where I find out which parts I actually understood.

---

## Author

Maciej Adamiok - [github.com/duch500](https://github.com/duch500) · [TryHackMe](https://tryhackme.com/p/riktusempra05) · [LinkedIn](https://linkedin.com/in/MaciejAdamiok)
