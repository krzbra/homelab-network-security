# Firewall Zones & ACL Matrix (`gate` — OpenWrt)

* **Deployment Status:** Phase 2, Phase 2.5 (`vpn_admin`), and Phase 3 DNS (`FW-04` -> `10.10.10.11`) historically verified (2026-12-02); segmentation remediation documented on 2026-12-21. Static documentation review: 2026-12-25. No new runtime tests performed.

This document defines the Zone-Based Firewall architecture, default zone policies, baseline OpenWrt hardening, and granular inter-VLAN Access Control Lists (ACLs) enforced on the edge router (`gate` — GL.iNet Brume 2).

## Security & Platform Principles

* **Default Deny (Zero Trust Inter-VLAN):** All inter-zone forwarding is explicitly rejected/dropped unless permitted by a documented rule below.
* **Defense-in-Depth (Upstream Isolation):** Although the upstream Ubiquiti VLAN 199 already isolates the lab from the home LAN, `gate` enforces an explicit outbound `DROP` rule (`FW-01`) toward private RFC 1918 space on the WAN interface to prevent lateral movement in case of upstream misconfiguration.
* **Management Plane Protection:** Administrative access to `gate` (key-only SSH/LuCI) and hypervisors (`VLAN 99`) is strictly restricted to the local `MGMT` zone (`lan`) and the authenticated WireGuard zone (`vpn_admin`). No management services or inbound ports are exposed on `WAN` (`192.168.199.26`).
* **NAT-Free Remote Administration:** `vpn_admin` operates without Masquerading so internal hosts, firewall logs, and future Wazuh SIEM can see real client VPN source IPs (`10.99.0.10–.12`).
* **Weak Host Model Mitigation (Scoped Input Rules):** Because Linux/OpenWrt evaluates packets addressed to *any* local router IP in the `INPUT` chain regardless of ingress interface, gateway ICMP rules (`IN-02a/b/c`) are explicitly bound to each zone's own gateway IP rather than `Any` (see [RCA-003](../troubleshooting/003-weak-host-icmp-and-headless-proxmox-migration.md)).
* **Default Rule Hardening:** Unused factory OpenWrt rules allowing unsolicited WAN traffic (`Allow-ISAKMP`, `Allow-IPSec-ESP`, `Allow-IGMP`, `Allow-DHCPv6`, `Allow-MLD`, `Allow-ICMPv6-Input`, `Allow-ICMPv6-Forward`, and `Support-UDP-Traceroute`) are disabled. Only `Allow-DHCP-Renew` remains active to maintain the WAN DHCP reservation.
* **Bridge VLAN Compatibility:** GL.iNet *Network Acceleration* (MediaTek hardware flow offloading) and LuCI software/hardware flow offloading are disabled to prevent dropped TCP streams over filtered `br-lan.*` VLAN interfaces (see [RCA-001](../troubleshooting/001-brume2-vlan-offloading-and-dns.md)).
* **Unrouted Blackhole:** `VLAN 666 (BLACKHOLE)` is Layer 2 only and has no Layer 3 interface or firewall zone on `gate`.

---

## 1. Firewall Zones & Default Policies (OpenWrt)

| Zone Name | Associated Interface / VLAN | Input (to `gate`) | Output (from `gate`) | Intra-Zone Forward | Masquerading (NAT) | Zone-Level Forward To | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`wan`** | `wan` (`VLAN 199` untrusted) | `DROP` | `ACCEPT` | `REJECT` | **Enabled** | *None* | Untrusted uplink to Ubiquiti (`192.168.199.24/30`) |
| **`lan` (`MGMT`)** | `br-lan.99` (`10.10.99.0/24`) | `ACCEPT` | `ACCEPT` | `ACCEPT` | Disabled | *Via ACLs* | Trusted local admin zone (Rescue Port & hypervisor plane) |
| **`vpn_admin`** | `wg0` (`10.99.0.0/24`) | `ACCEPT` | `ACCEPT` | `REJECT` | Disabled | `lan`, `infra`, `soc`, `ad_lab` | Authenticated remote admin devices via Oracle WireGuard Hub |
| **`infra`** | `br-lan.10` (`10.10.10.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Core DNS LXC (`dns-pihole`), Docker VM (`docker-infra`) & RPi 5 |
| **`soc`** | `br-lan.20` (`10.10.20.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Wazuh SIEM & Zabbix monitoring |
| **`ad_lab`** | `br-lan.30` (`10.10.30.0/24`) | `REJECT` | `ACCEPT` | `REJECT` | Disabled | *Via ACLs* | Active Directory lab & CML workstation |

*Note: Intra-VLAN traffic (e.g., `admin-mac` accessing Proxmox Web UI on `10.10.99.10:8006` or switch management `10.10.99.2–4`) is switched at Layer 2 and does not traverse the firewall. Because `vpn_admin` has forwarding allowed only outbound toward internal zones (one-way stateful), no lab workload can initiate new connections into the VPN overlay.*

---

## 2. Router Input Rules (Traffic Destined to `gate`)

Because `Input` is set to `REJECT` for workload zones (`infra`, `soc`, `ad_lab`), only essential local router services are opened, with destination IPs strictly scoped to prevent cross-interface probing:

| Rule ID | Source Zone | Destination (`this device`) | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SYS-01** | `wan` | `gate` (`this device`) | `UDP 68` | **ALLOW** | Factory `Allow-DHCP-Renew` — required to renew WAN IP (`192.168.199.26`) |
| **IN-01** | `ad_lab` | `gate` (local device; no destination IP filter in snapshot) | `UDP 67–68` | **ALLOW** | DHCP lease assignment for `AD-LAB` pool (`.100–.200`) |
| **IN-02a** | `infra` | `10.10.10.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 10` only |
| **IN-02b** | `soc` | `10.10.20.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 20` only |
| **IN-02c** | `ad_lab` | `10.10.30.1` | `ICMP (Echo Request)` | **ALLOW** | Gateway reachability diagnostics for `VLAN 30` only |
| **IN-03** | `infra, soc, ad_lab` | `gate` | `TCP 22, 80, 443` | **DROP** | Explicit block against unauthorized router administration |

---

## 3. Inter-Zone ACL Matrix (Forwarding Rules)

The matrix describes intended service flows, not a literal rendering of the compiled ruleset. Chain placement, stateful handling, zone forwardings and vendor includes affect evaluation. Compare with the [saved UCI snapshot](../../config/network/firewall/gate-firewall) and the [December remediation report](../troubleshooting/006-openwrt-orphaned-forwarding-vlan-leak.md).

### A. Defense-in-Depth & Upstream Isolation

| Rule ID | Source Zone | Destination Zone / Net | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-01** | `*` (Any) | `wan` (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) | All | `DROP` | Prevent RFC1918 leakage from lab VLANs into upstream home LAN |

### B. Administrative Access (`MGMT` / `lan` & `vpn_admin`)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-02** | `lan` | `infra, soc, ad_lab` | `TCP 22, 80, 81, 443, 3389`, `ICMP` | **ALLOW** | Administrative SSH, HTTPS/Web UI (Pi-hole, NPM, Wazuh, Zabbix), RDP (AD), and diagnostics |
| **FW-03** | `infra, soc, ad_lab` | `lan` | `ANY` | **DROP** | Strict isolation of management plane from workload and lab zones |
| **ZONE-VPN** | `vpn_admin` | `lan, infra, soc, ad_lab` | `ANY` *(Zone Forward)* | **ALLOW** | Full remote administration from authenticated WireGuard admin devices (no NAT) |

### C. Core Infrastructure Services (`infra` — DNS & Reverse Proxy)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-04** | `lan, soc, ad_lab` | `infra` (`10.10.10.11`, `10.10.10.20`) | `TCP/UDP 53` | **ALLOW** | Internal Split-Horizon DNS resolution (`dns-pihole` primary + future secondary DNS) |
| **FW-05** | `ad_lab` | `infra` (`10.10.10.10`) | `TCP 443` | **ALLOW** | Optional HTTPS access to internal web apps served via Nginx Proxy Manager |

### D. Security Monitoring & Telemetry (`soc` — Wazuh & Zabbix)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-06** | `lan, infra, ad_lab` | `soc` (`10.10.20.10`) | `TCP 1514, 1515` | **ALLOW** | Wazuh agent enrollment (`1515`) and encrypted event streaming (`1514`) |
| **FW-07** | `lan, infra, ad_lab` | `soc` (`10.10.20.10`) | `UDP/TCP 514` | **ALLOW** | Syslog forwarding from hosts in the listed source zones (router-originated logs use OUTPUT) |
| **FW-08** | `lan, infra, ad_lab` | `soc` (`10.10.20.11`) | `TCP 10051` | **ALLOW** | Zabbix active agent telemetry reporting |
| **FW-09** | `soc` (`10.10.20.11`) | `lan, infra, ad_lab` | `TCP 10050`, `UDP 161`, `ICMP` | **ALLOW** | Zabbix Server passive checks, SNMP switch polling, and ICMP availability checks |

### E. Controlled Outbound Internet Access (`wan`)

| Rule ID | Source Zone | Destination Zone | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-10** | `infra` | `wan` (Internet only) | `TCP/UDP 53, 853`, `TCP 80, 443`, `UDP 123` | **ALLOW** | Recursive Unbound root queries, DoH/DoT, Docker pulls, Cloudflare DNS-01 API, NTP |
| **FW-11** | `soc` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Wazuh vulnerability feeds, OS/package updates, NTP time sync |
| **FW-12** | `ad_lab` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Windows updates, lab tooling downloads, NTP time sync |
| **FW-13** | `lan` | `wan` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Proxmox VE package updates (`pve-t630`, `pve-minipc`) and NTP synchronization |

---

## 4. Configuration reconciliation (2026-12-25)

Static comparison with the saved UCI snapshot; no router changes or new live tests were performed. The matrix above describes policy intent where noted below.

| Item | Saved configuration | Review status / intended follow-up |
| --- | --- | --- |
| WAN input | DROP | Matrix corrected |
| IN-01 | UDP 67–68, no destination IP restriction | Review at Windows DHCP migration; do not disable prematurely |
| IN-02 | Three entries with the same name, destination IP scoped; no explicit ICMP type | Echo-request-only intent and unique naming require review |
| IN-03 / FW-03 | DROP; no explicit rule logging | Logging is not confirmed; review rate-limited logging separately |
| FW-01 / FW-05 | RFC 1918 ranges and destination host restriction match December remediation | Recorded as corrected in RCA-006 |
| FW-02 / FW-09 | Mixed ICMP and port-bearing protocols in a single rule | Intended service matrix retained; effective matching needs compiled-rule review and tests |
| FW-04 / FW-07 / FW-11–13 | No explicit protocol field | Do not assume effective protocol matching without reviewing compiled rules |
| FW-10 | TCP and UDP across the entire listed port set | Narrower per-service intent differs from snapshot |
| FW-06–09 | Rules present; monitoring services planned | Service-level validation pending deployment |
| vpn_admin | Broad forwarding to all four internal zones; router input ACCEPT | Deliberate current design; least-privilege review pending |
| Global defaults / IPv6 | Default input ACCEPT; vendor includes and wan6 present | Effective policies, interface coverage and IPv6 isolation need separate runtime review |

Historical verification below remains unchanged in scope; it is not evidence that every rule or protocol combination has been tested. Repeat positive and negative checks after any approved firewall change.

## 5. Historical Verification Status

* [x] **MGMT (`VLAN 99`) Outbound Updates & NTP (`FW-13`):** Verified from `admin-mac` (`10.10.99.50`) and both Proxmox VE hosts (`10.10.99.10`, `10.10.99.11`).
* [x] **Upstream Home LAN Isolation (`FW-01`):** Verified — home LAN AdGuard and RFC 1918 targets are unreachable from lab zones.
* [x] **`VLAN 10`, `VLAN 20`, `VLAN 30`, `VLAN 666` Edge Ports:** All tagging, DHCP, Blackhole drops, and scoped gateway ICMP (`IN-02a/b/c`) verified.
* [x] **`vpn_admin` (`wg0`) Hub <-> Lab Routing & Client Split-Tunneling (Phase 2.5):** Verified across Mac, iPhone, and iPad with local-ISP lab egress confirmed.
* [x] **Internal DNS (`FW-04` -> `10.10.10.11`) & Recursive Unbound (`FW-10`):** Verified — `dns-pihole` resolves `*.mgmt.example.com`, `*.lab.example.com`, and recursive DNSSEC queries for VPN clients (`10.99.0.0/24`) and internal VLANs.