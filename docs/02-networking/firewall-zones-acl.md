# Firewall Zones & ACL Matrix (`gate` — OpenWrt)

This document defines the Zone-Based Firewall architecture, default zone policies, and granular inter-VLAN Access Control Lists (ACLs) enforced on the edge router (`gate` — GL.iNet Brume 2).

## Security Principles

* **Default Deny (Zero Trust Inter-VLAN):** All inter-zone forwarding is explicitly rejected/dropped unless permitted by a documented rule below.
* **Defense-in-Depth (Upstream Isolation):** Although the upstream Ubiquiti VLAN 199 already isolates the lab from the home LAN, `gate` enforces an explicit outbound `DROP` rule toward private RFC 1918 space on the WAN interface to prevent lateral movement in case of upstream misconfiguration.
* **Management Plane Protection:** Administrative access to `gate` (SSH/LuCI) and hypervisors (`VLAN 99`) is strictly restricted to the `MGMT` zone. No management services are exposed on `WAN` (`192.168.199.26`).
* **Unrouted Blackhole:** `VLAN 666 (BLACKHOLE)` is Layer 2 only and has no Layer 3 interface or firewall zone on `gate`.

---

## 1. Firewall Zones & Default Policies (OpenWrt)

| Zone Name | Associated Interface / VLAN | Input (to `gate`) | Output (from `gate`) | Intra-Zone Forward | Masquerading (NAT) | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`WAN`** | `wan` (`VLAN 199` untrusted) | `REJECT` | `ACCEPT` | `REJECT` | **Enabled** | Untrusted uplink to Ubiquiti (`192.168.199.24/30`) |
| **`MGMT`** | `VLAN 99` (`10.10.99.0/24`) | `ACCEPT` | `ACCEPT` | `ACCEPT` | Disabled | Trusted admin zone (full access to `gate` LuCI/SSH) |
| **`INFRA`** | `VLAN 10` (`10.10.10.0/24`) | `REJECT` | `ACCEPT` | `ACCEPT` | Disabled | Core Docker services (DNS, NPM) & Raspberry Pi 5 |
| **`SOC`** | `VLAN 20` (`10.10.20.0/24`) | `REJECT` | `ACCEPT` | `ACCEPT` | Disabled | Wazuh SIEM & Zabbix monitoring |
| **`AD_LAB`** | `VLAN 30` (`10.10.30.0/24`) | `REJECT` | `ACCEPT` | `ACCEPT` | Disabled | Active Directory lab & CML workstation |

*Note: Intra-VLAN traffic (e.g., `admin-mac` accessing Proxmox Web UI on `10.10.99.10:8006` or switch management `10.10.99.2–4`) is switched at Layer 2 and does not traverse the firewall.*

---

## 2. Router Input Rules (Traffic Destined to `gate`)

Because `Input` is set to `REJECT` for workload zones (`INFRA`, `SOC`, `AD_LAB`), only essential local router services are opened:

| Rule ID | Source Zone | Destination | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IN-01** | `AD_LAB` | `gate` (`10.10.30.1`) | `UDP 67–68` | **ALLOW** | DHCP lease assignment for `AD-LAB` pool (`.100–.200`) |
| **IN-02** | `INFRA, SOC, AD_LAB` | `gate` | `ICMP (Echo Request)` | **ALLOW** | Basic gateway reachability diagnostics (`ping`) |
| **IN-03** | `INFRA, SOC, AD_LAB` | `gate` | `TCP 22, 80, 443` | **DROP (Log)** | Explicit block against unauthorized router administration |

---

## 3. Inter-Zone ACL Matrix (Forwarding Rules)

Rules are evaluated top-to-bottom. Any traffic not explicitly matched falls through to the implicit **Inter-Zone Default Reject/Drop**.

### A. Defense-in-Depth & Upstream Isolation

| Rule ID | Source Zone | Destination Zone / Net | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-01** | `MGMT, INFRA, SOC, AD_LAB` | `WAN` (`RFC 1918`: `192.168.0.0/16`, `172.16.0.0/12`, `10.0.0.0/8`) | `ANY` | **DROP (Log)** | Defense-in-depth block preventing any lab host from probing the upstream home network |

### B. Administrative Access (`MGMT`)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-02** | `MGMT` | `INFRA, SOC, AD_LAB` | `TCP 22, 80, 443, 81, 3389`, `ICMP` | **ALLOW** | Administrative SSH, HTTPS/Web UI (NPM, Wazuh, Zabbix), RDP (AD), and diagnostics |
| **FW-03** | `INFRA, SOC, AD_LAB` | `MGMT` | `ANY` | **DROP (Log)** | Strict isolation of management plane from workload and lab zones |

### C. Core Infrastructure Services (`INFRA` — DNS & Reverse Proxy)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-04** | `MGMT, SOC, AD_LAB` | `INFRA` (`10.10.10.10`, `10.10.10.20`) | `TCP/UDP 53` | **ALLOW** | Internal Split-Horizon DNS resolution (AdGuard Home / Secondary DNS) |
| **FW-05** | `AD_LAB` | `INFRA` (`10.10.10.10`) | `TCP 443` | **ALLOW** | Optional HTTPS access to internal web apps served via Nginx Proxy Manager |

### D. Security Monitoring & Telemetry (`SOC` — Wazuh & Zabbix)

| Rule ID | Source Zone | Destination Zone / Host | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-06** | `MGMT, INFRA, AD_LAB` | `SOC` (`10.10.20.10`) | `TCP 1514, 1515` | **ALLOW** | Wazuh agent enrollment (`1515`) and encrypted event streaming (`1514`) |
| **FW-07** | `MGMT, INFRA, AD_LAB` | `SOC` (`10.10.20.10`) | `UDP/TCP 514` | **ALLOW** | Syslog forwarding (OpenWrt firewall logs, network devices, Linux hosts) |
| **FW-08** | `MGMT, INFRA, AD_LAB` | `SOC` (`10.10.20.11`) | `TCP 10051` | **ALLOW** | Zabbix active agent telemetry reporting |
| **FW-09** | `SOC` (`10.10.20.11`) | `MGMT, INFRA, AD_LAB` | `TCP 10050`, `UDP 161`, `ICMP` | **ALLOW** | Zabbix Server passive checks, SNMP switch polling, and ICMP availability checks |

### E. Controlled Outbound Internet Access (`WAN`)

| Rule ID | Source Zone | Destination Zone | Protocol / Port | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FW-10** | `INFRA` | `WAN` (Internet only) | `TCP/UDP 53, 853`, `TCP 80, 443`, `UDP 123` | **ALLOW** | Upstream DNS/DoH/DoT resolvers, Docker image pulls, Cloudflare DNS-01 API, NTP |
| **FW-11** | `SOC` | `WAN` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Wazuh vulnerability feeds, OS/package updates, NTP time sync |
| **FW-12** | `AD_LAB` | `WAN` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Windows updates, lab tooling downloads, NTP time sync |
| **FW-13** | `MGMT` | `WAN` (Internet only) | `TCP 80, 443`, `UDP 123` | **ALLOW** | Proxmox VE package updates (`pve-t630`, `pve-minipc`) and NTP synchronization |

---

## 4. Verification Plan (Phase 2 Test Cases)

After deploying the rules on `gate`, the following tests will be executed and logged as proof of segmentation:

1. **Isolation Test (Negative):** From a test host in `VLAN 10 (INFRA)`, attempt `ping` and `curl`/`ssh` to `10.10.99.2` (`core-switch`) and to a host in the upstream home LAN — **Expected:** Timeout / Dropped, entry visible in OpenWrt firewall logs.
2. **Router Input Protection (Negative):** From `VLAN 10 (INFRA)`, attempt SSH (`22`) and HTTPS (`443`) to `10.10.10.1` (`gate`) — **Expected:** Connection refused/dropped.
3. **Allowed Service Flow (Positive):** From `VLAN 99 (MGMT)`, verify SSH/HTTPS reachability to `VLAN 10` and `VLAN 20`, and outbound internet connectivity (`curl -I https://cloudflare.com`) — **Expected:** Success.