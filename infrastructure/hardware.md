# Hardware Overview

## Proxmox Host Server

| Component | Specification |
|-----------|---------------|
| **CPU** | Intel Xeon E5-2667 v3 (Dual Socket, 16 cores total) |
| **RAM** | 128 GB DDR4 |
| **OS Disk** | ~111 GB (`/dev/sda`) — Proxmox OS + local storage |
| **Backup Disk** | 2.7 TB (`/dev/sdb`) — dedicated backup drive |
| **VM Storage** | 30 TB LVM Thin Pool (`/dev/sdc`) — hosts all VM disk images |
| **Network** | 4x Intel Ethernet NICs bonded via LACP → `vmbr0` bridge |

The host runs as a rack-mount server with A/B redundant PSUs and dedicated iDRAC for remote management.

## Network Switching

- **Switch**: TP-Link T1600G-28TS smart switch (24× 1GbE RJ45 + 4× SFP)
- See [cabling.md](./cabling.md) and [switch-port-map.svg](./switch-port-map.svg) for the full port-by-port map (uplink, iDRAC, and bonded server groups)
- All internal VMs get routed through OPNsense before going to WAN

## Secondary Servers

Currently the **Main Server** is active; **compute-01** *(Server 2)* and **compute-02** *(Server 3)* are cabled and configured as on-demand workers but currently powered down; **Server 4** is cabled and recorded for future capacity.

| Server | CPU | RAM | Storage | Network (Switch Ports) | Status |
|--------|-----|-----|---------|------------------------|--------|
| **compute-01** *(Server 2)* | 2× Intel Xeon E5-2697 v2 @ 2.70 GHz (24C / 48T) | 384 GB DDR3 @ 1333 MHz (24× 16 GB) | None (diskless PXE, Alpine 3.23.8 RAM-disk + VLAN `20` NFS) | `eth0` (`e4`, P`15`) VLAN `50` PXE · `eth1–eth3` (`e5–e7`, P`9,11,13`) 3× 1GbE LACP `LAG2` (VLANs `20, 30` active) · iDRAC USB ignored | Powered down (on-demand; `100.x.x.x`, `k3s` `10.10.x.30`, non-expiring) |
| **compute-02** *(Server 3)* | 2× Intel Xeon E5-2697 v2 @ 2.70 GHz (24C / 48T) | 384 GB DDR3 installed (`330.6 GiB` usable — `DIMM A1` training warning) | None (diskless PXE, Alpine 3.23.8 RAM-disk + VLAN `20` NFS) | `eth0` (`5b`, P`24`) VLAN `50` PXE · `eth1–eth3` (P`18,20,22`) 3× 1GbE LACP `LAG3` (VLANs `20, 30` active) · iDRAC USB ignored | Powered down (on-demand; `100.x.x.x`, `k3s` `10.10.x.31`, non-expiring) |
| **Server 4** | TBD | TBD | TBD | 4× 1GbE bond (`17, 19, 21, 23`) | Recorded (future) |

## Networking Hardware Summary

| Component | Specification |
|-----------|---------------|
| Host NICs | 4x Intel Ethernet (dual-port) |
| Bonding | LACP (802.3ad), 4-link aggregation |
| Switch | TP-Link T1600G-28TS managed switch |
| Firewall | OPNsense VM |
