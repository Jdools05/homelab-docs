# Homelab Documentation

This repository documents the homelab infrastructure: a Proxmox VE host running OPNsense, Kubernetes (k3s), and several hosted services.

## Architecture Overview

```mermaid
flowchart TB
    ISP(["🌐 Internet / ISP<br/>WAN (DHCP)"])

    subgraph PVE["Proxmox VE Host — Intel Xeon E5-2667 v3 (dual, 16 cores) · 128 GB DDR4 · 30 TB LVM Thin Pool · 4× 1GbE bonded LACP → vmbr0"]
        OPN["OPNsense Firewall VM<br/>NAT · routing · firewall"]
        subgraph K3S["Kubernetes Cluster (k3s v1.34.5) — 3 nodes: 1 control + 2 workers · Traefik with MetalLB · Longhorn distributed block storage"]
            CTRL["k8s-control-1<br/>(control plane)"]
            WK1["k8s-worker-1"]
            WK2["k8s-worker-2"]
        end
        NC["Nextcloud VM<br/>(cloud)"]
    end

    LAN["Internal Network<br/>10.10.x.1/16 · pod networking · inter-VM communication"]

    ISP -->|WAN DHCP| OPN
    OPN -->|NAT · default deny inbound| LAN
    LAN --> CTRL & WK1 & WK2
```

```mermaid
flowchart LR
    MLB["MetalLB<br/>LoadBalancer IP"] --> TRF["Traefik v3.6<br/>Ingress Controller"]
    TRF --> JD["jdools.com<br/>Landing Page"]
    TRF --> MT["mock-trading.jdools.com<br/>React Native App (Web)"]
    TRF --> PP["power-playlist.jdools.com<br/>Spotify Integration"]
    TRF --> AOA["aoa-marching-cubes.jdools.com<br/>Three.js 3D Visualization"]
    TRF --> D404["*.jdools.com (catch-all)<br/>Dynamic 404 Handler"]
```

## Quick Reference

| Component | Technology | Status |
|-----------|------------|--------|
| Hypervisor | Proxmox VE 8.0 | Production |
| Kubernetes | k3s v1.34.5 | Production |
| Ingress Controller | Traefik v3.6 | Production |
| Load Balancer | MetalLB | Production |
| Storage | Longhorn v1.7 | Production |
| Monitoring | Prometheus Stack | Production |
| Firewall | OPNsense VM | Production |

## Services

| Service | Domain | Tech Stack | Description |
|---------|--------|------------|-------------|
| **Landing Page** | jdools.com | Static HTML/NGINX | Portfolio site with aurora UI |
| **Mock Trading** | mock-trading.jdools.com | React Native, Supabase, Finnhub API | Paper trading app with real-time quotes |
| **Power Playlist** | power-playlist.jdools.com | Node.js API + Next.js Web | Spotify playlist management |
| **AOA Marching Cubes** | aoa-marching-cubes.jdools.com | Three.js 3D Visualization | 3D surface visualization tool |

## Documentation Structure

- **[diagrams.md](./diagrams.md)** - Mermaid diagrams: full-stack overview, network topology, request path, storage, cluster, routing, backups, and per-service architecture
- **[infrastructure/](./infrastructure/)** - Hardware, networking, and Proxmox configuration
- **[kubernetes/](./kubernetes/)** - Kubernetes cluster architecture and manifests
- **[services/](./services/)** - Detailed service documentation
- **[websites/](./websites/)** - Website assets and deployment docs