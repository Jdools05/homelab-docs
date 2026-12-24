# Internal Wildcard HTTPS (`*.internal.jdools.com`)

## Overview

All internal services reachable over Tailscale are fronted by a dedicated, tailnet-only reverse proxy (`caddy` in namespace `internal-proxy`) with a single wildcard TLS certificate (`*.internal.jdools.com`) managed by **cert-manager** using the **Cloudflare DNS-01** challenge.

This is completely isolated from the public Traefik Ingress / Cloudflare Tunnel stack in `kube-system` — public traffic cannot reach internal hostnames, and individual internal service names are never leaked to public DNS or Certificate Transparency logs.

## Architecture

```mermaid
flowchart LR
    CLIENT(["Tailnet Client<br/>laptop / phone"]) -->|"*.internal.jdools.com<br/>DNS → 100.110.17.29"| TSIN["ts-internal-proxy<br/>(tailscale.com/expose)"]
    TSIN -->|"TCP :80 / :443<br/>passthrough"| CADDY["Caddy Proxy<br/>(internal-proxy/caddy)<br/>wildcard TLS cert"]

    CADDY -->|"ClusterIP / CoreDNS"| K3S["k3s Services<br/>Grafana · Prometheus<br/>Alertmanager · Longhorn"]
    CADDY -->|"ExternalName Services"| EGRESS["internal-egress ProxyGroup<br/>(100.64.141.7)"]
    EGRESS -->|"Tailnet"| VMS["External VMs<br/>Proxmox · OPNsense<br/>Vaultwarden · Nextcloud · NAS"]

    CM["cert-manager v1.22.0<br/>Cloudflare DNS-01"] -.->|"Secret: internal-jdools-tls"| CADDY
```

## Components

Manifests live in [manifests/internal-proxy/](./manifests/internal-proxy/):

| File | Purpose |
|------|---------|
| `00-namespace.yaml` | Creates the `internal-proxy` namespace |
| `01-cluster-issuer.yaml` | `ClusterIssuer` (`letsencrypt-cloudflare`) using Cloudflare DNS-01 for `jdools.com` |
| `02-certificate.yaml` | Wildcard `Certificate` (`*.internal.jdools.com`, `internal.jdools.com`) → Secret `internal-jdools-tls` |
| `03-proxy-group.yaml` | Shared Tailscale `ProxyGroup` (`internal-egress`, `type: egress`, 1 replica) |
| `04-egress-services.yaml` | `ExternalName` Services mapping tailnet FQDNs through `internal-egress` |
| `05-caddy-config.yaml` | `ConfigMap` (`caddy-config`) with HTTP→HTTPS redirect and all reverse-proxy routes |
| `06-caddy-deployment.yaml` | `caddy:2-alpine` Deployment + lightweight `config-reloader` sidecar (reloads on cert/config changes) |
| `07-service.yaml` | `internal-proxy` Service exposed to the tailnet as `internal-proxy.taile4e2f7.ts.net` (`100.110.17.29`) |

## Configured Routes

| URL | Backend | Notes |
|-----|---------|-------|
| `https://grafana.internal.jdools.com` | `prometheus-stack-grafana.monitoring.svc.cluster.local:80` | k3s ClusterIP |
| `https://prometheus.internal.jdools.com` | `prometheus-stack-kube-prom-prometheus.monitoring.svc.cluster.local:9090` | k3s ClusterIP |
| `https://alertmanager.internal.jdools.com` | `prometheus-stack-kube-prom-alertmanager.monitoring.svc.cluster.local:9093` | k3s ClusterIP |
| `https://longhorn.internal.jdools.com` | `longhorn-frontend.longhorn-system.svc.cluster.local:80` | k3s ClusterIP |
| `https://pve.internal.jdools.com` | `proxmox.taile4e2f7.ts.net:8006` | Working (`tls_insecure_skip_verify`) |
| `https://opnsense.internal.jdools.com` | `opnsense.taile4e2f7.ts.net:443` | Working (`header_up Host {host}`, `tls_insecure_skip_verify`; requires Tailscale firewall rule + Alternate Hostname) |
| `https://vaultwarden.internal.jdools.com` | `vaultwarden.taile4e2f7.ts.net:8000` | Working (HTTP upstream on `:8000`) |
| `https://nextcloud.internal.jdools.com` | `nextcloud.taile4e2f7.ts.net:443` | HTTPS upstream (`header_up Host {host}`, `tls_insecure_skip_verify`); ensure `nextcloud.internal.jdools.com` is in `trusted_domains` |

*(Note: `home-nas.taile4e2f7.ts.net` only exposes SSH `:22` and SMB `:445`, so no HTTP/HTTPS route was kept for it.)*

## Finishing Initial Setup

1. **Create the Cloudflare API token Secret** (never commit this token to git):
   - In Cloudflare, create (or roll) an API Token with:
     - **Zone → Zone → Read**
     - **Zone → DNS → Edit**
     - **Zone Resources:** `Include` → `Specific zone` → `jdools.com`
   - Apply it in the `cert-manager` namespace:
     ```bash
     kubectl create secret generic cloudflare-api-token-secret \
       -n cert-manager \
       --from-literal=api-token='<YOUR_CLOUDFLARE_API_TOKEN>'
     ```
   - Optional: update `spec.acme.email` in `01-cluster-issuer.yaml` and re-apply.
2. **Add the wildcard DNS record in Cloudflare:**
   - Type: `A`
   - Name: `*.internal`
   - Content: `100.110.17.29` (tailnet IP of `internal-proxy`)
   - Proxy status: **DNS only (grey cloud)** — do **not** proxy through Cloudflare.
3. **Wait for cert issuance & Caddy rollout:**
   ```bash
   kubectl get clusterissuer letsencrypt-cloudflare
   kubectl get certificate -n internal-proxy -w
   kubectl rollout status deployment/caddy -n internal-proxy --timeout=120s
   ```
4. **Verify upstream ports** for `vaultwarden`, `nextcloud`, `home-nas`, and `opnsense`. If any service listens on a different port or uses HTTPS, update both `04-egress-services.yaml` and `05-caddy-config.yaml` and `kubectl apply` them — the `config-reloader` sidecar reloads Caddy within ~30 seconds.

## Adding a New Service Later

- **In-cluster k3s Service:** Add a `https://<name>.internal.jdools.com` block to `05-caddy-config.yaml` pointing to `http://<svc>.<ns>.svc.cluster.local:<port>`, then `kubectl apply -f 05-caddy-config.yaml`.
- **External Tailscale VM:** Add an `ExternalName` Service in `04-egress-services.yaml` with `tailscale.com/tailnet-fqdn` and `tailscale.com/proxy-group: internal-egress`, add a matching Caddy block in `05-caddy-config.yaml`, and `kubectl apply` both files. No new certs or proxy pods are created.

## Cleanup Status

- **Retired:** The old HTTP-only Tailscale Service proxies (`tailscale.com/expose`) on `prometheus-stack-grafana` and `prometheus-stack-kube-prom-prometheus` in `monitoring` have been removed. Both are now served solely over `*.internal.jdools.com` inside the tailnet.
- **Public Ingress:** Review whether `grafana.jdools.com` (public Traefik Ingress in `monitoring`) should stay public or be removed.
