# Homelab

GitOps-managed Kubernetes homelab powered by [ArgoCD](https://argo-cd.readthedocs.io/), provisioned with [Ansible](https://docs.ansible.com/).

| Layer | Tool | Details |
|---|---|---|
| Nodes | Fedora Linux 44, K3s | 3 nodes: 1 control-plane (tainted), 2 workers |
| GitOps | ArgoCD (app-of-apps) | Auto-sync, `prune: true`, `selfHeal: true` |
| Ingress | Traefik | MetalLB L2, `*.example.lab` / `*.example.cloud` |
| TLS | cert-manager | `rostor-internal` (internal CA) + `letsencrypt-prod` (DNS-01) |
| Storage | Longhorn + NFS | Longhorn (databases/config) 2× replicas, static NFS (media) |
| Secrets | Sealed Secrets | Encrypted in Git |
| Auth | Authentik (OIDC + forward-auth) | SSO for most apps |
| DNS | Technitium DNS | In-cluster resolver + DHCP + ad blocking |
| GPU | Intel Arc Pro B50 | `gpu.intel.com/xe` ×2, time-sliced |

**53 ArgoCD leaf applications**, all `Synced` / `Healthy`.

## Quick Start

### From bare metal

```bash
# One-command bootstrap: prepare nodes → install K3s → deploy ArgoCD
ansible-playbook ansible/install-all.yml
```

See [ansible/README.md](ansible/README.md) for full playbook and role detail.

### From an existing cluster

```bash
# 1. Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Wait for ArgoCD to be ready
kubectl wait -n argocd --for=condition=Ready pods --all --timeout=5m

# 3. Apply the root app — everything else self-manages from here
kubectl apply -f argocd/root-app.yaml
```

In either case, once the root app is synced, the cluster bootstraps itself: root app → category apps → individual services. Push to `main` and ArgoCD applies it automatically within ~3 minutes.

## Repository Layout

```
argocd/                     # Root app watches this dir
  root-app.yaml             # Bootstrap, applied once by hand
  infra.yaml                # → apps/infra
  media.yaml                # → apps/media
  productivity.yaml         # → apps/productivity
  kustomization.yaml        # lists the 4 files above
apps/
  infra/                    # Traefik, cert-manager, MetalLB, Longhorn, Technitium,
                            # Authentik, Prometheus/Loki/Grafana/Promtail,
                            # RustFS, Home Assistant, ArgoCD ingress, Uptime Kuma,
                            # Intel GPU plugin, sealed-secrets
  media/                    # Jellyfin, Immich, Audiobookshelf, Navidrome, Komga,
                            # Seerr, arr-stack/ (sonarr, radarr, lidarr, readarr,
                            # prowlarr, bazarr, bookbounty, gluetun + qBittorrent)
  productivity/             # Nextcloud, Outline, Homarr, Sure, Ollama, Open WebUI,
                            # Forgejo, n8n, Synapse, SearXNG, Karakeep, Paperless,
                            # Paperless-AI, Stirling PDF, AirVault, AirTrail,
                            # Stalwart, Bulwark, Vaultwarden, Ghost (staged)
scripts/                    # Manual utility scripts (create-app-password.py)
docs/                       # GITIGNORED — real hostnames/IPs live here
```

## Active Services

| Category | Service | Hostname | Status |
|---|---|---|---|
| **Infra** | Traefik (ingress) | — | :white_check_mark: |
| | cert-manager | — | :white_check_mark: |
| | Sealed Secrets | — | :white_check_mark: |
| | MetalLB | — | :white_check_mark: |
| | Technitium DNS | technitium.example.lab | :white_check_mark: |
| | Authentik | authentik.example.cloud | :white_check_mark: |
| | Prometheus + Alertmanager | — | :white_check_mark: |
| | Loki + Promtail | — | :white_check_mark: |
| | Grafana | grafana.example.lab | :white_check_mark: |
| | Longhorn | longhorn.example.lab | :white_check_mark: |
| | RustFS (S3) | — | :white_check_mark: |
| | Home Assistant | ha.example.cloud | :white_check_mark: |
| | ArgoCD | argocd.example.lab | :white_check_mark: |
| | Uptime Kuma | uptime.example.lab | :white_check_mark: |
| | Intel GPU plugin | — | :white_check_mark: |
| **Media** | Jellyfin | jellyfin.example.cloud | :white_check_mark: |
| | Immich | photos.example.cloud | :white_check_mark: |
| | Audiobookshelf | audiobooks.example.cloud | :white_check_mark: |
| | Navidrome | music.example.cloud | :white_check_mark: |
| | Komga | books.example.cloud | :white_check_mark: |
| | Seerr | seerr.example.cloud | :white_check_mark: |
| | Sonarr | sonarr.example.lab | :white_check_mark: |
| | Radarr | radarr.example.lab | :white_check_mark: |
| | Lidarr | lidarr.example.lab | :white_check_mark: |
| | Readarr | readarr.example.lab | :white_check_mark: |
| | Bazarr | bazarr.example.lab | :white_check_mark: |
| | Prowlarr | prowlarr.example.lab | :white_check_mark: |
| | BookBounty | bookbounty.example.lab | :white_check_mark: |
| | Gluetun (VPN) | — | :white_check_mark: |
| | qBittorrent | downloads.example.lab | :white_check_mark: |
| **Productivity** | Nextcloud | nextcloud.example.cloud | :white_check_mark: |
| | Ollama (GPU) | ollama.example.cloud | :white_check_mark: |
| | Open WebUI | ai.example.cloud | :white_check_mark: |
| | Outline wiki | wiki.example.cloud | :white_check_mark: |
| | Homarr dashboard | homarr.example.cloud | :white_check_mark: |
| | Sure (finance) | finance.example.cloud | :white_check_mark: |
| | Forgejo (Git) | git.example.cloud | :white_check_mark: |
| | n8n automation | n8n.example.lab | :white_check_mark: |
| | Synapse / Element (Matrix) | element.example.cloud | :white_check_mark: |
| | SearXNG search | search.example.cloud | :white_check_mark: |
| | Karakeep | karakeep.example.cloud | :white_check_mark: |
| | Paperless-ngx | paperless.example.cloud | :white_check_mark: |
| | Paperless-AI | paperless-ai.example.lab | :white_check_mark: |

| | Stirling PDF | stirlingpdf.example.cloud | :white_check_mark: |
| | AirTrail (flights) | airtrail.example.cloud | :white_check_mark: |
| | AirVault (iOS backup) | airvault.example.lab | :white_check_mark: |
| | Stalwart Mail | mail.example.cloud | :white_check_mark: |
| | Bulwark Webmail | webmail.example.cloud | :white_check_mark: |
| | Vaultwarden (passwords) | passwords.example.cloud | :white_check_mark: |

## Storage

- **Longhorn** (62 PVs): Replicated block storage across both workers (2 replicas). All config/database PVCs. No backup target configured.
- **NFS Media** (16 PVs): Static PV/PVC pairs backed by Synology NAS. Each app mounts its own subdirectory. NAS owns the data.
- `local-path` is the cluster default SC (K3s built-in), but apps explicitly use `longhorn` or `nfs-media`.

## Secrets

Sealed Secrets. Encrypted `SealedSecret` manifests live alongside each app; the controller in the `sealed-secrets` namespace decrypts them at sync time.

```bash
kubeseal --format=yaml < secret.yaml > sealed-secrets.yaml
```

## Resources

- `docs/` contains full per-service documentation (gitignored — real hostnames)
- `ANENTS.md` is the agent context file — read it when working in the repo
- `ansible/README.md` describes the bare-metal bootstrap
- Uses `example.lab` / `example.cloud` in tracked files — real values only in `docs/`

## Known Issues

- **THP instability:** Nodes can flip `NotReady` under I/O load. Runtime fix: `echo never > /sys/kernel/mm/transparent_hugepage/{enabled,defrag}` (not persistent across reboots).
- **No backup target:** Longhorn has no backup destination; no recurring snapshots/backups. Biggest risk.
- **Multipath DNS:** Nodes resolve via in-cluster Technitium with a router fallback. Circular dependency exists.
- **Orphan `adguard` namespace:** Stale LoadBalancer at `192.168.3.20` from a prior setup.
- See `docs/issues.md` for full list.