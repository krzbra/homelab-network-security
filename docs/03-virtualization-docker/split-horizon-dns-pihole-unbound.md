# Split-Horizon DNS Architecture: Pi-hole v6 + Unbound (LXC)

* **Deployment Status:** Complete & Verified (2026-12-02) — Deployed on dedicated unprivileged LXC `dns-pihole` (`10.10.10.11`) on `pve-t630` (`VLAN 10`).
* **Related Docs:** [IPAM & VLAN Architecture](../02-networking/ipam-and-vlans.md) | [Firewall Zones & ACL Matrix](../02-networking/firewall-zones-acl.md)

## Architectural Rationale

Rather than co-locating DNS on the Docker host (`10.10.10.10`), internal DNS resolution is isolated on its own IP address (`10.10.10.11`) inside a lightweight unprivileged Debian LXC container (`CT 101`, `onboot=1`):

* **Fault Isolation:** Maintenance, kernel updates, or Docker Compose restarts on `docker-infra` (`10.10.10.10`) do not interrupt name resolution across the homelab or VPN clients.
* **Zero Port Contention:** `dns-pihole` owns port `53` (DNS) and port `80` (Pi-hole v6 Web UI) cleanly, leaving ports `80` and `443` on `10.10.10.10` exclusively for Nginx Proxy Manager.
* **Recursive DNSSEC Resolution (Unbound):** Pi-hole forwards non-local queries to a local **Unbound** instance (`127.0.0.1:5335`), which resolves domains directly from root nameservers with strict DNSSEC validation — eliminating reliance on third-party public DNS providers.
* **Split-Horizon Privacy (`example.com`):** Internal hostnames under `mgmt.example.com` and `lab.example.com` resolve locally without ever leaking internal queries upstream, while matching the public domain used for Cloudflare DNS-01 wildcard TLS certificates.

---

## 1. LXC Container Specification (`dns-pihole`)

| Parameter | Value |
| :--- | :--- |
| **Proxmox Host** | `pve-t630` (`10.10.99.10`) |
| **Container ID / Hostname** | `CT 101` — `dns-pihole.lab.example.com` (Unprivileged Debian LXC) |
| **Startup Policy** | `onboot: 1` (automatic boot with `pve-t630`) |
| **Resources** | `1–2 vCPU`, `512 MiB RAM`, `512 MiB Swap`, `8 GiB` rootfs |
| **Network Interface** | `eth0` bridged to `vmbr1`, **VLAN Tag `10`** (`INFRA`) |
| **IPv4 / Gateway** | `10.10.10.11/24` — Gateway `10.10.10.1` (`gate`) |
| **Container Upstream DNS** | `1.1.1.1` (host-level `/etc/resolv.conf` so OS `apt` updates work even if `pihole-FTL` is stopped) |

---

## 2. Recursive Resolver Configuration (`Unbound` on `127.0.0.1:5335`)

Configured in `/etc/unbound/unbound.conf.d/pi-hole.conf`:

```ini
server:
    verbosity: 0
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes
    do-ip6: no
    prefer-ip6: no

    harden-glue: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: no
    edns-buffer-size: 1232
    prefetch: yes
    num-threads: 1
    so-rcvbuf: 1m

    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10
```

* `unbound-resolvconf.service` is disabled so Unbound does not overwrite the container's `/etc/resolv.conf`.
* DNSSEC validation verified via `dig fail01.dnssec.works @127.0.0.1 -p 5335` (`SERVFAIL`) and `dig dnssec.works @127.0.0.1 -p 5335` (`NOERROR`).

---

## 3. Pi-hole v6 Configuration (`/etc/pihole/pihole.toml`)

Applied via `pihole-FTL --config`:

* **Upstream & Listening Mode:**
  * `dns.upstreams = ["127.0.0.1#5335"]`
  * `dns.listeningMode = "ALL"` (required to accept queries routed across `VLAN 20`, `VLAN 30`, `VLAN 99`, and `vpn_admin` `10.99.0.0/24`)
* **Unprivileged LXC NTP Adjustment:**
  * `ntp.sync.active = false` and `ntp.ipv4.active = false` — unprivileged LXC containers share the host kernel (`pve-t630`) and lack `CAP_SYS_TIME` to adjust the system clock; time synchronization is handled at the hypervisor level (`FW-13`).
* **Split-Horizon Zone & Wildcard (`misc.dnsmasq_lines`):**
  * `local=/example.com/` — marks the entire `example.com` domain tree as strictly local; non-existent internal hostnames immediately return authoritative `NXDOMAIN` instead of leaking queries to Unbound/internet.
  * `address=/.lab.example.com/10.10.10.10` — wildcard record routing all web application subdomains (`*.lab.example.com`) to Nginx Proxy Manager (`10.10.10.10`), while explicit host records (`dns-pihole.lab.example.com`, `rpi5.lab.example.com`) retain higher precedence.

### Static Local DNS Records (`dns.hosts`)

| FQDN | IPv4 Address | Zone / Role |
| :--- | :--- | :--- |
| `gate.mgmt.example.com` | `10.10.99.1` | Edge router & VLAN gateway (`VLAN 99`) |
| `core-switch.mgmt.example.com` | `10.10.99.2` | Core managed switch (`VLAN 99`) |
| `access-switch-1.mgmt.example.com` | `10.10.99.3` | Access switch #1 (`VLAN 99`) |
| `access-switch-2.mgmt.example.com` | `10.10.99.4` | Access switch #2 (`VLAN 99`) |
| `pve-t630.mgmt.example.com` | `10.10.99.10` | Primary Proxmox VE node (`VLAN 99`) |
| `pve-minipc.mgmt.example.com` | `10.10.99.11` | SOC Proxmox VE node (`VLAN 99`) |
| `admin-mac.mgmt.example.com` | `10.10.99.50` | Admin workstation rescue port IP (`VLAN 99`) |
| `docker-infra.lab.example.com` | `10.10.10.10` | Docker host & Nginx Proxy Manager (`VLAN 10`) |
| `dns-pihole.lab.example.com` | `10.10.10.11` | Primary DNS — Pi-hole v6 + Unbound (`VLAN 10`) |
| `rpi5.lab.example.com` | `10.10.10.20` | Auxiliary infrastructure / future secondary DNS (`VLAN 10`) |
| `wazuh.lab.example.com` | `10.10.20.10` | Wazuh SIEM / XDR (`VLAN 20`) |
| `zabbix.lab.example.com` | `10.10.20.11` | Zabbix monitoring server (`VLAN 20`) |

---

## 4. Client DNS Propagation

* **WireGuard Remote Clients (`admin-mac`, `admin-phone`, `admin-ipad`):** Configured `DNS = 10.10.10.11` in `[Interface]` so all DNS lookups resolve through Pi-hole + Unbound while the VPN tunnel is active and revert automatically when disconnected.
* **`VLAN 30` (`AD-LAB` DHCP):** Configured DHCP Option `6,10.10.10.11` on `gate` (`ad_lab` interface).
* **Hypervisors (`pve-t630`, `pve-minipc`):** Retain `1.1.1.1` until secondary DNS (`10.10.10.20`) is deployed to ensure uninterrupted OS updates during `CT 101` maintenance.