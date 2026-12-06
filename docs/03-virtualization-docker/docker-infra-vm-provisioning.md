# Docker Infrastructure VM Provisioning (`docker-infra`)

* **Deployment Status:** Complete & Verified (2026-12-06) — Docker Engine, Nginx Proxy Manager, and Cloudflare DNS-01 wildcard TLS (`*.lab.example.com`) active; insecure port `81` closed on host interface.
* **Related Docs:** [IPAM & VLAN Architecture](../02-networking/ipam-and-vlans.md) | [SSH Key Management & Hardening](../05-cybersecurity/ssh-key-hardening.md) | [RCA-005: Offline Debian VM DNS & APT](../troubleshooting/005-offline-debian-vm-resolv-conf-and-apt-sources.md)

## Role & Architecture

`docker-infra` (`10.10.10.10`) serves as the dedicated container host inside `VLAN 10` (`INFRA`), isolated from the DNS plane (`dns-pihole` on `10.10.10.11`) so container updates or reverse proxy reloads never interrupt name resolution across the lab.

---

## 1. Proxmox VE Virtual Machine Specification

| Parameter | Value |
| :--- | :--- |
| **Proxmox Host** | `pve-t630` (`10.10.99.10`) |
| **VM ID / Name** | `VM 100` — `docker-infra` |
| **Operating System** | Debian 12 (Bookworm) minimal (CLI only) |
| **CPU** | `2 vCPU` (Type: `host`) |
| **Memory** | `2048 MiB` (2 GiB RAM) |
| **Storage** | `32 GiB` VirtIO SCSI (`Discard` enabled) |
| **Network Interface** | `ens18` bridged to `vmbr1`, **VLAN Tag `10`** (`INFRA`), VirtIO |
| **IPv4 / Gateway** | `10.10.10.10/24` — Gateway `10.10.10.1` (`gate`) |
| **DNS / Search Domain** | `10.10.10.11` (`dns-pihole`) / `lab.example.com` |
| **Guest Integration & Boot** | `QEMU Guest Agent`: Enabled, `Start at boot`: Yes |

---

## 2. Network & Resolver Baseline

Because the VM was installed offline without the `resolvconf` package, static DNS resolution is explicitly pinned in `/etc/resolv.conf` alongside `/etc/network/interfaces`:

* **`/etc/network/interfaces` (`ens18`):**
  ```ini
  allow-hotplug ens18
  iface ens18 inet static
      address 10.10.10.10/24
      gateway 10.10.10.1
      dns-nameservers 10.10.10.11
      dns-search lab.example.com
  ```
* **`/etc/resolv.conf`:**
  ```ini
  search lab.example.com
  nameserver 10.10.10.11
  ```
* **`/etc/hosts`:**
  ```text
  127.0.0.1 localhost
  10.10.10.10 docker-infra.lab.example.com docker-infra
  ```

---

## 3. Docker Engine & Nginx Proxy Manager Deployment

* **Container Runtime:** Official Docker Engine (`docker-ce`) + Docker Compose v2 (`docker-compose-plugin`).
* **Stack Directory:** `/opt/stacks/npm/` (`compose.yaml`, bind mounts `./data:/data` and `./letsencrypt:/etc/letsencrypt`).
* **TLS Automation (Cloudflare DNS-01):** Scoped API token (`npm-homelab-kblab`, restricted exclusively to `Zone:DNS:Edit` on `example.com`) issues and auto-renews wildcard certificate `*.lab.example.com` + `lab.example.com` via Let's Encrypt without exposing any lab ports to the internet.
* **Admin Interface Hardening:** Initial bootstrap port `81:81` was removed from `compose.yaml` once `https://npm.lab.example.com` (proxied internally to `127.0.0.1:81`) was verified. Only ports `80/tcp` and `443/tcp` remain bound on `10.10.10.10`.

| Proxy Domain | Target Upstream | TLS / Enforcement |
| :--- | :--- | :--- |
| `https://npm.lab.example.com` | `http://127.0.0.1:81` | `*.lab.example.com`, Force SSL, HTTP/2, Websockets |
| `https://netbox.lab.example.com` | `http://10.10.10.12:8000` | `*.lab.example.com`, Force SSL, HTTP/2, Websockets |

## 4. Verification & Security Checklist

* [x] Official Debian 12 repositories configured and `openssh-server` + `qemu-guest-agent` enabled.
* [x] Per-host `Ed25519` SSH keys deployed (`id_ed25519_docker-infra`, `termius-docker-infra`); password auth disabled.
* [x] Docker Engine + Compose v2 running (`nginx-proxy-manager` container `Up`).
* [x] Wildcard TLS `*.lab.example.com` issued via Cloudflare API and verified on `https://npm.lab.example.com`.
* [x] Host port `81` closed (`ss -tlnp | grep :81` returns empty).