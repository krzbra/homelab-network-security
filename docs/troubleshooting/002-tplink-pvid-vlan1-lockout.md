# RCA-002: Management Lockout on `access-switch-2` Caused by Removing `VLAN 1` Before Updating PVID

* **Date:** 2026-11-27
* **Affected Device:** `access-switch-2` (TP-Link TL-SG108E — `10.10.99.4`)
* **Phase:** Phase 2 — Managed Switch Deployment
* **Status:** Resolved

---

## Symptom

During initial offline configuration of `access-switch-2` via Port 2 (`192.168.0.1`), web UI access and ICMP reachability were immediately lost after modifying `802.1Q VLAN` membership, making the switch unreachable without a physical factory reset.

---

## Root Cause

On TP-Link Easy Smart switches (`TL-SG105E` / `TL-SG108E`), **ingress untagged frames** are classified strictly according to the port's **PVID**, while **egress untagged frames** depend on `802.1Q VLAN` port membership.

Because default `VLAN 1` was changed to `Not Member` on the active management port (Port 2) **before** changing Port 2's **PVID** from `1` to `99`:

1. Incoming management frames from the admin workstation continued to be tagged internally as `VLAN 1` on ingress (due to `PVID = 1`).
2. Because Port 2 was no longer a member of `VLAN 1`, the switch dropped the ingress traffic before it could reach the management interface, causing an immediate lockout.

---

## Resolution

1. Performed a hardware factory reset on `access-switch-2` using the recessed reset button.
2. Reconfigured the switch cleanly following the strict safe ordering sequence:
   * Step 1: Enable `802.1Q VLAN` and create target VLANs (`99`, `20`, `30`, `666`) with `VLAN 99` set to `Untagged` on Ports 1 and 2.
   * Step 2: Update **802.1Q PVID Setting** on Ports 1 and 2 from `1` to `99` **first** (`Apply`).
   * Step 3: Only after `PVID = 99` is active, remove default `VLAN 1` membership from configured ports.
   * Step 4: Change management IP to `10.10.99.4/24`, reconnect on `VLAN 99`, and execute **Save Config** to persist settings to Flash.

---

## Preventive Takeaway

Always update **PVID before removing old VLAN membership** on the active management port of any L2 switch that lacks an out-of-band serial console. This operational sequence has been added to `docs/02-networking/switch-port-map.md`.