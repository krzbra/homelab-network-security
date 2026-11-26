# RCA-001: DNS Resolution Failure & Hanging HTTPS Connections on `gate` After VLAN Enablement

* **Date:** 2026-11-26
* **Affected Device:** `gate` (GL.iNet Brume 2 — OpenWrt / LuCI)
* **Phase:** Phase 2 — Edge Router Bring-Up
* **Status:** Resolved

---

## Symptoms

After configuring 802.1Q Bridge VLAN Filtering (`br-lan.99`) and Zone-Based Firewall rules (`FW-01` through `FW-13`) on `gate`:

1. **Stage 1 (DNS failure):** ICMP ping to public IPs (`8.8.8.8`) succeeded, but websites failed to open because domain names could not be resolved.
2. **Stage 2 (TCP/HTTPS stall):** After resolving DNS, domain lookups succeeded (~15 ms uncached via `10.10.99.1`), yet all browser HTTP/HTTPS page loads hung indefinitely.

---

## Root Causes

Two distinct issues occurred sequentially during initial network isolation:

1. **Blocked Home LAN DNS Server:** `gate` inherited the home LAN AdGuard DNS server address via WAN DHCP (`VLAN 199`). Because `VLAN 199` on the upstream Ubiquiti gateway and rule `FW-01` (RFC 1918 drop) intentionally isolate the lab from the home LAN, all DNS queries sent to the home resolver were blocked.
2. **Hardware Network Acceleration Conflict with Bridge VLAN Filtering:** GL.iNet's proprietary *Network Acceleration* (MediaTek hardware flow offloading) breaks forwarded TCP streams traversing software-filtered VLAN bridge subinterfaces (`br-lan.99`). Control-plane traffic (ICMP, local `dnsmasq` queries) bypassed hardware offloading and worked, while forwarded HTTPS connections stalled.

---

## Resolution

1. **Decoupled Lab DNS from Home LAN:**
   * In LuCI (**Network - Interfaces - wan - Advanced Settings**), unchecked *Use DNS servers advertised by peer* and configured temporary public resolvers (`1.1.1.1`, `9.9.9.9`) until internal AdGuard Home (`10.10.10.10`) is deployed in Phase 3.
   * Configured the admin workstation (`10.10.99.50`) to use `10.10.99.1` as its sole DNS server and disabled unused IPv6 services on `lan` (`VLAN 99`).
2. **Disabled Hardware Offloading:**
   * In the GL.iNet web UI (**Network - Network Acceleration**), switched *Network Acceleration* to **OFF**.
   * Confirmed in LuCI (**Network - Firewall - General Settings**) that both *Software flow offloading* and *Hardware flow offloading* remain unchecked.

---

## Verification

* `ping 8.8.8.8` — low latency, 0% packet loss.
* DNS lookups via `10.10.99.1` — resolve reliably with local caching enabled.
* HTTPS browsing — pages load immediately without hanging.
* Upstream home LAN isolation — confirmed intact (home LAN services remain unreachable from `VLAN 99`).