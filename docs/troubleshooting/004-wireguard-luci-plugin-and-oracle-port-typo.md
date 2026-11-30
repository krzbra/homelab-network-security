# RCA-004: Missing WireGuard LuCI Protocol on Brume 2 & Failed Handshake Due to Oracle Cloud Port Typo

* **Date:** 2026-11-30
* **Affected Devices:** `gate` (GL.iNet Brume 2 — OpenWrt), `oracle-wg-hub` (Oracle Cloud Free Tier Ubuntu VPS)
* **Phase:** Phase 2.5 — WireGuard Hub-and-Spoke Remote Access
* **Status:** Resolved

---

## Issue 1: WireGuard Protocol Missing in LuCI & Public Key Not Displayed During Generation

### Symptoms

1. When creating `wg0` under **Network - Interfaces - Add new interface** in LuCI on `gate`, **WireGuard VPN** was absent from the protocol dropdown.
2. After enabling the protocol, clicking **Generate new key pair** in LuCI populated only the **Private Key** field without displaying the corresponding **Public Key**.

### Root Cause

1. GL.iNet firmware ships kernel WireGuard support (`kmod-wireguard` / `wireguard-tools`) for its vendor UI, but omits the OpenWrt LuCI protocol plugin (`luci-proto-wireguard`).
2. This LuCI version stores only the private key in UCI configuration and derives the public key dynamically once the interface is initialized.

### Resolution

1. Installed the native LuCI plugin via SSH and cleared LuCI caches to expose the protocol immediately without rebooting:

```bash
opkg update && opkg install luci-proto-wireguard
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache/
/etc/init.d/rpcd restart && /etc/init.d/uhttpd restart
```

2. Saved `wg0` with the generated private key and retrieved the derived public key via `wg show wg0 public-key` (also visible under **Status - WireGuard**).

---

## Issue 2: No WireGuard Handshake Between `gate` and Oracle VPS

### Symptom

After configuring `wg0` on both `oracle-wg-hub` and `gate` and confirming identical public keys on both sides, `sudo wg show` on the VPS showed no `latest handshake` and no traffic counters, and tunnel pings (`10.99.0.1` <-> `10.99.0.2`) failed.

### Root Cause (Two-Stage Fault)

1. **Missing Peer Endpoint on `gate`:** Initial inspection with `wg show` on `gate` showed `allowed ips: 10.99.0.0/24` and `persistent keepalive: every 25 seconds`, but no `endpoint:` line — preventing `gate` from transmitting handshake initiation packets.
2. **Ingress Port Typo in Oracle Cloud Security List:** After restoring `Endpoint Host` and `Endpoint Port` (`51820`) on `gate` and confirming outbound internet reachability (`ping 1.1.1.1`), handshake packets were silently dropped at the Oracle Cloud perimeter because the VCN Security List Ingress rule had a transposed destination port: **`51280`** instead of **`51820`**.

### Resolution

1. Corrected `Endpoint Host` (public VPS IP only) and `Endpoint Port` (`51820`) on `gate` and reloaded `wg0`.
2. Corrected the Oracle Cloud Security List Stateful Ingress rule from `UDP 51280` to **`UDP 51820`** (`Source CIDR: 0.0.0.0/0`, `Source Port: All`).

### Verification

* `sudo wg show` on `oracle-wg-hub` confirmed active `latest handshake` and bidirectional traffic counters.
* End-to-end Layer 3 routing without NAT verified via ICMP from VPS (`10.99.0.1`) to `10.99.0.2` (`gate wg0`), `10.10.99.1` (`gate MGMT`), `10.10.99.2` (`core-switch`), and `10.10.99.10` (`pve-t630`) — `0%` packet loss across all targets.