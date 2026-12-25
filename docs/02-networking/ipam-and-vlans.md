# IP Address Management (IPAM) & VLAN Architecture

This document serves as the single source of truth for Layer 2 VLAN segmentation, Layer 3 IPv4 subnetting, WireGuard overlay addressing, static IP reservations, and internal DNS naming across the homelab network.

## Address Space Overview

* **Upstream Transit (Home LAN Isolation):** `192.168.199.24/30` (Ubiquiti VLAN 199 — isolated from home LAN, internet access only, untrusted WAN side)
* **Internal Lab Supernet:** `10.10.0.0/16` (summarized block for routing and VPN `AllowedIPs`)
* **Remote Management Overlay (WireGuard):** `10.99.0.0/24` (Hub-and-Spoke VPN via Oracle Cloud VPS; chosen to avoid collision with Oracle VCN `10.0.0.0/24`)
* **Subnetting Convention:** `10.10.<VLAN_ID>.0/24` — the third octet directly mirrors the 802.1Q VLAN ID for immediate readability in firewall logs, Wazuh alerts, and Zabbix metrics.
* **Internal DNS Architecture:** Split-Horizon DNS served by **Pi-hole v6 + Unbound** (`10.10.10.11`) for `example.com` zones, WireGuard clients, and `VLAN 30` DHCP. Hypervisors (`pve-t630`, `pve-minipc`) retain `1.1.1.1` until secondary DNS (`10.10.10.20`) is online.

---

## VLAN & Overlay Allocation Table

| VLAN / Overlay | Name / Zone | Subnet (CIDR) | Gateway | DHCP Pool | Status | Purpose & Scope |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 199** | `WAN-TRANSIT` | `192.168.199.24/30` | `192.168.199.25` *(Ubiquiti)* | Fixed Reservation (`.26`) | **Active (Verified)** | Isolated upstream uplink separating lab from home network |
| **VLAN 10** | `INFRA` | `10.10.10.0/24` | `10.10.10.1` (`gate`) | Disabled *(Static)* | **Active (Verified)** | Core infrastructure: DNS LXC (`10.10.10.11`), Docker VM (`10.10.10.10`), Raspberry Pi 5 |
| **VLAN 20** | `SOC` | `10.10.20.0/24` | `10.10.20.1` (`gate`) | Disabled *(Static)* | **Active (Verified)** | Security monitoring & SIEM stack on `pve-minipc` (Wazuh, Zabbix) |
| **VLAN 30** | `AD-LAB` | `10.10.30.0/24` | `10.10.30.1` (`gate`) | `10.10.30.100–200` *(DNS: `.10.11`)* | **Active (Verified)** | Active Directory domain controllers, Windows clients, and CML lab |
| **VLAN 99** | `MGMT` | `10.10.99.0/24` | `10.10.99.1` (`gate`) | Disabled *(Static)* | **Active (Verified)** | Dedicated in-band management (router, switches, Proxmox UI/SSH, rescue port) |
| **VLAN 666** | `BLACKHOLE` | *Unrouted (L2 only)* | None | Disabled | **Active (Verified)** | Security parking VLAN for unused ports and untagged frames on server trunks |
| **L3 Overlay** | `vpn_admin` (`wg0`) | `10.99.0.0/24` | `10.99.0.1` *(Hub)* / `.2` *(`gate`)* | Disabled *(Static)* | **Active (Verified)** | Encrypted WireGuard Hub-and-Spoke remote administration via Oracle VPS |

---

## Host IP Allocation Standard

Every `/24` lab subnet follows a consistent host addressing scheme:

| Host Range | Allocation Purpose |
| :--- | :--- |
| `.1` | Default Gateway (`gate` — GL.iNet Brume 2) |
| `.2 – .9` | Network infrastructure (managed switches) |
| `.10 – .49` | Physical hosts, hypervisors, and static infrastructure VMs/LXC containers |
| `.50 – .99` | Administrative workstations and static test nodes |
| `.100 – .200` | Dynamic DHCP pool (enabled only in client-facing VLANs such as `AD-LAB`) |
| `.201 – .254` | Reserved for future expansion |

---

## Static IP Registry

### Upstream WAN Transit (`VLAN 199` — Untrusted)

| IP Address | Identifier | Device | Interface / Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `192.168.199.25` | `upstream-gw` | Ubiquiti Gateway | Upstream default gateway for VLAN 199 | **Active** |
| `192.168.199.26` | `gate-wan` | GL.iNet Brume 2 | WAN uplink (DHCP reservation; **no MGMT access**) | **Active** |

### Management Plane (`VLAN 99`)

| IP Address | Hostname / FQDN | Device | Interface / Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `10.10.99.1` | `gate.mgmt.example.com` | GL.iNet Brume 2 | LAN / Management interface & Default Gateway | **Active** |
| `10.10.99.2` | `core-switch.mgmt.example.com` | TP-Link TL-SG105E | Core L2 switch management IP | **Active** |
| `10.10.99.3` | `access-switch-1.mgmt.example.com` | TP-Link TL-SG108E | Access switch #1 management IP | **Active** |
| `10.10.99.4` | `access-switch-2.mgmt.example.com` | TP-Link TL-SG108E | Access switch #2 management IP | **Active** |
| `10.10.99.10` | `pve-t630.mgmt.example.com` | HP T630 | Proxmox VE host (`NIC 1` / `vmbr0`; `NIC 2` / `vmbr1` VLAN-aware trunk, no IP) | **Active** |
| `10.10.99.11` | `pve-minipc.mgmt.example.com` | MiniPC | Proxmox VE host (`NIC 1` / `vmbr0`; `NIC 2` / `vmbr1` VLAN-aware trunk, no IP) | **Active** |
| `10.10.99.50` | `admin-mac.mgmt.example.com` | Admin Workstation | Static IP for Rescue Port / Management | **Active** |

### WireGuard Remote Access Overlay (`10.99.0.0/24`)

| IP Address | Identifier | Device | Interface / Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `10.99.0.1` | `oracle-wg-hub` | Oracle Cloud Ubuntu VPS | WireGuard Hub (`wg0`, VCN underlay `10.0.0.5/24`) | **Active** |
| `10.99.0.2` | `gate-wg` | GL.iNet Brume 2 | Homelab Spoke (`wg0`, routes `10.10.0.0/16`) | **Active** |
| `10.99.0.10` | `admin-mac-wg` | Mac Workstation | Remote admin client (Split-Tunnel, `DNS = 10.10.10.11`) | **Active** |
| `10.99.0.11` | `admin-phone-wg` | Smartphone | Remote admin client (Split-Tunnel, `DNS = 10.10.10.11`) | **Active** |
| `10.99.0.12` | `admin-ipad-wg` | iPad | Remote admin client (Split-Tunnel, `DNS = 10.10.10.11`) | **Active** |

### Services & Security Operations (`VLAN 10` & `VLAN 20`)

| IP Address | Hostname / FQDN | Host / Platform | Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `10.10.10.10` | `docker-infra.lab.example.com` | T630 VM `100` (`32 GiB`, `vmbr1`, Tag `10`) | Docker host — Nginx Proxy Manager (`*.lab.example.com` Cloudflare DNS-01 TLS) | **Active** |
| `10.10.10.11` | `dns-pihole.lab.example.com` | T630 LXC `CT 101` (`vmbr1`, Tag `10`) | Primary Split-Horizon DNS (**Pi-hole v6 + Unbound**) | **Active** |
| `10.10.10.12` | `netbox.lab.example.com` | T630 VM `102` (`64 GiB`, `vmbr1`, Tag `10`) | Dedicated NetBox IPAM / DCIM (`netbox-docker`, proxied via NPM) | **Active** |
| `10.10.10.13–19` | *Reserved Pool* | T630 VMs / LXC (`vmbr1`, Tag `10`) | Additional infrastructure VMs and LXC containers | Reserved |
| `10.10.10.20` | `rpi5.lab.example.com` | Raspberry Pi 5 (Physical) | Secondary DNS & auxiliary infrastructure node | Reserved |
| `10.10.20.10` | `wazuh.lab.example.com` | MiniPC VM (`vmbr1`, Tag `20`) | Wazuh SIEM / XDR server | Reserved |
| `10.10.20.11` | `zabbix.lab.example.com` | MiniPC VM (`vmbr1`, Tag `20`) | Zabbix monitoring server | Reserved |

---

## Internal DNS Namespace (`example.com`)

The lab leverages a privately registered domain (`example.com`, managed via Cloudflare) using a **Split-Horizon DNS** design (`local=/example.com/` on `dns-pihole`) to support valid internal HTTPS certificates (DNS-01 wildcard challenge) without exposing lab services to the internet:

* **`mgmt.example.com`** — Internal management interfaces (explicit static A records only; no wildcard)
* **`lab.example.com`** — Core lab web UIs served behind Nginx Proxy Manager (`*.lab.example.com` wildcard pointing to `10.10.10.10`, with explicit overrides for `.11` and `.20`)
* **`ad.example.com`** — Dedicated Active Directory domain namespace (delegated to AD DC in Phase 5)