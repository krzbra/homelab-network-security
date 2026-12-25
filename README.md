# Network & Cybersecurity Homelab

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Networking%20%26%20Cybersecurity-blue?style=flat-square)
![Firewall](https://img.shields.io/badge/Firewall-OpenWrt-00B5E2?style=flat-square&logo=openwrt&logoColor=white)
![Hypervisor](https://img.shields.io/badge/Hypervisor-Proxmox%20VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Containers](https://img.shields.io/badge/Containers-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

A hands-on networking and cybersecurity laboratory built using **Design-First** and **Docs-as-Code** methodologies. The environment simulates a segmented enterprise network isolated from the home LAN, designed to practice L2/L3 networking, zone-based firewalling, virtualization, containerization, Active Directory administration, and security monitoring (SIEM).

---

## Key Achievements

- Deployed and documented a segmented OpenWrt network with four routed lab VLANs, VLAN pruning, and dedicated management interfaces on two Proxmox hosts.
- Established remote administration through an Oracle Cloud WireGuard hub with split tunneling and preserved client source addresses.
- Deployed Pi-hole v6 with Unbound, internal HTTPS through Nginx Proxy Manager, and NetBox IPAM/DCIM with REST API seeding.
- Documented key-based SSH hardening and six real troubleshooting cases, including [remediation of an inter-VLAN forwarding leak](docs/troubleshooting/006-openwrt-orphaned-forwarding-vlan-leak.md).

### Current implementation status

| Component | Status |
| --- | --- |
| Network, firewall baseline, Proxmox hosts, WireGuard | Implemented; historical verification documented |
| Pi-hole / Unbound, NPM, NetBox | Implemented; historical verification documented |
| AD workstation network integration | Implemented; documented in Phase 5 Part 1 |
| Active Directory services and GPO | In progress / not yet documented as deployed |
| Wazuh, Zabbix, secondary DNS | Planned |

Status reflects the repository records, not a live health check. See the roadmap and individual deployment documents for evidence.

## Key Objectives

- **Network Engineering (L2/L3):** Implement IEEE 802.1Q VLAN segmentation, Router-on-a-Stick inter-VLAN routing, and structured trunk/access port topologies across multi-tier managed switches.
- **Network Security:** Configure a Zone-Based Firewall (OpenWrt) enforcing a *Default Deny* policy, granular ACL matrices, and strict isolation from the upstream home network.
- **Virtualization & Containers:** Deploy and manage dual Proxmox VE hosts with VLAN-aware networking, isolated LXC services, and containerized core infrastructure (DNS filtering, reverse proxy).
- **Identity & Systems:** Build, administer, and harden an Active Directory lab environment alongside Cisco Modeling Labs (CML) simulations.
- **Security Operations (SOC):** Centralize telemetry, infrastructure monitoring, and threat detection using Wazuh (SIEM/XDR) and Zabbix.

---

## Topology

![Homelab Physical Topology](diagrams/homelab.drawio.svg)

### Logical overview (including remote access)

Solid links represent local connectivity; dashed links represent the VPN overlay, home-side workstation link or planned equipment.

```mermaid
flowchart TB
    ISP(("Internet")) --> UBQ["Home LAN<br/>(Ubiquiti)"]
    ISP --> OCI["Oracle Cloud VPS<br/>WireGuard hub"]
    ADMIN["Remote admin clients"] -.->|"WireGuard"| OCI
    FW -.->|"WireGuard spoke (outbound)"| OCI
    UBQ -->|"WAN transit VLAN 199"| FW["GL.iNet Brume 2<br/>(OpenWrt Firewall & Router)"]
    FW -->|"802.1Q Trunk"| CORE["TP-Link SG105E<br/>(Core Switch)"]

    CORE -->|"Trunk"| SW1["TP-Link SG108E #1<br/>(Access Switch)"]
    CORE -->|"Trunk"| SW2["TP-Link SG108E #2<br/>(Access Switch)"]

    SW1 -->|"MGMT + separate data NIC"| T630["T630 (Proxmox VE)<br/>Pi-hole / Unbound, NPM, NetBox"]
    SW1 -.-> RPI["Raspberry Pi 5<br/>Planned secondary DNS"]
    SW2 -->|"MGMT + separate data NIC"| MiniPC["MiniPC (Proxmox VE)<br/>Wazuh & Zabbix planned"]
    SW2 -->|"Access VLAN 30 (L2 Bridge)"| PC["Workstation PC<br/>Dual-NIC: AD Lab VMs & CML"]
    UBQ -.->|"Home LAN (Host OS)"| PC
```

---

## Hardware Inventory (BOM)

| Device | Role | Planned Stack / Services |
| :--- | :--- | :--- |
| **GL.iNet Brume 2** | Edge Router & Firewall | OpenWrt, 802.1Q VLAN routing, Zone-Based Firewall, ACLs, WireGuard Spoke |
| **TP-Link SG105E** | Core Switch (L2) | Inter-switch 802.1Q trunking |
| **2x TP-Link SG108E** | Access Switches (L2) | Port-level VLAN segmentation (Trunk / Access) |
| **T630** | Virtualization Host #1 | Proxmox VE, LXC (`Pi-hole v6 + Unbound`), Docker (`Nginx Proxy Manager`) |
| **MiniPC** | Virtualization Host #2 (SOC) | Proxmox VE, Wazuh (SIEM/XDR), Zabbix |
| **Raspberry Pi 5** | Auxiliary Infrastructure Node | Secondary DNS / Portainer / Proxmox QDevice |
| **Workstation PC** | Compute & Simulation Node | Dual-NIC VirtualBox/VMware host (L2-bridged `VLAN 30`), Active Directory Lab VMs, Cisco Modeling Labs (CML) |

---

## Implementation Roadmap

- [x] **Phase 0:** Repository initialization, documentation framework, and OPSEC rules
- [x] **Phase 1:** IPAM design, VLAN schema, switch port mapping, and ACL matrix
- [x] **Phase 2:** Physical network deployment & verification — `gate`, all 3 TP-Link switches (`core-switch`, `access-switch-1/2`), edge-port VLAN tests, and dual-NIC Proxmox VE onboarding (`pve-t630`, `pve-minipc`) complete
- [x] **Phase 2.5:** Remote management VPN — WireGuard Hub-and-Spoke on Oracle Cloud Free Tier VPS (`10.99.0.0/24`, `vpn_admin` zone without NAT), Split-Tunnel client endpoints (`admin-mac`, `admin-phone`, `admin-ipad`), and local-ISP lab egress verified
- [x] **Phase 3 (Part 1) & SSH Hardening:** Dedicated unprivileged LXC `dns-pihole` (`10.10.10.11`) running **Pi-hole v6 + Unbound** (Split-Horizon DNS for `example.com`), standardized host FQDNs across all nodes, and per-host `Ed25519` SSH key hardening (password auth disabled)
- [x] **Phase 3 (Part 2):** Docker infrastructure VM (`docker-infra`, `10.10.10.10`, `32 GiB`) running **Nginx Proxy Manager** with Cloudflare DNS-01 wildcard TLS (`*.lab.example.com`, host port `81` closed) + dedicated **NetBox IPAM/DCIM** VM (`netbox`, `10.10.10.12`, `64 GiB`, `netbox-docker` behind `https://netbox.lab.example.com`), both SSH-hardened
- [ ] **Phase 4:** Monitoring & SIEM stack deployment (Wazuh, Zabbix) with log ingestion
- [x] **Phase 5 (Part 1):** Workstation PC onboarding (`VLAN 30` / `10.10.30.0/24`) using Dual-NIC L2-only bridged isolation (`Lab-VLAN30` with host TCP/IP disabled), plus OpenWrt firewall audit & remediation (removed orphaned wildcard `forwarding` rules — [RCA](docs/troubleshooting/006-openwrt-orphaned-forwarding-vlan-leak.md), fixed `FW-01` RFC1918 mask to `172.16.0.0/12`, scoped `FW-05` to `10.10.10.10`)
- [ ] **Phase 5 (Part 2):** Active Directory lab build (`DC01`, `WIN-CLI01`), OU/GPO hardening, and attack/defense detection scenarios

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`diagrams/`](diagrams/) | Physical and logical network diagrams (`.drawio.svg`, `.png`) |
| [`docs/01-architecture/`](docs/01-architecture/) | Architecture overview, design assumptions, and hardware roles |
| [`docs/02-networking/`](docs/02-networking/) | IPAM table, VLAN plan, switch port allocation, and firewall ACL matrix |
| [`docs/03-virtualization-docker/`](docs/03-virtualization-docker/) | Proxmox VE LXC/VM setup, Split-Horizon DNS (`Pi-hole + Unbound`), and Docker architecture |
| [`docs/04-active-directory/`](docs/04-active-directory/) | Workstation L2-bridged isolation, AD domain hierarchy, OU structure, GPOs, and hardening checklists |
| [`docs/05-cybersecurity/`](docs/05-cybersecurity/) | Host/SSH hardening baselines, SIEM/monitoring configuration, and security reports |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records documenting key engineering trade-offs |
| [`docs/troubleshooting/`](docs/troubleshooting/) | Root Cause Analysis (RCA) logs for resolved infrastructure issues (including OpenWrt `fw4` forwarding leak) |
| [`config/`](config/) | Sanitized configuration templates (`docker-compose.yml`, `.env.example`, network configs) |

---

## Security & OPSEC Notice

This repository is a sanitized documentation and portfolio
version of a privately maintained homelab.

The following measures have been applied before publication:

- Real domain names replaced with `example.com` and its subdomains.
- Personal email addresses in Git metadata replaced with GitHub noreply addresses.
- Credentials and sensitive configuration values excluded or replaced with placeholders.
- Git history and current files scanned using Gitleaks.
- Embedded Draw.io XML data reviewed.
- Git object integrity verified.

Private IPv4 addressing, VLAN identifiers, logical topology,
and selected configuration examples are retained for educational
and technical documentation purposes.

Configuration files are illustrative and may require
environment-specific adjustments before deployment.

Automated secret scanning reduces the risk of accidental
disclosure but does not guarantee the absence of sensitive data.

