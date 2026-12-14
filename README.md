# Homelab Documentation

This repository documents the homelab infrastructure: a Proxmox VE host running OPNsense, Kubernetes (k3s), and several hosted services.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Homelab Network                          │
│                                                             │
│  ┌──────────────────┐        ┌──────────────────────────┐   │
│  │   Internet/ISP   │        │   Internal Networks      │   │
│  │                  │        │                          │   │
│  │   WAN (DHCP)     ├───────►│  OPNsense Firewall VM    │   │
│  │                  │        │  └─ NAT, routing, FW     │   │
│  └──────────────────┘        └──────────────────────────┘   │
│                              └──────────────────────────┘   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Proxmox VE Host                         │   │
│  │                                                      │   │
│  │  CPU: Intel Xeon E5-2667 v3 (Dual, 16 cores)         │   │
│  │  RAM: 128 GB DDR4                                    │   │
│  │  Storage: 30TB LVM Thin Pool                         │   │
│  │  Network: 4x 1GbE Bonded (LACP) → vmbr0 bridge       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐     │
│  │ OPNsense     │   │ k8s Ctrl-1   │   │ k8s Worker-1 │     │
│  │ (Firewall)   │   │ (Control)    │   │              │     │
│  └──────────────┘   └──────────────┘   └──────────────┘     │
│  ┌──────────────┐   ┌──────────────┐                        │
│  │ k8s Worker-2 │   │ Nextcloud    │                        │
│  │              │   │ (Cloud)      │                        │
│  └──────────────┘   └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│           Kubernetes Cluster (k3s v1.34.5)                  │
│                                                             │
│  Node Count: 3 (1 control + 2 workers)                      │
│  Ingress: Traefik with MetalLB                              │
│  Storage: Longhorn (distributed block storage)              │
│                                                             │
│  Services Exposed via Ingress:                              │
│  ├── jdools.com              → Landing Page                 │
│  ├── mock-trading.jdools.com → React Native App (Web)       │
│  ├── power-playlist.jdools.com → Spotify Integration        │
│  └── aoa-marching-cubes.jdools.com → Java 3D Visualization  │
└─────────────────────────────────────────────────────────────┘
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
