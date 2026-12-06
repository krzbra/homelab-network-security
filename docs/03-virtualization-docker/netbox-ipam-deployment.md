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
* Exposed exclusively via Nginx Proxy Manager (`https://netbox.lab.example.com` -> `http://10.10.10.12:8000`) using the `*.lab.example.com` wildcard certificate; no direct Pi-hole `A` override added so wildcard routing sends traffic through NPM.

### Operational Note (First-Boot Migration)
On low-power CPUs (HP T630), initial PostgreSQL schema migrations can exceed the initial `depends_on` startup timeout, leaving `netbox-worker` in the `Created` state after `netbox` finishes migrating. Running `docker compose up -d` once `netbox` reaches `Up (healthy)` starts the worker cleanly (`5/5` services healthy).

---

## 3. Initial REST API Seeding (Source of Truth)

* **API Verification:** Verified `Bearer` (v2 token) authentication against `/api/status/` (`rq-workers-running: 1`).
* **Seeded Objects:** Created `Site` (`Homelab`), 4 VLANs (`10 INFRA`, `20 SOC`, `30 LAB`, `99 MGMT`), and corresponding IPv4 prefixes (`10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24`, `10.10.99.0/24`) scoped to `Homelab` and linked to their VLANs.