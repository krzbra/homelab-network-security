# RCA-003: Cross-VLAN ICMP Reachability to `10.10.99.1` (Weak Host Model) & Headless Proxmox VE Onboarding

* **Date:** 2026-11-29
* **Affected Devices:** `gate` (GL.iNet Brume 2 — OpenWrt), `pve-t630` (`10.10.99.10`), `pve-minipc` (`10.10.99.11`)
* **Phase:** Phase 2 — Edge-Port Validation & Hypervisor Onboarding
* **Status:** Resolved

---

## Part A: Cross-VLAN ICMP Response from Management Gateway (`10.10.99.1`)

### Symptom

During edge-port validation on `access-switch-2` Port 4 (`VLAN 30 / AD-LAB`, DHCP client), management web UIs on `10.10.99.x` were properly blocked, yet `ping 10.10.99.1` unexpectedly succeeded from `VLAN 30`.

### Root Cause

Two factors combined to produce this behavior:

1. **Linux / OpenWrt Weak Host Model:** On Linux-based routers, any packet destined for *any* local IP address owned by the router (`10.10.99.1`, `10.10.10.1`, `10.10.20.1`, `10.10.30.1`) is processed in the **`INPUT`** chain regardless of the ingress VLAN interface — bypassing inter-zone **`FORWARD`** rules such as `FW-03`.
2. **Unscoped `IN-02` Rule:** The original `IN-02` (`Allow-Lab-ICMP-GW`) rule allowed `ICMP Echo Request` from `infra`, `soc`, and `ad_lab` to `Device (input)` with destination IP left as `Any`. Consequently, `gate` responded to pings targeting its `VLAN 99` address (`10.10.99.1`) arriving from `VLAN 30`.

### Resolution

Replaced the single broad `IN-02` rule in LuCI (**Network - Firewall - Traffic Rules**) with three destination-scoped rules (`Device (input)`, `ICMP echo-request`, `ACCEPT`):

* **`IN-02a` (`Allow-INFRA-ICMP-GW`):** Source `infra` -> Destination IP `10.10.10.1`
* **`IN-02b` (`Allow-SOC-ICMP-GW`):** Source `soc` -> Destination IP `10.10.20.1`
* **`IN-02c` (`Allow-AD-ICMP-GW`):** Source `ad_lab` -> Destination IP `10.10.30.1`

### Verification

Re-tested from `VLAN 30` (`access-switch-2` Port 4):
* `ping 10.10.30.1` -> succeeded (`0%` packet loss).
* `ping 10.10.99.1` -> blocked (`100%` packet loss).
* `ping 10.10.99.4` & management Web UIs -> remained blocked (`FW-03` / `IN-03`).

---

## Part B: Headless Network Migration of Existing Proxmox VE Hosts

### Challenge

Both hypervisors (`pve-t630` and `pve-minipc`) already had Proxmox VE installed with legacy IP configurations from prior use, and needed to be migrated into `VLAN 99 (MGMT)` (`10.10.99.10` / `10.10.99.11`) without attaching a physical monitor or keyboard.

### Execution Method

1. **Direct-Link ARP Discovery:** Connected each server's `NIC 1` directly to the admin Mac via Ethernet and ran `tcpdump` filtering on ARP frames during boot to identify each host's legacy static IP address from Gratuitous ARP / gateway lookup traffic.
2. **SSH Reconfiguration & Safety Checks:** Temporarily matched the Mac's subnet to each discovered legacy IP, connected via SSH, backed up `/etc/network/interfaces` and `/etc/hosts`, verified the active physical interface via `ip -br link`, and updated:
   * `/etc/network/interfaces` (`vmbr0` set to `10.10.99.10/24` and `10.10.99.11/24`, gateway `10.10.99.1`).
   * `/etc/hosts` (updated node IP while preserving existing Proxmox cluster hostname).
   * `/etc/resolv.conf` (temporary DNS `10.10.99.1`).
   * Validated syntax before reboot with `ifreload -a --syntax-check`.
3. **Dual-NIC Plane Separation:** Rebooted both hosts, connected `NIC 1` to Port 2 (`Access VLAN 99`) and `NIC 2` to Port 3 (`Trunk VLAN 10 / 20`, `PVID 666`) on their respective access switches, and created IP-less, VLAN-aware `vmbr1` bridges via the Proxmox Web UI. Unused onboard Wi-Fi (`wlo1` on `pve-minipc`) remains unbridged and inactive (`Active: No`, `Autostart: No`).

### Verification

Confirmed on both `pve-t630` (`10.10.99.10`) and `pve-minipc` (`10.10.99.11`):
* Proxmox Web UI (`:8006`) and SSH reachable over `VLAN 99`.
* `ip -br link` & `bridge vlan show` confirm `vmbr0`, `vmbr1` (VLAN-aware), and both physical NICs are `UP`.
* `ip -br -4 addr show vmbr1` confirms zero host IP exposure on the data plane.
* `timedatectl status`, `curl -I https://deb.debian.org`, and `apt update` confirm NTP synchronization and outbound package access (`FW-13`).