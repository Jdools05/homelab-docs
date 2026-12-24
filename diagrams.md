# Homelab Diagrams

Mermaid diagrams documenting the full homelab stack: physical network, Proxmox virtualization, Kubernetes cluster, ingress routing, storage, monitoring, backups, and each hosted service.

## Contents

1. [Full-Stack Overview](#1-full-stack-overview)
2. [Network Topology](#2-network-topology)
3. [External Request Path](#3-external-request-path)
4. [DNS Resolution](#4-dns-resolution)
5. [Proxmox Storage Layout](#5-proxmox-storage-layout)
6. [k3s Cluster Topology](#6-k3s-cluster-topology)
7. [Namespace Map](#7-namespace-map)
8. [Ingress Routing](#8-ingress-routing)
9. [Longhorn Storage Flow](#9-longhorn-storage-flow)
10. [Monitoring Stack](#10-monitoring-stack)
11. [Backup & Restore](#11-backup--restore)
12. [Service: Landing Page](#12-service-landing-page)
13. [Service: Mock Trading](#13-service-mock-trading)
14. [Service: Power Playlist](#14-service-power-playlist)
15. [Service: AOA Marching Cubes & Dynamic 404](#15-service-aoa-marching-cubes--dynamic-404)

> **Note on IPs:** All internal host IPs are masked with `x` placeholders (`10.10.x.x`), matching the convention used in the prose docs. Pod (`10.42.0.0/16`) and Service (`10.43.0.0/16`) CIDRs are k3s defaults and shown as-is.

---

## 1. Full-Stack Overview

The complete stack from the internet down to application pods.

```mermaid
flowchart TB
    subgraph EXT["☁️ External"]
        USERS["Users / Browsers / Mobile Apps"]
        CF["Cloudflare<br/>(DNS + TLS termination via Tunnel)"]
        ISP["ISP / Home Router"]
        TSVPN["Tailscale VPN<br/>(WireGuard)"]
    end

    subgraph HOMELAB["🏠 Homelab"]
        SW["TP-Link T1600G-28TS<br/>managed switch"]

        subgraph PVEHOST["Proxmox VE 8.0 Host<br/>Xeon E5-2667 v3 ×2 (16 cores) · 128 GB DDR4 · iDRAC"]
            BOND["bond0<br/>LACP 802.3ad · 4× Intel NIC"]
            VMBR0["vmbr0<br/>management bridge (untagged)"]
            VMBR1["vmbr1<br/>OPNsense LAN bridge"]
            TS0["tailscale0<br/>WireGuard interface"]

            subgraph GUESTS["Guest VMs"]
                OPN["OPNsense Firewall VM<br/>NAT · routing · firewall"]
                CTRL["k8s-control-1<br/>16 GB · control plane"]
                WK1["k8s-worker-1<br/>32 GB · worker"]
                WK2["k8s-worker-2<br/>32 GB · worker"]
                NC["Nextcloud VM<br/>(listed in README overview)"]
                PPDB["Power Playlist DB VM<br/>PostgreSQL (outside k3s)"]
            end
        end

        subgraph CLUSTER["k3s v1.34.5 Cluster (Ubuntu 24.04)"]
            TRAFIK["Traefik v3.6<br/>ingress controller"]
            METAL["MetalLB<br/>L2 load balancer · 10.10.x.100"]
            LONG["Longhorn v1.7<br/>2× replicated block storage"]
            PROM["Prometheus + Grafana<br/>monitoring"]
            TSOP["Tailscale operator<br/>tailnet access"]
            APPS["Application pods<br/>(default namespace)"]
        end
    end

    USERS --> CF --> ISP --> SW
    USERS -.-> TSVPN -.-> TS0
    SW --> BOND --> VMBR0
    VMBR0 --> OPN
    OPN --> VMBR1
    VMBR1 --> GUESTS
    CTRL --- TRAFIK
    CTRL --- METAL
    WK1 --- LONG
    WK2 --- LONG
    APPS --> LONG
    PROM --> APPS
```

---

## 2. Network Topology

Physical and virtual network layout. OPNsense sits between the ISP and everything else — it treats the home LAN as its WAN (DHCP) and serves the homelab LAN (`10.10.x.1/16`, default-deny inbound, masquerade outbound). For the physical port-by-port switch faceplate and cabling table, see [infrastructure/cabling.md](./infrastructure/cabling.md) ([switch-port-map.svg](./infrastructure/switch-port-map.svg)).

```mermaid
flowchart TB
    INTERNET(["🌐 Internet"])

    subgraph L1["Edge"]
        ROUTER["Home Router<br/>(DHCP for OPNsense WAN)"]
    end

    subgraph L2["Switching"]
        TPLINK["TP-Link T1600G-28TS<br/>4 ports → Proxmox LAG (bond0)"]
    end

    subgraph L3["Proxmox Host Networking"]
        NICS["4× Intel Ethernet NICs<br/>(eno1–eno4)"]
        BOND0["bond0<br/>LACP 802.3ad"]
        VMBR0["vmbr0<br/>untagged management"]
        VMBR1["vmbr1<br/>OPNsense LAN"]
        TAILS["tailscale0<br/>WireGuard remote access"]
        MGMT["Management IP<br/>+ Proxmox GUI :8006"]
    end

    subgraph L4["Firewall"]
        OPNWAN["OPNsense WAN<br/>(DHCP from home router)"]
        OPNLAN["OPNsense LAN<br/>10.10.x.1/16"]
        NAT["Masquerade NAT<br/>default: allow out / deny in"]
    end

    subgraph L5["Internal Network 10.10.x.0/16"]
        K8SN["k3s node VMs<br/>10.10.x.10 / .20 / .21"]
        PODS["Pod CIDR 10.42.0.0/16"]
        SVCS["Service CIDR 10.43.0.0/16"]
        MLB["MetalLB VIP<br/>10.10.x.100"]
    end

    INTERNET --> ROUTER --> TPLINK --> NICS --> BOND0 --> VMBR0
    VMBR0 --> MGMT
    VMBR0 --> OPNWAN --> NAT --> OPNLAN --> VMBR1
    VMBR1 --> K8SN
    K8SN --> PODS
    K8SN --> SVCS
    K8SN --> MLB
    TAILS -.->|WireGuard overlay| INTERNET
```

---

## 3. External Request Path

Step-by-step path of an inbound HTTPS request to a homelab service.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant CF as Cloudflare
    participant OPS as OPNsense VM
    participant MLB as MetalLB VIP (10.10.x.100)
    participant TRF as Traefik v3.6
    participant SVC as ClusterIP Service
    participant POD as Application Pod

    U->>CF: HTTPS request (e.g. jdools.com)
    Note over CF: DNS via Cloudflare records<br/>TLS termination via Cloudflare Tunnel
    CF->>OPS: Inbound traffic (home LAN treated as WAN)
    Note over OPS: Firewall: default deny inbound<br/>explicit port forwards as needed
    OPS->>MLB: Forwarded to MetalLB L2 VIP
    MLB->>TRF: Load-balanced to Traefik<br/>(DaemonSet on all nodes)
    TRF->>TRF: Match Ingress rule<br/>(host + path, priority order)
    TRF->>SVC: Route to ClusterIP service
    SVC->>POD: Deliver to ready pod endpoint
    POD-->>U: Response (reverse path)
```

---

## 4. DNS Resolution

```mermaid
flowchart LR
    subgraph EXT["External DNS"]
        CLIENT["Client resolver"]
        CFAUTH["Cloudflare<br/>A / CNAME records<br/>→ public IP"]
    end

    subgraph INT["In-Cluster DNS (CoreDNS)"]
        PODQ["Pod query<br/>&lt;service&gt;.&lt;namespace&gt;.svc.cluster.local"]
        CORE["CoreDNS<br/>(kube-system)"]
        SVCREC["Service records<br/>10.43.0.0/16"]
    end

    CLIENT --> CFAUTH
    CFAUTH -.->|public IP| PODQ
    PODQ --> CORE --> SVCREC
```

---

## 5. Proxmox Storage Layout

```mermaid
flowchart LR
    subgraph DISKS["Physical Disks"]
        SDA["/dev/sda<br/>~111 GB"]
        SDB["/dev/sdb<br/>2.7 TB"]
        SDC["/dev/sdc<br/>30 TB"]
    end

    subgraph POOLS["Storage Pools"]
        LVMT["local-lvm (pve)<br/>LVM thick<br/>Proxmox OS · templates · ISOs"]
        BKUP["backups<br/>directory mount<br/>vzdump VM backups"]
        THIN["MainThin<br/>LVM thin pool<br/>all VM disk images"]
    end

    subgraph CONSUMERS["Consumers"]
        HOSTOS["Proxmox host OS"]
        VMDISK["VM disk images<br/>(OPNsense, k3s nodes, …)"]
        BACKUPS["Daily incremental<br/>zstd-compressed"]
        LHREPL["Longhorn volumes<br/>2× replicated"]
    end

    SDA --> LVMT --> HOSTOS
    SDB --> BKUP --> BACKUPS
    SDC --> THIN --> VMDISK --> LHREPL
```

> ⚠️ All backups are local on the 2.7 TB drive — no offsite replication is configured (see [backup-restore.md](./infrastructure/backup-restore.md)).

---

## 6. k3s Cluster Topology

```mermaid
flowchart TB
    subgraph CTRL["k8s-control-1 · 16 GB · 10.10.x.10"]
        ETCD["etcd<br/>cluster state"]
        APIS["kube-apiserver"]
        TRF1["Traefik (ingress)"]
        MLBC["MetalLB controller"]
        CDNS["CoreDNS"]
        LHP1["Longhorn engine"]
    end

    subgraph WK1["k8s-worker-1 · 32 GB · 10.10.x.20"]
        APPS1["Application pods<br/>landing-page · mock-trading<br/>power-playlist-api/web<br/>aoa-marching-cubes · dynamic-404"]
        TRF2["Traefik (ingress)"]
        MLBS1["MetalLB speaker"]
        LHP2["Longhorn engine"]
        NEX1["Node Exporter :9100"]
    end

    subgraph WK2["k8s-worker-2 · 32 GB · 10.10.x.21"]
        APPS2["Application pods<br/>(scheduler places workloads<br/>across workers)"]
        TRF3["Traefik (ingress)"]
        MLBS2["MetalLB speaker"]
        LHP3["Longhorn engine"]
        NEX2["Node Exporter :9100"]
    end

    ETCD --- APIS
    APIS --> TRF1 & TRF2 & TRF3
    MLBC --> MLBS1 & MLBS2
    LHP1 <-->|replication ×2| LHP2
    LHP2 <-->|replication ×2| LHP3
```

**Networking model:** Pod CIDR `10.42.0.0/16` (Flannel CNI) · Service CIDR `10.43.0.0/16`. Single control plane — no etcd HA currently.

---

## 7. Namespace Map

```mermaid
flowchart TB
    subgraph DEFAULT["default — application workloads"]
        LP["landing-page<br/>nginx:alpine + ConfigMap"]
        MT["mock-trading<br/>NGINX serving Expo web build"]
        PPA["power-playlist-api<br/>Node.js :3000"]
        PPW["power-playlist-web<br/>Next.js static :80"]
        AOA["aoa-marching-cubes<br/>Python/Flask :5000"]
        D404["dynamic-404<br/>python:3.12-alpine :8080"]
    end

    subgraph KSYS["kube-system — cluster components"]
        CDNS["CoreDNS"]
        TRF["Traefik v3.6"]
        LPP["local-path-provisioner"]
        MS["metrics-server"]
    end

    subgraph MLS["metallb-system"]
        MLBC["controller (control plane)"]
        MLBS["speaker (DaemonSet, all nodes)"]
    end

    subgraph LHS["longhorn-system"]
        LHM["Longhorn manager (DaemonSet)"]
        LHC["CSI plugin"]
        LHU["Longhorn UI :9500 (internal)"]
    end

    subgraph MON["monitoring"]
        PROM["Prometheus :9090<br/>8 GB PVC"]
        AM["Alertmanager :9093<br/>2 GB PVC"]
        GRA["Grafana<br/>grafana.jdools.com (public)"]
        NEX["Node Exporter :9100 (DaemonSet)"]
        KSM["kube-state-metrics"]
        PGW["Pushgateway"]
        PROMOP["kube-prometheus-stack operator"]
    end

    subgraph TSS["tailscale-system"]
        TSOP["tailscale-operator"]
        TSPX["Proxy StatefulSets<br/>(Grafana, Prometheus)"]
    end
```

> No NetworkPolicies or ResourceQuotas are configured — all pods can communicate across namespaces freely.

---

## 8. Ingress Routing

Traefik matches on host first, then path (priority annotation controls ordering — `/api` at priority 200 beats `/` at 100).

```mermaid
flowchart LR
    IN(["Inbound traffic<br/>→ MetalLB 10.10.x.100"]) --> TRF["Traefik v3.6<br/>ingress controller"]

    TRF -->|"jdools.com /"| LP["landing-page:80<br/>nginx:alpine"]
    TRF -->|"www.jdools.com"| WWW["www-to-apex middleware<br/>308 → jdools.com (path preserved)"]
    TRF -->|"mock-trading.jdools.com /"| MT["mock-trading:80<br/>Expo web build"]
    TRF -->|"power-playlist.jdools.com<br/>/api (priority 200)"| PPA["power-playlist-api:3000<br/>Node.js REST"]
    TRF -->|"power-playlist.jdools.com<br/>/ (priority 100)"| PPW["power-playlist-web:80<br/>Next.js static export"]
    TRF -->|"aoa-marching-cubes.jdools.com /"| AOA["aoa-marching-cubes:80<br/>→ pod :5000"]
    TRF -->|"*.jdools.com (catch-all)"| D404["dynamic-404:80<br/>→ pod :8080"]

    LP --> CM["ConfigMap<br/>landing-page-html"]
```

---

## 9. Longhorn Storage Flow

```mermaid
flowchart LR
    POD["App Pod"] --> PVC["PVC<br/>(RWO)"]
    PVC --> SC{"StorageClass"}
    SC -->|"longhorn<br/>(default)"| LV["Longhorn volume"]
    SC -->|"longhorn-static<br/>(explicit PVCs)"| LV
    LV --> R1["Replica 1<br/>node A"]
    LV --> R2["Replica 2<br/>node B"]
    R1 --> THIN["MainThin pool (30 TB)<br/>on Proxmox host"]
    R2 --> THIN
```

Current PVCs: `prometheus-server` (8 GB) and `storage-prometheus-alertmanager-0` (2 GB), both in `monitoring`, both RWO/Bound.

---

## 10. Monitoring Stack

```mermaid
flowchart TB
    subgraph SOURCES["Metrics sources"]
        NEX["Node Exporter :9100<br/>(DaemonSet, all nodes)"]
        KSM["kube-state-metrics<br/>(object state)"]
        APPM["Application pods<br/>/health endpoints"]
        BATCH["Batch jobs"]
    end

    subgraph PROMNS["monitoring namespace — kube-prometheus-stack (Helm)"]
        PROM["Prometheus<br/>(StatefulSet)"]
        AM["Alertmanager"]
        GRA["Grafana<br/>preconfigured dashboards"]
        PGW["Pushgateway"]
        PROMOP["operator<br/>(watches Prometheus CRDs)"]
    end

    subgraph ACCESS["Access paths"]
        PUB["grafana.jdools.com<br/>(Traefik ingress — public)"]
        TNET["Tailnet via Tailscale operator<br/>MagicDNS: monitoring-prometheus-stack-*.<br/>…taile4e2f7.ts.net"]
        PF["kubectl port-forward<br/>(local admin)"]
    end

    NEX --> PROM
    KSM --> PROM
    APPM --> PROM
    BATCH --> PGW --> PROM
    PROMOP -.->|reconciles| PROM
    PROM --> AM
    PROM --> GRA
    GRA --> PUB
    PROM --> TNET
    GRA --> TNET
    PROM --> PF
```

Grafana is publicly exposed at `grafana.jdools.com`; Prometheus and Alertmanager are internal-only (reachable via tailnet or port-forward). See [kubernetes/monitoring.md](./kubernetes/monitoring.md) and [kubernetes/tailscale-operator.md](./kubernetes/tailscale-operator.md).

---

## 11. Backup & Restore

```mermaid
flowchart TB
    subgraph SOURCES["What gets backed up"]
        VMSRC["Proxmox VMs<br/>vzdump · daily incremental · zstd"]
        ETCD["k3s etcd cluster state<br/>built-in snapshot"]
        LH["Longhorn volumes<br/>daily snapshots (lhctl / UI)"]
    end

    subgraph DEST["Destination — all local, no offsite"]
        BKDRV["/mnt/pve/backups<br/>2.7 TB dedicated drive (/dev/sdb)"]
        CTRLNODE["Control-plane node<br/>local storage"]
        LHREP["Longhorn replicas<br/>(2× across nodes)"]
    end

    VMSRC --> BKDRV
    ETCD --> CTRLNODE
    LH --> LHREP

    subgraph RECOVERY["Recovery scenarios"]
        R1["Single VM failure<br/>→ restore latest vzdump"]
        R2["Storage pool issue<br/>→ replace disk, recreate LVM,<br/>restore VMs from backup drive"]
        R3["Kubernetes corruption<br/>→ restore etcd snapshot,<br/>rejoin workers"]
    end

    BKDRV -.-> R1 & R2
    CTRLNODE -.-> R3
```

---

## 12. Service: Landing Page

`jdools.com` — static portfolio site with glassmorphism UI and animated aurora background.

```mermaid
flowchart TB
    subgraph SRC["Repository source"]
        DIST["websites/jdools.com/dist/<br/>index.html · privacy-policy.html"]
    end

    subgraph K8S["Kubernetes (default namespace)"]
        CM["ConfigMap<br/>landing-page-html<br/>index.html · sitemap.xml · robots.txt"]
        NGINX["NGINX Alpine pod :80<br/>mounts ConfigMap at<br/>/usr/share/nginx/html"]
        SVC["Service landing-page<br/>ClusterIP :80"]
    end

    TRF["Traefik ingress<br/>jdools.com"] --> SVC --> NGINX
    CM -->|volume mount| NGINX
    DIST -->|deployed via| CM
```

---

## 13. Service: Mock Trading

`mock-trading.jdools.com` — paper trading app (React Native / Expo SDK 56) with real-time quotes. Web build served by NGINX on k3s; backend is Supabase Cloud.

```mermaid
flowchart TB
    subgraph CLIENTS["Client layer"]
        MOB["Mobile app<br/>React Native / Expo SDK 56"]
        WEB["Web build<br/>served by NGINX pod on k3s"]
    end

    subgraph SUPA["Supabase Cloud (backend)"]
        PG["PostgreSQL<br/>profiles · holdings · transactions<br/>whitelist_stocks · stock_requests"]
        AUTH["Authentication<br/>email/password + sessions"]
        EDGE["Edge Functions<br/>(Deno — holds Finnhub API key)"]
    end

    subgraph EXTAPI["External APIs"]
        FIN["Finnhub API<br/>real-time stock quotes"]
        TV["TradingView widget<br/>price charts"]
    end

    MOB --> SUPA
    WEB --> SUPA
    EDGE --> FIN
    WEB --> TV
    AUTH --> PG
```

Features: $50k starting balance, S&P 500 + Nasdaq-100 whitelist (~500+ symbols) with admin approval for new requests.

---

## 14. Service: Power Playlist

`power-playlist.jdools.com` — Spotify playlist management. Path-based routing splits API and frontend.

```mermaid
flowchart TB
    USER(["User browser"]) --> TRF["Traefik ingress<br/>power-playlist.jdools.com"]

    TRF -->|"/api (priority 200)"| API["power-playlist-api :3000<br/>Node.js REST API"]
    TRF -->|"/ (priority 100)"| WEB["power-playlist-web :80<br/>Next.js static export via NGINX"]

    API --> DB["PostgreSQL VM on Proxmox<br/>(outside the k3s cluster, on homelab LAN)<br/>users · playlists · playlist_tracks<br/>(encrypted tokens at rest)"]
    API <-->|OAuth 2.0| SPOT["Spotify API<br/>playlist-read/private · modify · library scopes"]
    API -.->|secretKeyRef values| SEC["K8s Secrets<br/>power-playlist-api-secret<br/>power-playlist-db-secret"]

    WEB -->|fetch| API
```

Auth flows through Spotify OAuth 2.0 ("Login with Spotify"); the backend exchanges the authorization code for access/refresh tokens stored in the database. Google OAuth client credentials are also configured as secrets. The PostgreSQL database runs as a dedicated Proxmox VM outside the k3s cluster, reachable from the API pod over the homelab LAN (`DATABASE_URL` is injected via `power-playlist-db-secret`).

---

## 15. Service: AOA Marching Cubes & Dynamic 404

```mermaid
flowchart TB
    subgraph AOA["aoa-marching-cubes.jdools.com"]
        ATRF["Traefik ingress :80"] --> ASVC["Service aoa-marching-cubes :80<br/>→ targetPort http (5000)"]
        ASVC --> APOD["Pod :5000<br/>Python web app<br/>MRI_DATA_ROOT=/app/mri-data/dataset/Nifti<br/>WEB_CONCURRENCY=1 · WEB_TIMEOUT=180"]
        APOD -->|"GET /health"| AP["liveness + readiness probes"]
    end

    subgraph D404["*.jdools.com (catch-all)"]
        DTRF["Traefik ingress<br/>middleware: error-pages"] --> DSVC["Service dynamic-404 :80<br/>→ targetPort 8080"]
        DSVC --> DPOD["python:3.12-alpine :8080<br/>inline HTTP handler<br/>returns styled 404 page<br/>with link back to jdools.com"]
    end
```

The AOA app renders 3D surface visualizations (Three.js frontend, marching-cubes algorithm) from NIfTI MRI datasets; the dynamic 404 prevents server-information exposure on unmapped subdomains.

---

## Related Documentation

- [infrastructure/](./infrastructure/) — hardware, network, Proxmox config, backup procedures
- [kubernetes/](./kubernetes/) — cluster architecture, ingress, namespaces, storage, manifests
- [services/](./services/) — per-service documentation
- [websites/](./websites/) — website assets and deployment docs