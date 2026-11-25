# Physical Layer & Switch Port Allocation Map

This document defines the physical cabling, IEEE 802.1Q VLAN tagging, PVID settings, and administrative port states across all managed switches.

## Layer 2 Design Rules

* **Management VLAN (`99`) as Native on Uplinks:** Due to TP-Link Easy Smart (`TL-SG105E` / `TL-SG108E`) firmware limitations, switch management interfaces require untagged frames. VLAN `99` is therefore carried as **Untagged (Native / PVID 99)** across inter-switch and router uplinks (see [ADR-001](../adr/001-management-vlan-and-nic-separation.md)).
* **VLAN Pruning:** Trunk ports carry only the specific tagged VLANs required by downstream devices.
* **Blackhole Hardening (`VLAN 666`):** All unused ports are assigned to unrouted VLAN `666` (`PVID 666`) and set to administratively disabled (`Down`). Server data trunks also use `PVID 666` to drop any unexpected untagged frames.
* **Dual-NIC Plane Separation:** Proxmox hosts (`T630` and `MiniPC`) physically separate Management traffic (`NIC 1`, Access VLAN `99`) from VM/LXC workload traffic (`NIC 2`, Tagged Trunk with VLAN-aware bridge `vmbr1`).

---

## 1. `core-switch` — TP-Link TL-SG105E (`10.10.99.2`)

| Port | Connected Device & Remote Port | Mode | PVID | Untagged VLAN | Tagged VLAN(s) | Admin State | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `gate` (GL.iNet Brume 2 — LAN) | Trunk | `99` | `99` | `10, 20, 30` | **Up** | Router-on-a-Stick uplink |
| **2** | `access-switch-1` (Port 1) | Trunk | `99` | `99` | `10` | **Up** | Downlink to Infra switch (pruned) |
| **3** | `access-switch-2` (Port 1) | Trunk | `99` | `99` | `20, 30` | **Up** | Downlink to SOC/AD switch (pruned) |
| **4** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **5** | Admin Workstation (Direct Cable) | Access | `99` | `99` | *None* | **Up** | Out-of-Band Admin / Rescue Port |

---

## 2. `access-switch-1` — TP-Link TL-SG108E (`10.10.99.3`)

| Port | Connected Device & Remote Port | Mode | PVID | Untagged VLAN | Tagged VLAN(s) | Admin State | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `core-switch` (Port 2) | Trunk | `99` | `99` | `10` | **Up** | Core uplink |
| **2** | `T630` — `NIC 1` (`vmbr0`) | Access | `99` | `99` | *None* | **Up** | Proxmox VE Management Plane |
| **3** | `T630` — `NIC 2` (`vmbr1`) | Trunk | `666` | `666` | `10` | **Up** | VLAN-aware VM/LXC Data Plane |
| **4** | `Raspberry Pi 5` | Access | `10` | `10` | *None* | **Up** | Infrastructure node (Role TBD) |
| **5** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **6** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **7** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **8** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |

---

## 3. `access-switch-2` — TP-Link TL-SG108E (`10.10.99.4`)

| Port | Connected Device & Remote Port | Mode | PVID | Untagged VLAN | Tagged VLAN(s) | Admin State | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `core-switch` (Port 3) | Trunk | `99` | `99` | `20, 30` | **Up** | Core uplink |
| **2** | `MiniPC` — `NIC 1` (`vmbr0`) | Access | `99` | `99` | *None* | **Up** | Proxmox VE Management Plane |
| **3** | `MiniPC` — `NIC 2` (`vmbr1`) | Trunk | `666` | `666` | `20` | **Up** | VLAN-aware SOC VM Data Plane |
| **4** | `Workstation PC` (AD Lab / CML) | Access | `30` | `30` | *None* | **Down** | Pre-configured standby (enable on connect) |
| **5** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **6** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **7** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |
| **8** | *Unused* | Blackhole | `666` | `666` | *None* | **Down** | Administratively disabled |