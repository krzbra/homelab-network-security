# Firewall Zones & ACL Matrix (`gate` — OpenWrt)

* **Deployment Status:** Phase 2 & Phase 2.5 (`vpn_admin` End-to-End) Complete & Verified (2026-12-01).

This document defines the Zone-Based Firewall architecture, default zone policies, baseline OpenWrt hardening, and granular inter-VLAN Access Control Lists (ACLs) enforced on the edge router (`gate` — GL.iNet Brume 2).

## Security & Platform Principles

* **Default Deny (Zero Trust Inter-VLAN):** All inter-zone forwarding is explicitly rejected/dropped unless permitted by a documented rule below.
* **Defense-in-Depth (Upstream Isolation):** Although the upstream Ubiquiti VLAN 199 already isolates the lab from the home LAN, `gate` enforces an explicit outbound `DROP` rule (`FW-01`) toward private RFC 1918 space on the WAN interface to prevent lateral movement in case of upstream misconfiguration.
* **Management Plane Protection:** Administrative access to `gate` (SSH/LuCI) and hypervisors (`VLAN 99`) is strictly restricted to the local `MGMT` zone (`lan`) and the authenticated WireGuard zone (`vpn_admin`). No management services or inbound ports are exposed on `WAN` (`192.168.199.26`).
* **NAT-Free Remote Administration:** `vpn_admin` operates without Masquerading so internal hosts, firewall logs, and Wazuh SIEM see real client VPN source IPs (`10.99.0.10–.12`).
* **Weak Host Model Mitigation (Scoped Input Rules):** Because Linux/OpenWrt evaluates packets addressed to *any* local router IP in the `INPUT` chain regardless of ingress interface, gateway ICMP rules (`IN-02a/b/c`) are explicitly bound to each zone's own gateway IP rather than `Any` (see [RCA-003](../troubleshooting/003-weak-host-icmp-and-headless-proxmox-migration.md)).
* **Default Rule Hardening:** Unused factory OpenWrt rules allowing unsolicited WAN traffic (`Allow-ISAKMP`, `Allow-IPSec-ESP`, `Allow-IGMP`, `Allow-DHCPv6`, `Allow-MLD`, `Allow-ICMPv6-Input`, `Allow-ICMPv6-Forward`, and `Support-UDP-Traceroute`) are disabled. Only `Allow-DHCP-Renew` remains active to maintain the WAN DHCP reservation.
* **Bridge VLAN Compatibility:** GL.iNet *Network Acceleration* (MediaTek hardware flow offloading) and LuCI software/hardware flow offloading are disabled to prevent dropped TCP streams over filtered `br-lan.*` VLAN interfaces (see [RCA-001](../troubleshooting/001-brume2-vlan-offloading-and-dns.md)).
* **Unrouted Blackhole:** `VLAN 666 (BLACKHOLE)` is Layer 2 only and has no Layer 3 interface or firewall zone on `gate`.

---

## 1. Firewall Zones & Default Policies (OpenWrt)

| Zone Name | Associated Interface / VLAN | Input (to `gate`) | Output (from `gate`) | Intra-Zone Forward | Masquerading (NAT) | Zone-Level Forward To | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`wan`** | `wan` (`VLAN 199` untrusted) | `REJECT` | `ACCEPT` | `REJECT` | **Enabled** | *None* | Untrusted uplink to Ubiquiti (`192.168.199.24/30`) |
| **`lan` (`MGMT`)** | `br-lan.99` (`10.10.99.0/24`) | `ACCEPT` | `ACCEPT` | `ACCEPT` | Disabled | *Via ACLs* | Trusted local admin zone (Rescue Port & hypervisor plane) |
| **`vpn_admin`** | `wg0` (`10.99.0.0/24`) | `ACCEPT` | `ACCEPT` | `REJECT` | Disabled | `lan`, `infra`, `soc`, `ad_lab` | Authenticated remote admin devices via Oracle WireGuard Hub |
| **`infra`** | `br-lan.10` (`10.10.10.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Core Docker services (DNS, NPM) & Raspberry Pi 5 |
| **`soc`** | `br-lan.20` (`10.10.20.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Wazuh SIEM & Zabbix monitoring |
| **`ad_lab`** | `br-lan.30` (`10.10.30.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Active Directory lab & CML workstation |

*Note: Intra-VLAN traffic (e.g., `admin-mac` accessing Proxmox Web UI on `10.10.99.10:8006` or switch management `10.10.99.2–4`) is switched at Layer 2 and does not traverse the firewall. Because `vpn_admin` has forwarding allowed only outbound toward internal zones (one-way stateful), no lab workload can initiate new connections into the VPN overlay.*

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

Rules are evaluated top-to-bottom. Any traffic not explicitly matched falls through to the implicit **Inter-Zone Default Reject/Drop** (except zone-level forwarding explicitly granted to `vpn_admin`).

### A. Defense-in-Depth & Upstream Isolation

| Rule ID | Source Zone | Destination Zone / Net | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-01** | `lan, infra, soc, ad_lab` | `wan` (`RFC 1918`: `192.168.0.0/16`, `172.16.0.0/12`, `10.0.0.0/8`) | `ANY` | **DROP (Log)** | Defense-in-depth block preventing any lab host from probing the upstream home network |

### B. Administrative Access (`MGMT` / `lan` & `vpn_admin`)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-02** | `lan` | `infra, soc, ad_lab` | `TCP 22, 80, 81, 443, 3389`, `ICMP` | **ALLOW** | Administrative SSH, HTTPS/Web UI (NPM, Wazuh, Zabbix), RDP (AD), and diagnostics |
| **FW-03** | `infra, soc, ad_lab` | `lan` | `ANY` | **DROP (Log)** | Strict isolation of management plane from workload and lab zones |
| **ZONE-VPN** | `vpn_admin` | `lan, infra, soc, ad_lab` | `ANY` *(Zone Forward)* | **ALLOW** | Full remote administration from authenticated WireGuard admin devices (no NAT) |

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

## 4. Verification Status

* [x] **MGMT (`VLAN 99`) Outbound Updates & NTP (`FW-13`):** Verified from `admin-mac` (`10.10.99.50`) and both Proxmox VE hosts (`10.10.99.10`, `10.10.99.11`).
* [x] **Upstream Home LAN Isolation (`FW-01`):** Verified — home LAN AdGuard and RFC 1918 targets are unreachable from lab zones.
* [x] **`VLAN 10`, `VLAN 20`, `VLAN 30`, `VLAN 666` Edge Ports:** All tagging, DHCP, Blackhole drops, and scoped gateway ICMP (`IN-02a/b/c`) verified.
* [x] **`vpn_admin` (`wg0`) Hub <-> Lab Routing (Phase 2.5, Stage 3):** Verified from Oracle VPS (`10.99.0.1`) — active handshake over dual-NAT and `0%` packet loss to `10.99.0.2`, `10.10.99.1`, `10.10.99.2`, and `10.10.99.10` without NAT.
* [x] **`vpn_admin` End-to-End Client Tests & Split-Routing (Phase 2.5, Stage 4):** Verified Web UI/SSH access from `admin-mac` (Wi-Fi), `admin-phone` (LTE/5G), and `admin-ipad` with client Split-Tunneling active and lab internet egress confirmed via local `wan` (`192.168.199.25`).