# SSH Key Management & Daemon Hardening

* **Deployment Status:** Implemented (2026-12-06) — password authentication recorded as disabled across six active infrastructure nodes; explicit historical verification checklist covers four hosts, with remaining per-host test evidence pending. Inventory: (`gate`, `pve-t630`, `pve-minipc`, `docker-infra`, `dns-pihole`, `netbox`).
* **Related Docs:** [WireGuard Hub-and-Spoke VPN](../02-networking/wireguard-hub-and-spoke.md) | [Firewall Zones & ACL Matrix](../02-networking/firewall-zones-acl.md)

## Security Design

* **Per-Host & Per-Client Key Isolation:** No SSH private key is shared across multiple servers or copied between client devices. Compromising or losing a single client device requires revoking only its public key without affecting other workstations or servers.
* **Dual Independent Admin Channels:**
  1. **Local Workstation CLI (`admin-mac`):** Dedicated `Ed25519` keys generated locally in `~/.ssh/`, encrypted with passphrases stored in macOS Keychain, never uploaded to any cloud. Serves as an independent local CLI channel (and future Ansible control plane).
  2. **Cross-Device Terminal (`Termius` on Mac, iPhone, iPad):** Separate `Ed25519` keys generated natively inside Termius with 2FA-protected E2E vault sync for mobile and desktop administration over WireGuard.
* **Password Authentication Disabled:** All nodes reject password and keyboard-interactive logins, accepting only `Ed25519` public-key authentication.

---

## 1. Key Inventory Matrix

| Target Host | IP Address | SSH Daemon | Mac Local CLI Key (`~/.ssh/`) | Termius Vault Key | Authorized Keys Location |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`gate`** | `10.10.99.1` | Dropbear (OpenWrt) | `id_ed25519_gate` | `termius-gate` | `/etc/dropbear/authorized_keys` (via LuCI) |
| **`pve-t630`** | `10.10.99.10` | OpenSSH (Debian) | `id_ed25519_pve-t630` | `termius-pve-t630` | `/root/.ssh/authorized_keys` |
| **`pve-minipc`** | `10.10.99.11` | OpenSSH (Debian) | `id_ed25519_pve-minipc` | `termius-pve-minipc` | `/root/.ssh/authorized_keys` |
| **`docker-infra`** | `10.10.10.10` | OpenSSH (Debian VM) | `id_ed25519_docker-infra` | `termius-docker-infra` | `/root/.ssh/authorized_keys` |
| **`dns-pihole`** | `10.10.10.11` | OpenSSH (Debian LXC) | `id_ed25519_dns-pihole` | `termius-dns-pihole` | `/root/.ssh/authorized_keys` |
| **`netbox`** | `10.10.10.12` | OpenSSH (Debian VM) | `id_ed25519_netbox` | `termius-netbox` | `/root/.ssh/authorized_keys` |

---

## 2. Workstation `~/.ssh/config` Standard (`admin-mac`)

`IdentitiesOnly yes` is enforced globally so the SSH client presents only the exact key mapped to each host alias rather than cycling through all keys in the agent:

```sshconfig
Host oracle-vps
    HostName <VPS_PUBLIC_IP>
    User ubuntu
    IdentityFile ~/.ssh/ssh-key-oracle.key

Host gate
    HostName 10.10.99.1
    User root
    IdentityFile ~/.ssh/id_ed25519_gate

Host pve-t630
    HostName 10.10.99.10
    User root
    IdentityFile ~/.ssh/id_ed25519_pve-t630

Host pve-minipc
    HostName 10.10.99.11
    User root
    IdentityFile ~/.ssh/id_ed25519_pve-minipc

Host dns-pihole
    HostName 10.10.10.11
    User root
    IdentityFile ~/.ssh/id_ed25519_dns-pihole

Host docker-infra
    HostName 10.10.10.10
    User root
    IdentityFile ~/.ssh/id_ed25519_docker-infra

Host netbox
    HostName 10.10.10.12
    User root
    IdentityFile ~/.ssh/id_ed25519_netbox
    
Host *
    AddKeysToAgent yes
    UseKeychain yes
    IdentitiesOnly yes
```

---

## 3. Daemon Hardening Implementation

### Debian / Proxmox Hosts (`pve-t630`, `pve-minipc`, `dns-pihole`)

Because OpenSSH evaluates `Include /etc/ssh/sshd_config.d/*.conf` at the top of `/etc/ssh/sshd_config` (first-match-wins), drop-in file `/etc/ssh/sshd_config.d/01-hardening.conf` enforces key-only authentication globally:

```ini
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Validated with `sshd -t && systemctl restart ssh` and confirmed via `sshd -T`.

### OpenWrt Edge Router (`gate` — Dropbear)

* Public keys added via **LuCI → System → Administration → SSH-Keys** (OpenWrt Dropbear reads `/etc/dropbear/authorized_keys` rather than `/root/.ssh/authorized_keys`).
* Under **System → Administration → SSH Access**, both **Password authentication** and **Allow root logins with password** are disabled (`Interface` left as `unspecified` to permit key-based SSH from both `lan` and `vpn_admin`).

---

## 4. Verification Status

* [x] **Positive Key Tests:** Passwordless `Ed25519` authentication verified from both `admin-mac` CLI (`~/.ssh/config` aliases) and Termius (Mac & iOS over WireGuard) across four hosts in the original checklist (individual host names not recorded).
* [x] **Negative Password Tests:** Forced password attempts (`ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <host>`) immediately rejected with `Permission denied (publickey)` on four hosts in the original checklist (individual host names not recorded).