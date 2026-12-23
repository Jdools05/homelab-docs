# Network Architecture

## Topology

```mermaid
flowchart TB
    INTERNET(["🌐 Internet"]) --> ROUTER["Home Router"]
    ROUTER --> SWITCH["TP-Link T1600G-28TS<br/>smart switch"]
    SWITCH -->|"4 ports → bond0 (LACP)"| VMBR0["vmbr0 bridge<br/>Proxmox host"]

    subgraph OPN["OPNsense VM"]
        WAN["WAN — DHCP from home router<br/>(treats home LAN as WAN)"]
        LAN["LAN 10.10.x.1/16 (vmbr1)"]
        WAN -->|"NAT · default deny inbound"| LAN
    end

    VMBR0 <--> WAN
    LAN --> VMS["All VM containers<br/>pod networking · inter-VM communication"]
    VMBR0 --> MGMT["Management IP (untagged)"]
    VMBR0 --> TS0["tailscale0 — WireGuard remote access"]
```

The OPNsense VM sits between the ISP and the internal network, handling NAT, routing, and firewall rules. The Proxmox host connects via a 4-link LACP bond (`bond0`) that bridges into `vmbr0`. All traffic currently flows untagged on `vmbr0` to the switch uplink. For the physical port-by-port wiring on the TP-Link T1600G-28TS (including Server 2 and recorded future servers), see [cabling.md](./cabling.md).

## Proxmox Host Network

- **Bond**: `bond0` — 802.3ad LACP across 4 NICs (eno1–eno4)
- **Bridge**: `vmbr0` — management network, currently untagged only
- **Secondary bridge**: `vmbr1` — used by OPNsense VM for LAN interface
- **Tailscale**: `tailscale0` — WireGuard interface for remote access

## Firewall Configuration (OPNsense VM)

- **WAN**: DHCP from home router
- **LAN**: `10.10.x.1/16` on `vmbr1` bridge
- **NAT**: Masquerade for all internal subnets via WAN
- **Default policy**: Allow outbound, deny inbound (with explicit port forwards as needed)

## DNS

- **External**: Cloudflare domain records (A/CNAME records pointing to public IP)
- **Internal**: Kubernetes CoreDNS handles in-cluster service discovery (`<service>.<namespace>.svc.cluster.local`)