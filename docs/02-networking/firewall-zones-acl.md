# Firewall Zones & ACL Matrix (`gate` — OpenWrt)

* **Deployment Status:** Phase 2 Complete & End-to-End Verified (2026-11-29) — All zones, edge ports, DHCP, and hypervisor management/update paths confirmed.

This document defines the Zone-Based Firewall architecture, default zone policies, baseline OpenWrt hardening, and granular inter-VLAN Access Control Lists (ACLs) enforced on the edge router (`gate` — GL.iNet Brume 2).

## Security & Platform Principles

* **Default Deny (Zero Trust Inter-VLAN):** All inter-zone forwarding is explicitly rejected/dropped unless permitted by a documented rule below.
* **Defense-in-Depth (Upstream Isolation):** Although the upstream Ubiquiti VLAN 199 already isolates the lab from the home LAN, `gate` enforces an explicit outbound `DROP` rule (`FW-01`) toward private RFC 1918 space on the WAN interface to prevent lateral movement in case of upstream misconfiguration.
* **Management Plane Protection:** Administrative access to `gate` (SSH/LuCI) and hypervisors (`VLAN 99`) is strictly restricted to the `MGMT` zone (`lan`). No management services are exposed on `WAN` (`192.168.199.26`).
* **Weak Host Model Mitigation (Scoped Input Rules):** Because Linux/OpenWrt evaluates packets addressed to *any* local router IP in the `INPUT` chain regardless of ingress interface, gateway ICMP rules (`IN-02a/b/c`) are explicitly bound to each zone's own gateway IP rather than `Any` (see [RCA-003](../troubleshooting/003-weak-host-icmp-and-headless-proxmox-migration.md)).
* **Default Rule Hardening:** Unused factory OpenWrt rules allowing unsolicited WAN traffic (`Allow-ISAKMP`, `Allow-IPSec-ESP`, `Allow-IGMP`, `Allow-DHCPv6`, `Allow-MLD`, `Allow-ICMPv6-Input`, `Allow-ICMPv6-Forward`, and `Support-UDP-Traceroute`) are disabled. Only `Allow-DHCP-Renew` remains active to maintain the WAN DHCP reservation.
* **Bridge VLAN Compatibility:** GL.iNet *Network Acceleration* (MediaTek hardware flow offloading) and LuCI software/hardware flow offloading are disabled to prevent dropped TCP streams over filtered `br-lan.*` VLAN interfaces (see [RCA-001](../troubleshooting/001-brume2-vlan-offloading-and-dns.md)).
* **Unrouted Blackhole:** `VLAN 666 (BLACKHOLE)` is Layer 2 only and has no Layer 3 interface or firewall zone on `gate`.

---

## 1. Firewall Zones & Default Policies (OpenWrt)

| Zone Name | Associated Interface / VLAN | Input (to `gate`) | Output (from `gate`) | Intra-Zone Forward | Masquerading (NAT) | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`wan`** | `wan` (`VLAN 199` untrusted) | `REJECT` | `ACCEPT` | `REJECT` | **Enabled** | Untrusted uplink to Ubiquiti (`192.168.199.24/30`) |
| **`lan` (`MGMT`)** | `br-lan.99` (`10.10.99.0/24`) | `ACCEPT` | `ACCEPT` | `ACCEPT` | Disabled | Trusted admin zone (full access to `gate` LuCI/SSH) |
| **`infra`** | `br-lan.10` (`10.10.10.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | Core Docker services (DNS, NPM) & Raspberry Pi 5 |
| **`soc`** | `br-lan.20` (`10.10.20.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | Wazuh SIEM & Zabbix monitoring |
| **`ad_lab`** | `br-lan.30` (`10.10.30.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | Active Directory lab & CML workstation |

*Note: Intra-VLAN traffic (e.g., `admin-mac` accessing Proxmox Web UI on `10.10.99.10:8006` or switch management `10.10.99.2–4`) is switched at Layer 2 and does not traverse the firewall.*

---

## 2. Router Input Rules (Traffic Destined to `gate`)

Because `Input` is set to `REJECT` for workload zones (`infra`, `soc`, `ad_lab`), only essential local router services are opened, with destination IPs strictly scoped to prevent cross-interface probing:

| Rule ID | Source Zone | Destination (`this device`) | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SYS-01** | `wan` | `gate` (`this device`) | `UDP 68` | **ALLOW** | Factory `Allow-DHCP-Renew` — required to renew WAN IP (`192.168.199.26`) |
| **IN-01** | `ad_lab` | `gate` (`10.10.30.1`) | `UDP 67–68` | **ALLOW** | DHCP lease assignment for `AD-LAB` pool (`.100–.200`) |
| **IN-02a** | `infra` | `10.10.10.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 10` only |
| **IN-02b** | `soc` | `10.10.20.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 20` only |
| **IN-02c** | `ad_lab` | `10.10.30.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 30` only |
| **IN-03** | `infra, soc, ad_lab` | `gate` | `TCP 22, 80, 443` | **DROP (Log)** | Explicit block against unauthorized router administration |

---

## 3. Inter-Zone ACL Matrix (Forwarding Rules)

Rules are evaluated top-to-bottom. Any traffic not explicitly matched falls through to the implicit **Inter-Zone Default Reject/Drop**.

### A. Defense-in-Depth & Upstream Isolation

| Rule ID | Source Zone | Destination Zone / Net | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-01** | `lan, infra, soc, ad_lab` | `wan` (`RFC 1918`: `192.168.0.0/16`, `172.16.0.0/12`, `10.0.0.0/8`) | `ANY` | **DROP (Log)** | Defense-in-depth block preventing any lab host from probing the upstream home network |

### B. Administrative Access (`MGMT` / `lan`)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-02** | `lan` | `infra, soc, ad_lab` | `TCP 22, 80, 81, 443, 3389`, `ICMP` | **ALLOW** | Administrative SSH, HTTPS/Web UI (NPM, Wazuh, Zabbix), RDP (AD), and diagnostics |
| **FW-03** | `infra, soc, ad_lab` | `lan` | `ANY` | **DROP (Log)** | Strict isolation of management plane from workload and lab zones |

### C. Core Infrastructure Services (`infra` — DNS & Reverse Proxy)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-04** | `lan, soc, ad_lab` | `infra` (`10.10.10.10`, `10.10.10.20`) | `TCP/UDP 53` | **ALLOW** | Internal Split-Horizon DNS resolution (AdGuard Home / Secondary DNS) |
| **FW-05** | `ad_lab` | `infra` (`10.10.10.10`) | `TCP 443` | **ALLOW** | Optional HTTPS access to internal web apps served via Nginx Proxy Manager |

### D. Security Monitoring & Telemetry (`soc` — Wazuh & Zabbix)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-06** | `lan, infra, ad_lab` | `soc` (`10.10.20.10`) | `TCP 1514, 1515` | **ALLOW** | Wazuh agent enrollment (`1515`) and encrypted event streaming (`1514`) |
| **FW-07** | `lan, infra, ad_lab` | `soc` (`10.10.20.10`) | `UDP/TCP 514` | **ALLOW** | Syslog forwarding (OpenWrt firewall logs, network devices, Linux hosts) |
| **FW-08** | `lan, infra, ad_lab` | `soc` (`10.10.20.11`) | `TCP 10051` | **ALLOW** | Zabbix active agent telemetry reporting |
| **FW-09** | `soc` (`10.10.20.11`) | `lan, infra, ad_lab` | `TCP 10050`, `UDP 161`, `ICMP` | **ALLOW** | Zabbix Server passive checks, SNMP switch polling, and ICMP availability checks |

### E. Controlled Outbound Internet Access (`wan`)

| Rule ID | Source Zone | Destination Zone | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-10** | `infra` | `wan` (Internet only) | `TCP/UDP 53, 853`, `TCP 80, 443`, `UDP 123` | **ALLOW** | Upstream DNS/DoH/DoT resolvers, Docker image pulls, Cloudflare DNS-01 API, NTP |
| **FW-11** | `soc` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Wazuh vulnerability feeds, OS/package updates, NTP time sync |
| **FW-12** | `ad_lab` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Windows updates, lab tooling downloads, NTP time sync |
| **FW-13** | `lan` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Proxmox VE package updates (`pve-t630`, `pve-minipc`) and NTP synchronization |

---

## 4. Verification Status (Phase 2 Complete)

* [x] **MGMT (`VLAN 99`) Outbound Updates & NTP (`FW-13`):** Verified from `admin-mac` (`10.10.99.50`) and both Proxmox VE hosts (`10.10.99.10`, `10.10.99.11`) — `apt update`, `curl https://deb.debian.org`, and `timedatectl` NTP sync succeed.
* [x] **Upstream Home LAN Isolation (`FW-01`):** Verified — home LAN AdGuard and RFC 1918 targets are unreachable from lab zones.
* [x] **`VLAN 10 (INFRA)` Access & Trunk Paths (`IN-02a`, `FW-03`, `FW-10`):** Verified on both `core-switch` P2 (tagged) and `access-switch-1` P4 (untagged) — gateway reachable, `MGMT` blocked, HTTPS outbound succeeds.
* [x] **`VLAN 20 (SOC)` Trunk & `VLAN 666` Blackhole (`IN-02b`, `FW-03`, `FW-11`):** Verified on `access-switch-2` P3 — untagged frames dropped in `VLAN 666`; tagged `VLAN 20` reaches `10.10.20.1` and `1.1.1.1:443`, blocked from `MGMT`.
* [x] **`VLAN 30 (AD-LAB)` DHCP & Scoped Gateway ICMP (`IN-01`, `IN-02c`, `IN-03`, `FW-03`, `FW-12`):** Verified on `access-switch-2` P4 — DHCP lease received (`.100–.200`), `10.10.30.1` reachable, `10.10.99.1` and `10.10.99.x` management panels blocked after splitting `IN-02` into `IN-02a/b/c`.