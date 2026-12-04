# Docker Infrastructure VM Provisioning (`docker-infra`)

* **Deployment Status:** Base OS Provisioned & Hardened (2026-12-04) — Docker Engine & Nginx Proxy Manager scheduled next.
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

## 3. Baseline Packages & Security Status

* [x] Official Debian 12 (`bookworm`, `bookworm-updates`, `bookworm-security`) repositories configured in `/etc/apt/sources.list`.
* [x] Core packages installed and enabled: `openssh-server`, `qemu-guest-agent`, `curl`, `ca-certificates`, `gnupg`.
* [x] Per-host `Ed25519` SSH keys deployed for `admin-mac` (`id_ed25519_docker-infra`) and `Termius` (`termius-docker-infra`), with password authentication disabled via `/etc/ssh/sshd_config.d/01-hardening.conf`.
* [ ] Install `docker-ce` + `docker-compose-plugin` and deploy Nginx Proxy Manager with Cloudflare DNS-01 wildcard SSL (`*.lab.example.com`).