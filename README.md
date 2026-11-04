<p align="center">
  <b>English</b> · <a href="README.pl.md">Polski</a>
</p>

# Home Lab - Proxmox VE, OPNsense & VLAN Segmentation

A self-hosted home lab built to learn infrastructure, networking, and security engineering by running them for real - not in a course sandbox. What started as a repurposed Dell OptiPlex running a handful of containers is now a segmented network with its own router, managed switch, NAS, SIEM, monitoring stack, CMDB, and off-site backups.

> **Note:** Documentation only. No credentials, keys, addressing plans, hostnames, software versions, or configuration files are committed. Internal topology details are deliberately generalized.

---

## Current Architecture

```mermaid
flowchart LR
    ISP["ISP<br/>(HFC/DOCSIS)"] --> FW["OPNsense<br/>firewall / router"]
    FW --> SW["Managed switch<br/>(Omada)"]
    FW -. "out-of-band link" .- LAP["Admin laptop"]
    SW --> PVE["Proxmox VE host<br/>LXC + VMs"]
    SW --> NAS["TrueNAS SCALE<br/>NAS"]
    SW --> AP["Wi-Fi AP<br/>SSID → VLAN"]
    SW --> CL["Wired clients"]
    PVE <-. "dedicated L2 storage path" .-> NAS
    UPS["UPS + NUT"] -. power .- FW & SW & PVE & NAS & AP
```

Three physical machines, one managed switch, one access point, eight VLANs, one UPS.

| Role | Platform |
|------|----------|
| Hypervisor | Proxmox VE on Dell OptiPlex 7040 SFF (i5-6500, 32 GB DDR4, 1 TB NVMe) |
| Firewall / router | OPNsense on a fanless mini-PC (Intel N150, 2.5 GbE) |
| Storage | TrueNAS SCALE on a custom-built NAS (N150 mini-ITX board, 6× SATA, 8-bay hot-swap case, ZFS) |
| Switching | TP-Link Omada managed switch (2.5 GbE + SFP+), controller self-hosted |
| Wi-Fi | TP-Link Omada access point, SSID-to-VLAN mapping |
| Power | Line-interactive pure-sine UPS with NUT - hypervisor as master, firewall and NAS as network clients, staged shutdown timer |
| Energy metering | Smart plug with power monitoring feeding Home Assistant |

Workloads run mostly as **unprivileged LXC containers** with Docker Compose inside. Full **VMs** are used only where kernel-level isolation is actually needed - e.g. the SIEM, whose indexer requires host-wide kernel tuning that would be unsafe to apply for a shared-kernel container, and Home Assistant OS.

---

## Network Segmentation

The network is split into eight VLANs, each with its own subnet, DHCP scope, and firewall policy. All inter-VLAN routing happens on OPNsense; the switch handles layer 2 only.

| VLAN | Purpose |
|------|---------|
| **Admin** | Management access only - hidden SSID plus one dedicated wired access port. No services live here by design. |
| **Home** | Household devices. Reaches the internet and a defined set of self-hosted services; nothing else. |
| **IoT** | Untrusted smart devices. Forced DNS, no lateral access - only a single narrow exception towards the home-automation host. |
| **Guest** | Visitor Wi-Fi. Internet plus forced DNS, fully isolated from every internal segment. |
| **Services** | All LXC/VM workloads and the hypervisor management interface. |
| **DMZ** | Reserved for future internet-facing services; isolated by default. |
| **Lab** | Isolated segment for university coursework - CI/CD pipelines, deliberately vulnerable pentest targets, and an Active Directory domain lab (DC, OUs, GPO) used to practise Windows domain administration. Nothing here is trusted by the rest of the network. |
| **Storage** | NAS only. The hypervisor has a second interface here, so bulk storage traffic switches at layer 2 instead of crossing the router. File shares are NFSv4-only and exported to the hypervisor alone. |

Plus a dedicated **out-of-band management link** - a direct point-to-point connection from a laptop to the firewall that bypasses the switch entirely. It exists so that a misconfigured switch or VLAN change can never lock me out of my own network. It has earned its keep several times.

### Firewall Policy - Two Layers

**Layer 1 - OPNsense (between segments).** Every interface follows the same pattern:

```
1. pass    → explicit exceptions (only what this segment genuinely needs)
2. reject  → all other internal networks
3. pass    → internet
```

**Layer 2 - Proxmox firewall (inside the Services segment).** Segmentation alone doesn't stop one compromised container from talking to its neighbours on the same VLAN. Nearly every workload therefore has its own default-deny host firewall, built from reusable IP sets (admin hosts, reverse proxy, monitoring, container management, storage) and a shared baseline security group. A container accepts traffic only from the roles that actually need it - e.g. its web port only from the reverse proxy, its exporter port only from the monitoring host.

Deliberate choices behind it:

- **`reject`, not `block`, for internal traffic** - clients get an immediate refusal instead of hanging on timeouts. `block` stays on the WAN side, where silence is the right answer.
- **Default-deny everywhere, per-port exceptions.** Monitoring scrapes, DNS, file shares and sync jobs are each their own narrow rule rather than a blanket allow.
- **Management planes are not reachable from user segments.** Firewall GUI/SSH and hypervisor SSH are blocked from non-admin VLANs, and admin web UIs are additionally restricted by access lists at the reverse proxy.
- **Users reach services by name only.** Everything goes through the reverse proxy over HTTPS; direct IP:port access is filtered.
- **DNS is enforced, not suggested.** Every scope - and every container - is pointed at the internal resolver, and firewall rules constrain where DNS traffic may go.

---

## Services

### Core Infrastructure

| Service | Role |
|---------|------|
| **AdGuard Home** | Network-wide DNS filtering and internal name resolution, enforced for every VLAN |
| **Nginx Proxy Manager** | Reverse proxy and single entry point - all services by hostname over HTTPS; manages the wildcard certificate itself |
| **Omada Controller** | Manages the switch and access point (self-hosted, not cloud) |
| **Tailscale (on OPNsense)** | WireGuard-based remote access with 2FA, running on the firewall as a subnet router - the only inbound path into the lab. The tailnet is shared with a few friends under per-user ACLs: they reach only selected services by name, while admin ports are reserved for my account |

### Security & Visibility

| Service | Role |
|---------|------|
| **Wazuh SIEM** | Dedicated VM, single-node. Agents on the hypervisor, the firewall, selected high-value containers (password manager, reverse proxy, file storage, CMDB, media automation) and my Windows workstation with Sysmon. Used for log analysis, FIM and an ongoing detection-engineering project - custom rules are written only after collecting real logs and validating them with `wazuh-logtest`, aiming for a low false-positive rate. First custom rules cover failed hypervisor logins - both the password stage (root and regular accounts) and the TOTP second-factor stage |
| **Suricata** | IDS on the firewall, inspecting traffic passing through OPNsense |
| **Nmap** | Verifying firewall rules from real positions inside each segment - what is actually reachable, not what the rule table claims |
| **ClamAV** | Scheduled scanning of the file-sync storage with automatic removal of flagged files and a notification on next login |

### Monitoring & Observability

| Service | Role |
|---------|------|
| **Prometheus** | Metrics from the host, every container, the firewall, and the NAS |
| **Grafana** | Dashboards mirroring the alert rule groups |
| **Alertmanager** | Routes alerts to a dedicated notification channel |
| **node_exporter / cAdvisor** | Host, container, and per-VM resource metrics |
| **smartctl_exporter** | SMART health, temperature and wear for **every physical disk** across all three machines (NVMe + SATA) |
| **graphite_exporter** | Bridges the NAS's native reporting into Prometheus (ZFS pool state, ARC, system load) |
| **Uptime Kuma** | Service-level availability checks |
| **NUT** | UPS state, runtime and coordinated shutdown |

Alerting is organized into rule groups by domain - availability, host resources, containers, disk SMART, firewall, NAS - with thresholds tuned from actual incidents rather than defaults. An extended rule set covers NVMe spare/media errors, SATA reallocated/pending sectors, OOM kills, read-only filesystems, predictive disk-full and unexpected reboots. The alerting pipeline also **watches itself**: Alertmanager availability, failed notifications, failed rule evaluations and config reloads all alert. NAS-dependent alerts are gated on the NAS actually being up. Every rule change goes through `promtool` before a hot reload.

### Update Management

Container images are tracked by **What's Up Docker** in notify-only mode. It reads remote Docker hosts through **read-only socket proxies** (no write API at all), each one firewalled to accept connections only from the scanner. Updates are then approved and applied **manually, per container**, via Portainer. This replaced Watchtower's fully automatic updates - I want to decide when a service changes.

### Documentation

| Service | Role |
|---------|------|
| **NetBox** | Source-of-truth CMDB: hardware down to component level, interfaces, cabling, VLANs, prefixes and IPs. VMs/containers and firewall data are synced automatically from Proxmox and OPNsense on a schedule, with rotated database dumps |

### Applications

| Service | Role |
|---------|------|
| **Vaultwarden** | Self-hosted password manager, with its own separate encrypted backup |
| **Seafile** | Self-hosted file sync with ClamAV scanning |
| **Jellyfin** | Media server with iGPU hardware transcoding; media mounted read-only from the NAS. Also serves music to web and mobile clients |
| **Media automation** | *arr suite + Seerr for library management and requests |
| **Home Assistant** | Energy monitoring of the lab (power draw, cost, history) and UPS data |
| **Utility toolbox** | Stirling-PDF, IT-Tools, ConvertX - deliberately single-purpose tools rather than one do-everything app |
| **PriceBuddy** | Self-hosted price tracking for hardware purchases |
| **Portainer** | Container management and manual update approval across hosts |
| **Homarr** | Service dashboard |

---

## Security Practices

- **Two-layer default-deny** - inter-VLAN on the firewall, plus per-workload host firewalls inside the Services segment
- **Intrusion detection** - Suricata IDS on the firewall, SIEM detections for authentication failures
- **No inbound ports open.** Remote access exclusively through Tailscale with 2FA and per-user ACLs
- **SSH hardening on every host** - key-only authentication, no direct root login, TOTP as a second factor where supported
- **2FA on the hypervisor web interface**, recovery keys stored offline
- **Admin interfaces restricted twice** - by firewall rules and by access lists at the reverse proxy
- **Docker socket never mounted raw** - filtering or read-only socket proxies expose only the API sections required
- **Publicly trusted TLS internally** - wildcard certificate for a registered domain via DNS-01, issued and auto-renewed by the reverse proxy; the firewall GUI has its own ACME certificate with a separately scoped DNS API token (replaced an earlier private-CA setup that required trusting a private root on every device)
- **SIEM coverage of high-value hosts**, with FIM on secrets, the reverse proxy and user file storage
- **Automated security updates** on all hosts; application updates reviewed manually
- **Out-of-band management path** independent of the switching layer
- **Secrets kept out of version control** - this repository is documentation only

---

## Backup Strategy

| Layer | Approach |
|-------|----------|
| **Off-site** | Weekly encrypted push of container/VM backups to Backblaze B2 via a custom rclone script - checksum-verified, retention enforced only if the full run succeeded |
| **Restore-tested** | Every container was restored from backup during the hypervisor's disk migration - the backups are proven, not assumed |
| **Isolation** | The password manager has its own bucket, schedule and encryption, independent of the main job |
| **SIEM** | Configuration-only backup planned - the indexer's bulk data isn't worth a full-VM copy |
| **Bulk storage** | ZFS on the NAS; irreplaceable data (photos) additionally goes to a separate disk and to the cloud |
| **Config** | Firewall, switch and controller configurations exported after every change session; CMDB database dumped with rotation |

---

## Power & Noise

The lab lives in a bedroom, so watts and decibels are real constraints:

- The whole lab is metered by a smart plug in Home Assistant (about 2.5 kWh/day for everything)
- CPU governor and energy-performance preference tuned for idle efficiency on the hypervisor; container metrics collection intervals relaxed
- NAS HDDs spin down when idle, with logs kept on SSD so they don't wake the disks
- NAS fans replaced with quiet PWM models and controlled by BIOS fan curves instead of fragile OS-level scripts

---

## What I Learned Building This

The lab exists to produce the kind of experience that only comes from breaking things you have to fix yourself.

**Order of operations matters more than correctness of the end state.** Changing switch port VLAN assignments before relocating the switch's own management VLAN cost me remote access to the device - with the data plane still forwarding perfectly. Move the management plane first, always, and never rely on the path you are about to modify.

**Diagnostic tooling can lie by omission.** Hours went into three consecutive wrong hypotheses because a packet capture filtered on VLAN tags - which silently hides untagged traffic, the exact thing that was happening. Now the first capture is always unfiltered.

**Read the actual state; don't infer it from the other end of the cable.** The switch's real port configuration was available the whole time. Guessing it from the router's behaviour was slower and wrong.

**Verification must come from a position that can actually fail.** Testing firewall isolation from an interface with a pass-any rule proves nothing. Every segment gets validated from a real client inside it.

**Silent misconfigurations are the dangerous ones.** A firewall alias pointing at the wrong network meant one VLAN was quietly excluded from every isolation rule - everything looked correct in the rule table. Aliases are now verified by what they actually resolve to, not by their name.

**An alert that can't fire is worse than no alert.** An audit showed that the critical "ZFS pool degraded" rule had never had any data - the collector feeding it was disabled on the NAS - and that disk-health rules looked green only because just one of five disks was being scraped. Both were "healthy" because there was nothing to evaluate. I now check that every alert has live data behind it, and the alerting pipeline monitors itself.

**Backups fail quietly.** After a host migration, the upload tool simply wasn't installed anymore, and off-site backups failed for about a week without anyone noticing. Backup-run verification is now the top item on the monitoring roadmap.

**One owner per certificate.** A certificate served as a static copy expired even though the issuer had renewed it on time - nothing copied the new files over. Renewal and serving now happen in the same place.

**Hardening changes need a dependency check.** Disabling NFSv3 looked like a pure security win until the hypervisor marked the storage offline - its health check silently relied on a v3 service. The fix was an explicit protocol version in the storage definition, not rolling the hardening back.

**Hard mounts and sleeping NAS don't mix.** With the NAS powered off, a hard NFS mount left processes stuck in uninterruptible sleep, and a kernel load-accounting race pushed the host's load average into the thousands - so load average became meaningless as a signal. Soft mounts, disabling the storage while the NAS is off, and re-scoping the alert fixed it.

**Asymmetric routing breaks things intermittently.** The NAS's UPS client kept dropping every ~40 seconds because replies took a different path through the router. Moving it onto the direct layer-2 storage path made it rock-solid.

---

## Roadmap

- [x] VLAN segmentation with per-segment firewall policy
- [x] Dedicated firewall/router appliance replacing the ISP device
- [x] Automated, restore-tested off-site backups
- [x] Centralized monitoring and alerting, including self-monitoring of the alert pipeline
- [x] SMART monitoring for every physical disk
- [x] Publicly-trusted internal TLS with automatic renewal
- [x] Source-of-truth CMDB (NetBox) with automated sync from Proxmox and OPNsense
- [x] SIEM (Wazuh) with agents on high-value hosts
- [x] Per-workload host firewall inside the Services segment
- [x] Suricata IDS on the firewall
- [x] Isolated lab segment for coursework
- [x] Notify-only update tracking with manual, per-container approval
- [ ] Extend the host firewall to the remaining infrastructure nodes
- [ ] Finish end-to-end HTTPS between the reverse proxy and backends (key services done), with certificate verification
- [ ] Replace Tailscale with WireGuard on OPNsense - real client source IPs for tighter admin rules and more accurate SIEM data
- [ ] Zenarmor on the firewall and Suricata alerts correlated in Wazuh
- [ ] Vulnerability scanning with OpenVAS / Greenbone
- [ ] Backup-run verification monitoring and TLS expiry probes
- [ ] Expand the NAS to a 3-disk RAIDZ1 pool, then deploy Immich for photo backup
- [ ] Populate the DMZ segment for internet-facing services (own DNS resolver and reverse proxy path)
- [ ] Secrets management - move from environment files to a proper secrets store
- [ ] Git repository as the source of truth for all Compose stacks, later with CI/CD for the infrastructure itself
- [ ] Rack-mount consolidation

---

## Why

I'm a computer science student working as a junior SOC analyst (L1) in a managed security services environment. Reading about network segmentation is not the same as locking yourself out of your own switch at 11 PM and having to reason your way back in over a serial console. This lab is where the theory gets tested - and where I find out which parts I actually understood. It will also be the foundation of my engineering thesis.

---

## Author

[@your-github-username](https://github.com/your-github-username)
