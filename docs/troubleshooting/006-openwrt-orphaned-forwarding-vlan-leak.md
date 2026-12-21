# RCA: Inter-VLAN Isolation Bypass via Orphaned OpenWrt `forwarding` Rules

**Date:** 2026-12-21  
**Severity:** High (Security / Network Segmentation)  
**Affected Component:** OpenWrt (`fw4` / nftables) — `/etc/config/firewall` (`ad_lab` → `lan` / MGMT)

## Symptom
During isolation testing from a VM bridged into `VLAN 30` (`ad_lab`, `10.10.30.0/24`):
- ICMP to the management gateway (`10.10.99.1`) was **blocked** as expected.
- ICMP and HTTP/HTTPS access to downstream management hosts (`10.10.99.2`–`10.10.99.4`, managed switch web UIs) **succeeded**, bypassing explicit drop rule `FW-03` (`ad_lab` → `lan` `DROP`).

## Root Cause
Inspection of `/etc/config/firewall` revealed four orphaned `config forwarding` sections without an `option src` parameter (leftover artifacts from an earlier VPN zone rename before `vpn_admin` was created):

```uci
config forwarding
	option dest 'ad_lab'

config forwarding
	option dest 'infra'

config forwarding
	option dest 'lan'

config forwarding
	option dest 'soc'
```

In OpenWrt (`fw4`), omitting `option src` acts as a **wildcard (`*`)**, allowing forwarding from *any* zone into the listed destination zones. Because wildcard forwardings are evaluated in the main `forward` chain **before** packets jump into per-zone chains (`forward_ad_lab`), traffic to `10.10.99.2`–`4` hit `ACCEPT` before `FW-03` was ever evaluated.

Traffic to `10.10.99.1` remained blocked only because gateway-bound traffic hits the **`INPUT`** chain (enforced by `ad_lab` zone `option input 'REJECT'`), masking the `FORWARD` chain leak until downstream hosts were tested.

## Resolution
1. Removed the four orphaned `config forwarding` blocks from `/etc/config/firewall`, keeping only explicit `option src 'vpn_admin'` forwardings.
2. Applied two additional hardening fixes found during the audit:
   - **`FW-01` (RFC1918 WAN Egress Block):** Corrected subnet mask typo from `172.16.0.0/16` to `172.16.0.0/12`.
   - **`FW-05` (`ad_lab` → `infra` TCP/443):** Restricted destination from the entire `infra` zone to `10.10.10.10` (`list dest_ip '10.10.10.10'`).
3. Reloaded the firewall (`/etc/init.d/firewall restart`).

## Verification
- Confirmed via `nft list chain inet fw4 forward` that unconditional jumps to `accept_to_lan/infra/soc/ad_lab` were removed.
- Re-tested from `VLAN 30` VM: ICMP and web UI access to `10.10.99.2`–`4` now time out, while gateway ping (`10.10.30.1`), allowed exceptions, and WAN egress (`80/443/123`) remain functional.

## Lessons Learned
- Always verify inter-VLAN isolation against **both** the gateway IP (`INPUT` chain) and downstream hosts (`FORWARD` chain).
- Audit `/etc/config/firewall` for orphaned `config forwarding` stanzas whenever renaming or deleting firewall zones in LuCI/UCI.