# AD Lab Workstation: Dual-NIC L2 Bridged Isolation

## Architecture Goal
Integrate the Windows 11 virtualization host (`PC-workstation`) into the isolated Active Directory segment (`VLAN 30` / `10.10.30.0/24`) without exposing the host OS to lab traffic or disrupting daily home LAN usage (RDP, gaming).

## Physical & Logical Layout
- **NIC 1 (`Home-LAN`):** Connected to the home LAN router. Standard Windows TCP/IPv4 stack enabled. Handles host internet access, and local RDP management from the admin workstation.
- **NIC 2 (`Lab-VLAN30`):** Connected to a dedicated **Access (Untagged) port for VLAN 30** on the homelab switch. Operates strictly as a transparent Layer 2 bridge for VirtualBox/VMware guests — the Windows host holds **no IP address, default gateway, or DNS entry** in `10.10.30.0/24`.

## Windows Host NIC Binding Configuration (`Lab-VLAN30`)

| Adapter Component / Protocol | Status | Purpose / Reason |
| :--- | :--- | :--- |
| **VirtualBox NDIS6 Bridged Networking Driver** | Enabled | L2 bridge for VirtualBox AD lab VMs |
| **VMware Bridge Protocol** | Enabled | L2 bridge for VMware VMs (manually pinned in Virtual Network Editor; *Automatic* disabled) |
| **Npcap Packet Driver** | Enabled | Passive host-level packet capture (Wireshark) on `VLAN 30` without L3 exposure |
| **TCP/IPv4 & TCP/IPv6** | Disabled | Prevents host OS from acquiring DHCP lease or routing into `10.10.30.0/24` |
| **Client for Microsoft Networks / File & Printer Sharing** | Disabled | Eliminates SMB/NetBIOS surface on the lab interface |
| **LLDP / QoS / Link-Layer Topology Discovery** | Disabled | Removes unnecessary host L2/L3 chatter |
| **Realtek Lightweight Filter NDIS 6.40** | Disabled | Avoids vendor filter interference with bridged VM MACs / Promiscuous Mode |

## Hypervisor & Switch Considerations
- **VirtualBox:** AD lab VMs use `Bridged Adapter` explicitly bound to `Lab-VLAN30` with Promiscuous Mode set to `Allow All`. Non-AD courses use `NAT Network`, `Internal Network`, or explicit `Bridged` to `Home-LAN` (never running DHCP/AD services on `Home-LAN`).
- **Switch Layer 2:** The workstation's `VLAN 30` switch port sees only the virtual MAC addresses of running VMs (ensure Port Security MAC limits account for multiple concurrent guests).

## Verification
- `Get-NetIPAddress -AddressFamily IPv4` on Windows confirms zero IPv4 addresses or routes on `Lab-VLAN30`.
- Router ARP/DHCP tables for `10.10.30.0/24` display only bridged VM MAC addresses; the physical host NIC remains invisible at L3.