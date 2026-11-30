# Remote Access Architecture: WireGuard Hub-and-Spoke (Oracle Cloud VPS)

* **Deployment Status:** In Progress (2026-11-30) — Stages 1–3 Complete & Verified (Oracle VPS Hub <-> `gate` Spoke active with L3 routing into `VLAN 99`); Stage 4 (client endpoints: Mac, Phone, iPad) pending.

## Architectural Rationale

To manage the homelab from everyday devices without relying on the physical Rescue Port (`core-switch` Port 5) and without opening any inbound ports on the home router or `gate` WAN (`VLAN 199`), remote administration uses a self-hosted **WireGuard Hub-and-Spoke** topology anchored on an Oracle Cloud Free Tier Ubuntu VPS:

* **Zero Inbound Exposure at Home:** `gate` initiates an outbound encrypted tunnel to the VPS (`UDP 51820`) and maintains NAT state across dual-NAT (`VLAN 199` + upstream Ubiquiti) via `PersistentKeepalive = 25`.
* **Pure Layer 3 Routing (No NAT on VPN):** Masquerading is intentionally disabled on the `vpn_admin` zone. Because switches and hypervisors use `gate` (`10.10.99.1`) as their default gateway, return traffic routes natively back to `10.99.0.0/24`, preserving real client VPN IPs in firewall and future Wazuh logs.
* **Split-Tunneling for Clients:** Client devices route only `10.99.0.0/24` and `10.10.0.0/16` through the VPS; regular internet traffic stays on the client's local connection.
* **Overlay Separation:** Overlay subnet `10.99.0.0/24` was chosen specifically to avoid collision with the Oracle Cloud VCN subnet (`10.0.0.0/24`, host `10.0.0.5`), the homelab supernet (`10.10.0.0/16`), and home LAN subnets (`192.168.x.x`).

---

## 1. Overlay Addressing & Peer Matrix (`10.99.0.0/24`)

| Tunnel IP | Peer / Role | `AllowedIPs` on Hub (VPS) | Endpoint | Status |
| :--- | :--- | :--- | :--- | :--- |
| `10.99.0.1/24` | `oracle-wg-hub` (Oracle Free Tier Ubuntu VPS) | *Hub (ListenPort `51820/UDP`)* | Public IP (`:51820`) | **Active** |
| `10.99.0.2/24` | `gate` (GL.iNet Brume 2 — Homelab Spoke) | `10.99.0.2/32, 10.10.0.0/16` | `<VPS_PUBLIC_IP>:51820` | **Active** |
| `10.99.0.10/32` | `admin-mac` (Mac Workstation) | `10.99.0.10/32` | `<VPS_PUBLIC_IP>:51820` | Planned (Stage 4) |
| `10.99.0.11/32` | `admin-phone` (Mobile Admin) | `10.99.0.11/32` | `<VPS_PUBLIC_IP>:51820` | Planned (Stage 4) |
| `10.99.0.12/32` | `admin-ipad` (Tablet Admin) | `10.99.0.12/32` | `<VPS_PUBLIC_IP>:51820` | Planned (Stage 4) |

---

## 2. Oracle Cloud VPS Configuration (`oracle-wg-hub`)

### Cloud Firewall & OS Hardening

* **Oracle VCN Security List (Ingress):**
  * `UDP 51820` | Source CIDR: `0.0.0.0/0` | Source Port: `All` | **Stateless: No (Stateful)**
  * `TCP 22` (SSH key-based management)
* **Host Firewall (`iptables`):** Verified clean (`INPUT`, `FORWARD`, `OUTPUT` set to `ACCEPT`, no legacy Oracle `REJECT` rules); perimeter filtering delegated to Oracle Cloud Security List.
* **SSH Hardening:** Key-based authentication only; verified `PasswordAuthentication no` via `sshd -T` (`/etc/ssh/sshd_config.d/99-hardening.conf`).
* **Kernel Routing:** Enabled persistent IPv4 packet forwarding in `/etc/sysctl.d/99-wireguard.conf`:

```ini
net.ipv4.ip_forward = 1
```

* **Packages Installed:** `wireguard`, `qrencode`.

### Hub Configuration (`/etc/wireguard/wg0.conf` — Sanitized)

```ini
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = <VPS_PRIVATE_KEY>

# gate (GL.iNet Brume 2 - Homelab)
[Peer]
PublicKey = <GATE_PUBLIC_KEY>
AllowedIPs = 10.99.0.2/32, 10.10.0.0/16
```

Service enabled persistently via `systemctl enable --now wg-quick@wg0`.

---

## 3. Edge Router Configuration (`gate` — OpenWrt / LuCI)

* **Prerequisites:** Installed `luci-proto-wireguard` via `opkg` (with LuCI cache refresh and `rpcd`/`uhttpd` restart) to manage WireGuard natively in LuCI without conflicting with GL.iNet vendor scripts (see [RCA-004](../troubleshooting/004-wireguard-luci-plugin-and-oracle-port-typo.md)).
* **Interface `wg0`:**
  * **Protocol:** WireGuard VPN
  * **IP Address:** `10.99.0.2/24`
  * **Peer (`Oracle-VPS-Hub`):**
    * `Allowed IPs`: `10.99.0.0/24` (**Route Allowed IPs** enabled)
    * `Endpoint Host`: `<VPS_PUBLIC_IP>` | `Endpoint Port`: `51820`
    * `Persistent Keep Alive`: `25`
* **Firewall Zone (`vpn_admin`):** Bound to `wg0`, `Input: ACCEPT`, `Output: ACCEPT`, `Forward: REJECT`, **Masquerading: Disabled**, allowed forwarding destinations: `lan`, `infra`, `soc`, `ad_lab`.

---

## 4. Verification Status

* [x] **Stage 1 (VPS Prep):** Clean `iptables`, SSH password auth disabled, `net.ipv4.ip_forward = 1`, Stateful `UDP 51820` Ingress open in Oracle Security List.
* [x] **Stage 2 (Hub `wg0`):** `wg-quick@wg0` active and listening on `0.0.0.0:51820`.
* [x] **Stage 3 (`gate` Spoke & L3 Routing):** Active handshake confirmed across dual-NAT; ICMP pings from VPS (`10.99.0.1`) succeed (`0%` loss) to `10.99.0.2` (`gate wg0`), `10.10.99.1` (`gate MGMT`), `10.10.99.2` (`core-switch`), and `10.10.99.10` (`pve-t630`).
* [ ] **Stage 4 (Client Endpoints):** Generate keys and Split-Tunnel profiles for `admin-mac`, `admin-phone`, and `admin-ipad`; verify Web UI/SSH access and local internet bypass.