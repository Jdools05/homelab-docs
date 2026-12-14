# Services Documentation

This directory contains documentation for each service running on the homelab infrastructure. Each service document covers architecture, technology stack, deployment process, and operational details.

## Contents

- **[jdools-landing.md](./jdools-landing.md)** - Landing page (jdools.com) - Static HTML/NGINX
- **[mock-trading-mobile.md](./mock-trading-mobile.md)** - Mock Trading app - React Native + Supabase + Finnhub API
- **[power-playlist.md](./power-playlist.md)** - Power Playlist service - Spotify integration with Node.js API and Next.js frontend
- **[other-services.md](./other-services.md)** - Additional services (dynamic 404 handler, monitoring stack, etc.)

## Service Architecture Overview

All services run on the k3s Kubernetes cluster and are exposed via Traefik ingress controller:

```mermaid
flowchart LR
    INET(["Internet"]) --> OPN["OPNsense (NAT)"] --> MLB["MetalLB IP"] --> TRF["Traefik Ingress"]

    TRF -->|"jdools.com"| LP["landing-page pod<br/>(NGINX, ConfigMap volume)"]
    TRF -->|"www.jdools.com"| WWW["www-to-apex middleware<br/>308 → jdools.com"]
    TRF -->|"mock-trading.jdools.com"| MT["mock-trading pod<br/>(NGINX serving Expo build)"]
    TRF -->|"power-playlist.jdools.com /api/*"| PPA["power-playlist-api:3000<br/>(Node.js REST API)"]
    TRF -->|"power-playlist.jdools.com /*"| PPW["power-playlist-web:80<br/>(Next.js static export)"]
    TRF -->|"aoa-marching-cubes.jdools.com"| AOA["aoa-marching-cubes pod<br/>(Three.js 3D viz)"]
    TRF -->|"*.jdools.com (catch-all)"| D404["dynamic-404 handler<br/>(Python/Alpine)"]
```
