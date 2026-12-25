# Architecture Overview

This overview summarizes the documented homelab design and implementation status. It does not replace the detailed network inventory or represent a live audit.

## Design goals

- Separate lab workloads from the upstream home network and separate management from workload traffic.
- Practice routing, VLANs, firewall policies, virtualization, container services and identity administration.
- Maintain reproducible documentation and record actual test results and troubleshooting.

## Components and trust boundaries

| Component | Role | Status in repository |
| --- | --- | --- |
| Ubiquiti upstream network / GL.iNet Brume 2 | Isolated WAN transit and lab gateway | Implemented |
| TP-Link core and access switches | VLAN transport and endpoint attachment | Implemented |
| T630 and MiniPC | Proxmox compute; separate management and workload NICs | Implemented |
| Oracle Cloud VPS | WireGuard remote administration hub | Implemented |
| Pi-hole / Unbound, NPM, NetBox | Internal DNS, reverse proxy and inventory | Implemented |
| Workstation PC | VirtualBox/VMware lab connectivity | Onboarding documented |
| Raspberry Pi 5, Wazuh, Zabbix | Secondary DNS and monitoring | Planned |

## References

- [Topology and roadmap](../../README.md)
- [Physical diagram](../../diagrams/homelab.drawio.svg)
- [IPAM and VLANs](../02-networking/ipam-and-vlans.md)
- [Switch port map](../02-networking/switch-port-map.md)
- [Firewall policy and reconciliation](../02-networking/firewall-zones-acl.md)
- [Remote access](../02-networking/wireguard-hub-and-spoke.md)
- [Architecture decision](../adr/001-management-vlan-and-nic-separation.md)
- [Troubleshooting](../troubleshooting/)

## Status convention

- **Planned:** not recorded as implemented.
- **Implemented:** configuration or deployment recorded.
- **Verified:** a specific test and its outcome are recorded; historical verification does not imply current health.
- **Pending review:** configuration drift or incomplete evidence requires follow-up.

NetBox is intended as the operational inventory; Git stores reviewed documentation, sanitized configuration snapshots and decisions. Reconcile discrepancies rather than assuming either is automatically current.
