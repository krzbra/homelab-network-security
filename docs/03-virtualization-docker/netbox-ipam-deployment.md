# NetBox IPAM / DCIM Deployment (`netbox`)

* **Deployment Status:** Complete & Verified (2026-12-06) — All 5 containers healthy, exposed via NPM at `https://netbox.lab.example.com`, REST API verified and seeded with initial Site, VLANs, and Prefixes.
* **Related Docs:** [IPAM & VLAN Architecture](../02-networking/ipam-and-vlans.md) | [Docker Infrastructure VM (NPM)](./docker-infra-vm-provisioning.md) | [SSH Key Hardening](../05-cybersecurity/ssh-key-hardening.md)

## Role & Architecture Decision

NetBox (`10.10.10.12`) serves as the lab's **Network Source of Truth** (IPAM, VLAN registry, device inventory, and REST API automation target). It is deployed on a dedicated VM rather than co-located on `docker-infra` (`10.10.10.10`) to isolate its database stack (PostgreSQL + Valkey) from the reverse proxy plane and allow independent Proxmox snapshots prior to schema migrations.

---

## 1. Proxmox VE Virtual Machine Specification

| Parameter | Value |
| :--- | :--- |
| **Proxmox Host** | `pve-t630` (`10.10.99.10`) |
| **VM ID / Name** | `VM 102` — `netbox` |
| **Operating System** | Debian 12 (Bookworm) minimal (CLI only) |
| **CPU** | `2 vCPU` (Type: `host`) |
| **Memory** | `4096 MiB` (4 GiB RAM) |
| **Storage** | `64 GiB` VirtIO SCSI (`Discard` enabled) |
| **Network Interface** | `vmbr1`, **VLAN Tag `10`** (`INFRA`), VirtIO |
| **IPv4 / Gateway / DNS** | `10.10.10.12/24` / `10.10.10.1` / `10.10.10.11` |
| **Guest Integration & Boot** | `QEMU Guest Agent`: Enabled, `Start at boot`: Yes |

---

## 2. Container Stack (`netbox-docker`)

Deployed from the official `netbox-community/netbox-docker` (`release` branch) in `/opt/stacks/netbox` using Docker Engine + Compose v2:

| Service | Image | Role |
| :--- | :--- | :--- |
| `netbox` | `netboxcommunity/netbox:v4.7-5.1.2` | Web UI & REST API (bound to `8000:8080` via `docker-compose.override.yml`) |
| `netbox-worker` | `netboxcommunity/netbox:v4.7-5.1.2` | Background RQ job worker (webhooks, scripts, reports) |
| `postgres` | `postgres:18-alpine` | Primary relational database |
| `redis` | `valkey/valkey:9.1-alpine` | Task queue broker |
| `redis-cache` | `valkey/valkey:9.1-alpine` | Application caching layer |

### Security & Reverse Proxy Integration
* Default `DB_PASSWORD`, `POSTGRES_PASSWORD`, and `SECRET_KEY` in `env/netbox.env` and `env/postgres.env` replaced with cryptographically random values generated via `openssl rand -hex`.
* Per-host `Ed25519` SSH keys deployed (`id_ed25519_netbox`, `termius-netbox`) with password authentication disabled via `/etc/ssh/sshd_config.d/01-hardening.conf`.
* Published through Nginx Proxy Manager (`https://netbox.lab.example.com` -> `http://10.10.10.12:8000`) using the `*.lab.example.com` wildcard certificate; no direct Pi-hole `A` override added so wildcard routing sends traffic through NPM. The saved Compose override also publishes backend port 8000 on the VM; exclusive proxy access is not established by that mapping alone and requires host/network access-control verification.

### Operational Note (First-Boot Migration)
On low-power CPUs (HP T630), initial PostgreSQL schema migrations can exceed the initial `depends_on` startup timeout, leaving `netbox-worker` in the `Created` state after `netbox` finishes migrating. Running `docker compose up -d` once `netbox` reaches `Up (healthy)` starts the worker cleanly (`5/5` services healthy).

### Power-Loss Recovery (`restart: unless-stopped`)
Because the upstream `netbox-docker` `docker-compose.yml` omits a restart policy by default, all five services (`netbox`, `netbox-worker`, `postgres`, `redis`, `redis-cache`) are explicitly configured with `restart: unless-stopped` in `/opt/stacks/netbox/docker-compose.override.yml`. This guarantees automatic stack recovery after VM reboots or power outages while respecting manual `docker compose stop` operations.

---

## 3. REST API Seeding (Full L1–L3 Source of Truth)

Populated programmatically from the admin workstation via NetBox REST API v2 (`Authorization: Bearer <token>`, `curl` + `jq` bulk requests) on **2026-12-07** to maintain strict 1:1 parity with `docs/02-networking/`:

* **IPAM & VLANs:** `Site` (`Homelab`), 6 VLANs (`10 INFRA`, `20 SOC`, `30 AD-LAB`, `99 MGMT`, `199 WAN-TRANSIT`, `666 BLACKHOLE`), 7 IPv4 prefixes (nested under `10.10.0.0/16` container), 2 IP Ranges (`10.10.30.100-200/24` active DHCP with `mark_utilized: true`; `10.10.10.13-19/24` reserved), and 23 static/reserved IP addresses with `Primary IPv4` bindings.
* **DCIM & Virtualization:** 6 Device Roles, 5 Manufacturers, 6 Device Types, 7 physical Devices (`gate`, `core-switch`, `access-switch-1`, `access-switch-2`, `pve-t630`, `pve-minipc`, plus `rpi5` as `planned`), 2 standalone `Proxmox VE` Clusters, and 5 Virtual Machines / LXC containers (`docker-infra`, `dns-pihole`, `netbox` active; `wazuh`, `zabbix` planned).
* **Physical Layer & Cabling:** 40 DCIM interfaces (including 802.1Q `parent` subinterfaces on `gate:lan`, Linux `nic0`/`nic1` bridged to `vmbr0`/`vmbr1`, pruned trunks, and administratively disabled `VLAN 666` blackhole ports), 5 VM interfaces, and 8 physical cable connections (`7 connected`, `1 planned` to `rpi5`).