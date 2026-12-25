# ADR-001: Management VLAN Handling on Easy Smart Switches & Dual-NIC Plane Separation

* **Status:** Accepted
* **Date:** 2026-11-25

## Context

The homelab uses consumer/SMB managed switches (`TP-Link TL-SG105E` and `TL-SG108E`) alongside dual-NIC virtualization hosts (`HP T630` and `MiniPC`). Standard enterprise Layer 2 hardening recommends moving the Native VLAN to an unused dummy VLAN (e.g., VLAN `999`) and carrying the Management VLAN as tagged traffic. However, TP-Link Easy Smart switches lack a dedicated tagged Management VLAN feature and expect untagged management traffic on their uplink ports.

Additionally, running Proxmox management interfaces and guest VM/LXC VLANs over a single trunked NIC increases the risk of administrative lockout during VLAN experiments and mixes management and workload planes.

## Decisions

1. **Carry `VLAN 99 (MGMT)` as Untagged (Native / PVID 99) on switch uplinks:** Instead of using a dummy Native VLAN `999`, `VLAN 99` serves as the untagged native VLAN between `gate` and all switches, while default `VLAN 1` is removed from active ports.
2. **Maintain a dedicated physical Rescue Port:** `core-switch` Port 5 remains enabled as `Access VLAN 99` to provide local physical recovery over the existing switching infrastructure in the absence of serial console ports.
3. **Physically separate Management Plane and Data Plane on hypervisors:**
   * `NIC 1` (`vmbr0`) connects to an `Access VLAN 99` port strictly for Proxmox Web UI and SSH.
   * `NIC 2` (`vmbr1`, VLAN-aware, no host IP assigned) connects to a pruned Tagged Trunk port (`PVID 666` blackhole) exclusively for VM and LXC container workloads.

The rescue port is an in-band recovery path, not an independent out-of-band management network. Management-plane reachability depends on hardware revision, firmware and VLAN configuration; validate isolation on the deployed switches.

## Consequences

* **Positive:**
  * Reduces the risk of management lockouts on TP-Link Easy Smart switches while maintaining intended L2 isolation from workload VLANs (`10`, `20`, `30`).
  * Allows safe experimentation with Proxmox VLAN tagging without losing access to hypervisor management.
  * Pre-configures hypervisors as VLAN-aware from Day 1, supporting multiple VMs and LXC containers across current and future VLANs without bridge refactoring.
* **Negative / Trade-offs:**
  * Deviates from strict Cisco-style dummy Native VLAN tagging due to hardware constraints.
  * Consumes two switch ports per Proxmox host (acceptable given available capacity on 8-port access switches).