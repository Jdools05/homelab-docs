# Physical Cabling & Switch Port Map

Canonical reference for physical switch connections on the **TP-Link T1600G-28TS** (24× 1GbE RJ45 + 4× SFP).

> **Current focus:** **Main Server** is active. **compute-01** *(Server 2)* and **compute-02** *(Server 3)* (PXE boot / diskless RAM-disk `k3s` workers) remain cabled and configured on the switch, but are currently powered down (on-demand). **Server 4** is recorded here so every occupied switch port is accounted for, but it is not actively configured yet.

---

## 1. Switch Faceplate Diagram

Even ports sit on the **top row**; odd ports sit on the **bottom row**. Solid boxes indicate active focus; dashed boxes indicate recorded future servers.

![TP-Link T1600G-28TS Physical Switch Port Map](./switch-port-map.svg)

---

## 2. High-Level Physical Topology

```mermaid
flowchart TB
    ROUTER["Home Router<br/>(ISP / Home LAN DHCP)"]

    subgraph SW["TP-Link T1600G-28TS Managed Switch (192.168.x.4)"]
        P2["Port 2 · Uplink"]
        PID["Ports 1, 3, 5, 7 · iDRAC"]
        PM["Ports 10, 12, 14, 16 · LAG (VLANs 10–50)"]
        PS2["Ports 9, 11, 13 · LAG2 (VLANs 20, 30)"]
        PS2P["Port 15 · Standalone PXE (VLAN 50)"]
        PS3["Ports 18, 20, 22 · LAG3 (VLANs 20, 30)"]
        PS3P["Port 24 · Standalone PXE (VLAN 50)"]
        PS4["Ports 17, 19, 21, 23 · Bond (4× 1GbE)"]
    end

    MAIN["Main Server (Active)<br/>Proxmox VE 9.2 · 2× E5-2667 v3<br/>128 GB DDR4 · bond0 (LACP)"]
    SRV2["compute-01 (Server 2 — Powered down)<br/>2× E5-2697 v2 · 384 GB DDR3<br/>Alpine RAM-disk + NFS (VLAN 20)"]
    SRV3["compute-02 (Server 3 — Powered down)<br/>2× E5-2697 v2 · 330.6 GiB usable*<br/>Alpine RAM-disk + NFS (VLAN 20)"]
    SRV4["Server 4 (Recorded)<br/>Future capacity"]
    OOB["Server iDRAC Interfaces<br/>(1, 3, 5, 7 — mapping TBD)"]

    ROUTER --- P2
    PM --- MAIN
    PS2P --- SRV2
    PS2 --- SRV2
    PS3P --- SRV3
    PS3 --- SRV3
    PS4 -.- SRV4
    PID --- OOB
```

---

## 3. Port-by-Port Switch Table

Update this table whenever cables move, get color-coded, or VLANs are assigned.

| Switch Port | Row | Group / Device | Status | Mode / VLAN | Cable Label / Color | Notes |
|---|---|---|---|---|---|---|
| **1** | Bottom | iDRAC (server TBD) | Recorded | Untagged (default) | *(unlabeled)* | Out-of-band management |
| **2** | Top | **Home Router** | Active | Untagged (default) | *(unlabeled)* | Uplink to home router / WAN source for OPNsense |
| **3** | Bottom | iDRAC (server TBD) | Recorded | Untagged (default) | *(unlabeled)* | Out-of-band management |
| **4** | Top | — | Open | — | — | Available |
| **5** | Bottom | iDRAC (server TBD) | Recorded | Untagged (default) | *(unlabeled)* | Out-of-band management |
| **6** | Top | — | Open | — | — | Available |
| **7** | Bottom | iDRAC (server TBD) | Recorded | Untagged (default) | *(unlabeled)* | Out-of-band management |
| **8** | Top | — | Open | — | — | Available |
| **9** | Bottom | **Server 2** | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG2` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **10** | Top | **Main Server** | Active | Native + Trunk `10,20,30,50` active (`40` planned) | *(unlabeled)* | `LAG1` / `bond0` LACP member (`eno1`–`eno4`, exact port TBD) |
| **11** | Bottom | **Server 2** | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG2` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **12** | Top | **Main Server** | Active | Native + Trunk `10,20,30,50` active (`40` planned) | *(unlabeled)* | `LAG1` / `bond0` LACP member (`eno1`–`eno4`, exact port TBD) |
| **13** | Bottom | **Server 2** | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG2` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **14** | Top | **Main Server** | Active | Native + Trunk `10,20,30,50` active (`40` planned) | *(unlabeled)* | `LAG1` / `bond0` LACP member (`eno1`–`eno4`, exact port TBD) |
| **15** | Bottom | **Server 2** | Powered down | Access VLAN **`50`** (active, PVID `50`) | *(unlabeled)* | **Standalone PXE boot port** (`eth0`, `xx:xx:xx:xx:xx:e4`) |
| **16** | Top | **Main Server** | Active | Native + Trunk `10,20,30,50` active (`40` planned) | *(unlabeled)* | `LAG1` / `bond0` LACP member (`eno1`–`eno4`, exact port TBD) |
| **17** | Bottom | Server 4 | Recorded | TBD | *(unlabeled)* | 4× 1GbE bonded group (future) |
| **18** | Top | **compute-02** *(Server 3)* | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG3` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **19** | Bottom | Server 4 | Recorded | TBD | *(unlabeled)* | 4× 1GbE bonded group (future) |
| **20** | Top | **compute-02** *(Server 3)* | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG3` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **21** | Bottom | Server 4 | Recorded | TBD | *(unlabeled)* | 4× 1GbE bonded group (future) |
| **22** | Top | **compute-02** *(Server 3)* | Powered down | Trunk VLAN **`20,30`** active | *(unlabeled)* | `LAG3` 3× 1GbE Active LACP member (`eth1–eth3`) |
| **23** | Bottom | Server 4 | Recorded | TBD | *(unlabeled)* | 4× 1GbE bonded group (future) |
| **24** | Top | **compute-02** *(Server 3)* | Powered down | Access VLAN **`50`** (active, PVID `50`) | *(unlabeled)* | **Standalone PXE boot port** (`eth0`, `xx:xx:xx:xx:xx:5b`) |
| **25–28** | Right | — (SFP) | Open | — | — | 4× SFP uplink bays unused |

---

## 4. Server Bond Group Summary

| Server | Switch Ports | Link Config | Role / Notes | Focus |
|---|---|---|---|---|
| **Main Server** | `10, 12, 14, 16` | 4× 1GbE LACP (`LAG1` / `bond0` → `vmbr0`, trunk `10, 20, 30, 50` active; `40` planned) | Proxmox VE 9.2.11 host (OPNsense, k3s, Nextcloud, media, NAS, `storage-vm`, `netboot-xyz`) | Active |
| **compute-01** *(Server 2)* | `15` + `9, 11, 13` | Port `15` standalone (VLAN `50` PXE, active); `9, 11, 13` 3× 1GbE LACP (`LAG2`, VLANs `20, 30` active) | 2× E5-2697 v2 (24C/48T), 384 GB DDR3, Alpine 3.23.8 RAM-disk (`100.x.x.x`) + NFS + `k3s-agent` (`10.10.x.30`) | Powered down (on-demand) |
| **compute-02** *(Server 3)* | `24` + `18, 20, 22` | Port `24` standalone (VLAN `50` PXE, active); `18, 20, 22` 3× 1GbE LACP (`LAG3`, VLANs `20, 30` active) | 2× E5-2697 v2 (24C/48T), 384 GB DDR3 (`330.6 GiB` usable; `DIMM A1` warning), Alpine 3.23.8 RAM-disk (`100.x.x.x`) + NFS + `k3s-agent` (`10.10.x.31`) | Powered down (on-demand) |
| **Server 4** | `17, 19, 21, 23` | 4× 1GbE bonded group | Recorded for future use | Recorded |

---

## 5. PXE & VLAN Notes for Compute Nodes

- **Bond vs. PXE boot caveat:** BIOS/UEFI PXE boots over a **single NIC** before the OS configures LACP bonding. On the TP-Link T1600G-28TS, **Port `15`** (`compute-01` `eth0`, `xx:xx:xx:xx:xx:e4`) and **Port `24`** (`compute-02` `eth0`, `xx:xx:xx:xx:xx:5b`) stay standalone as untagged **VLAN `50` (`PVID 50`)** so each node pulls DHCP + PXE from `10.10.x.1` / `10.10.x.10` cleanly before bringing up its 3-port LACP bond (`LAG2`: `9, 11, 13`; `LAG3`: `18, 20, 22`).
- **DHCP isolation:** Port `2` connects straight to the home router (which serves DHCP on the untagged default VLAN). Putting `Server 2` (and `vmbr1` on Main Server) onto a dedicated 802.1Q VLAN keeps OPNsense/PXE DHCP cleanly separated from the home router.

---

## 6. How to Trace & Keep This Doc Up to Date

When you label cables or trace the exact iDRAC/NIC mapping:
1. **Blink a NIC port without unplugging:** `ethtool -p <iface> 15` (flashes the LED on both the server NIC and the matching switch port for 15 seconds).
2. **Check the switch MAC table:** In the TP-Link T1600G-28TS UI/CLI, match each server's iDRAC MAC address against ports `1, 3, 5, 7` to record which iDRAC belongs to which server.
3. **Update order:** Edit the tables in this file first, then adjust labels/colors in [`switch-port-map.svg`](./switch-port-map.svg) (plain SVG XML — readable in any editor and renders natively on GitHub in both light and dark themes).
