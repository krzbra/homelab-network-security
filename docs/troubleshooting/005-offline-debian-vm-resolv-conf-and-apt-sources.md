# RCA-005: Offline Debian 12 VM Missing APT Mirrors, Empty `/etc/resolv.conf`, and Misleading External Ping

* **Date:** 2026-12-04
* **Affected Host:** `docker-infra` (`10.10.10.10`, `VLAN 10` / `INFRA`)
* **Status:** Resolved & Documented for Future VM Deployments

---

## 1. Symptoms

After provisioning a fresh minimal Debian 12 VM (`docker-infra`) without network access during installation and configuring a static IP in `/etc/network/interfaces`:

1. `apt update` failed with `Temporary failure resolving 'deb.debian.org'`, and `/etc/apt/sources.list` contained no active online Debian mirrors.
2. Remote SSH connections timed out (`systemctl status ssh` reported `Unit ssh.service could not be found`).
3. Local pings to `10.10.10.1` (`gate`) and `10.10.10.11` (`dns-pihole`) succeeded, while `ping 1.1.1.1` timed out, creating the false impression of broken internet routing.

---

## 2. Root Causes

1. **Missing `resolvconf` on Offline Minimal Install:** In Debian 12 without `systemd-resolved`, the `dns-nameservers` directive inside `/etc/network/interfaces` is only processed if the `resolvconf` package is installed. When Debian is installed offline, `resolvconf` is omitted, leaving `/etc/resolv.conf` empty (`failure resolving`).
2. **Omitted Network Mirrors & `openssh-server`:** Skipping network configuration during the Debian netinst wizard leaves `/etc/apt/sources.list` without HTTP mirrors and skips installing `openssh-server`.
3. **Firewall-Blocked External ICMP (`FW-10`):** By design, `gate` enforces *Default Deny* from `infra` (`VLAN 10`) to `wan`, allowing only required service ports (`TCP/UDP 53, 853`, `TCP 80, 443`, `UDP 123` under `FW-10`). External ICMP echo requests (`ping 1.1.1.1`) are dropped by the firewall even when DNS and HTTP/HTTPS egress work properly.

---

## 3. Resolution & Standard Checklist for Future Offline VMs

1. **Verify L2/L3 gateway and populate `/etc/resolv.conf` directly:**
   ```bash
   cat <<'EOF' > /etc/resolv.conf
   search lab.example.com
   nameserver 10.10.10.11
   EOF

   ip route   # Confirm: default via 10.10.10.1 dev ens18
   ```
2. **Test internet & DNS egress using `getent` instead of `ping 1.1.1.1`:**
   ```bash
   getent hosts deb.debian.org
   ```
   *(Confirms both local Pi-hole/Unbound resolution and `UDP/TCP 53` egress through `FW-10`.)*
3. **Restore Debian 12 network repositories and install SSH + QEMU Guest Agent:**
   ```bash
   cat <<'EOF' > /etc/apt/sources.list
   deb [http://deb.debian.org/debian](http://deb.debian.org/debian) bookworm main contrib non-free-firmware
   deb [http://deb.debian.org/debian](http://deb.debian.org/debian) bookworm-updates main contrib non-free-firmware
   deb [http://security.debian.org/debian-security](http://security.debian.org/debian-security) bookworm-security main contrib non-free-firmware
   EOF

   apt update && apt install -y openssh-server qemu-guest-agent curl ca-certificates gnupg
   systemctl enable --now ssh
   ```
4. **Bootstrap SSH keys on fresh Debian 12:** Because fresh `openssh-server` defaults to `PermitRootLogin prohibit-password`, temporarily allow root password login (`/etc/ssh/sshd_config.d/00-temp.conf` with `PermitRootLogin yes`) to run `ssh-copy-id`, then remove `00-temp.conf` and enforce `/etc/ssh/sshd_config.d/01-hardening.conf`.