<!-- owner: Automata | zone: technical | purpose: canonical full architecture document -->

# Architecture

This page holds the full architecture document. It is migrated from the repo's
`docs/architecture.md`, which this page replaces.

A hand-drawn topology diagram lives alongside this page:
[`architecture.excalidraw`](architecture.excalidraw).



This repository is the declarative source of truth for the Shikanime
Kubernetes clusters. Flux reconciles the manifests into live state; Kustomize
composes per-cluster variants from shared bases. Nothing in a cluster is
hand-edited — every change flows through a PR here.

## Serving Model Migration

The org is moving its primary ingress from **Tailscale Ingress** at
`ingressClassName: tailscale` to **Gateway API** served by Envoy Gateway + EnvoyProxy,
with Tailscale demoted to an L4 `LoadBalancerClass` on the Envoy data plane, and
public certificates issued via Cloudflare DNS-01 by cert-manager, published by
external-dns. The diagram below shows the *target* shape and the apps already
there.

```mermaid
flowchart LR
  U[Client / browser]
  subgraph dns[DNS + cert]
    ED[external-dns<br/>provider: cloudflare]
    CM[cert-manager<br/>ClusterIssuer studio-shikanime<br/>ACME DNS-01 → Cloudflare]
  end
  subgraph gw[Serving plane]
    GC[GatewayClass<br/>controllerName:<br/>gateway.envoyproxy.io/...]
    G[Gateway<br/>listeners: HTTPS:443, TCP/UDP]
    RT[HTTPRoute / GRPCRoute / MCPRoute]
    EP[EnvoyProxy<br/>loadBalancerClass: tailscale]
  end
  subgraph tail[Tailnet L4]
    TS[Tailscale Service<br/>L4 entry to Envoy]
  end
  SVC[Service]
  POD[Workload Pod]

  U -. "DNS A/AAAA" .-> ED
  U ==>|"HTTPS (Cloudflare cert)"| G
  G --> RT
  RT --> SVC
  SVC --> POD
  GC --> G
  G --> EP
  EP --> TS
  CM -->|"Secret cert"| G
  ED -->|"records"| CM
```

**Why the change.** Gateway API gives portable route-level policy: per-route
auth, traffic, and security policies instead of one Ingress per app. The Envoy
data plane is a single managed proxy per app rather than N Tailscale proxies.
Tailscale stays as the private L4 transport with mTLS and no public exposure, while
Cloudflare + external-dns own the public DNS/cert surface.

### Migrated App Pattern

A migrated app carries four resources in its `overlays/<cluster>-tailnet/`:

- `gatewayclass.yaml` — `GatewayClass`,
  `controllerName: gateway.envoyproxy.io/gatewayclass-controller`,
  `parametersRef` → the app's `EnvoyProxy` in `shikanime`.
- `gateway.yaml` — `Gateway` with `gatewayClassName: <app>` and listeners:
  HTTPS:443 terminating a cert `Secret`, plus optional TCP/UDP for non-HTTP apps.
- `httproute.yaml` — `HTTPRoute`/`GRPCRoute` with `parentRefs` to the Gateway
  and `rules` to the app `Service`.
- `envoyproxy.yaml` — `EnvoyProxy` whose `envoyService` is a `LoadBalancer`
  with `loadBalancerClass: tailscale` plus the Tailscale hostname/tag annotations.

Verified example: `apps/syncthing/overlays/nishir-tailnet/` with
`gatewayclass.yaml`, `gateway.yaml`, `envoyproxy.yaml`, and
`patch-httproute.yaml`, and the cert from `studio-shikanime`.

### Current Migration State

The `apps/` census below is authoritative. It counts resource files, not annotations:

| State | Count | Apps |
| ----- | ----- | ---- |
| **Gateway API + Tailscale L4** — target end-state | 5 | `bazarr`, `copyparty`, `llama-cpp`, `synapse`, `syncthing` |
| **Legacy Tailscale Ingress** at `ingressClassName: tailscale` | 24 | `authelia`, `forgejo`, `gitea-mirror`, `hermes-agent`, `honcho`, `immich`, `jellyfin`, `metatube`, `prowlarr`, `qbittorrent`, `seerr`, `vaultwarden`, `servarr/*` for lidarr, radarr, sonarr, whisparr, and `mautrix/*` for discord, googlechat, linkedin, meta, signal, slack, twitter, whatsapp |
| **Tailscale L4 Service only** at `loadBalancerClass: tailscale` | 1 | `automata`, and `qbittorrent` also exposes a tracker LB |
| **No public serving** — internal, DB, cache | 6 | `lldap`, `honcho-postgres`, `immich-postgres`, `immich-ml`, `immich-valkey` |

> Migration is **nishir-only**. `shana` has no `envoy-gateway`, `external-dns`,
> or Cloudflare issuer — it stays on legacy Tailscale ingress. Each migrated
> app owns a *per-app* `GatewayClass`/`EnvoyProxy`; there is no shared cluster
> Gateway.

## Repository Layout

The tree separates *what runs an app* from *what the platform provides* from
*how operators are installed*. Files are YAML; within each tree every resource
manifest is named `<short-kube-resource-name>.yaml`, for example `sts.yaml`,
`svc.yaml`, `vpa.yaml`, `hr.yaml`, or `netpol.yaml`.

| Directory       | Role                                                          |
| --------------- | ------------------------------------------------------------- |
| `apps/`         | Application workloads. One directory per app.                 |
| `infrastructure/` | Per-operator platform deployments, mostly Flux `HelmRelease`. |
| `configs/`      | Global operator-dependent config not tied to one app.        |
| `modules/`      | Reusable Kustomize/Terraform modules shared across trees.     |
| `clusters/`     | Entrypoints composing cluster base + components + app overlays. |
| `bootstraps/`   | Out-of-band controller/operator installation through Flux `HelmChart`. |

### `apps/` Application Pattern

Each app follows `base/` + `components/` + `overlays/<cluster>/`:

- `apps/<app>/base/` — common resources: `Deployment`/`StatefulSet`, `Service`,
  a legacy `Ingress`, `vpa.yaml`, and `pvc.yaml` as needed.
- `apps/<app>/components/` — optional Kustomize components such as `tls/`.
- `apps/<app>/overlays/<cluster>/` — cluster-specific patches, the Gateway-API
  serving resources, and a PVC bound to a Longhorn PV.

Every app base carries a `vpa.yaml` — the VPA controller must be present.

### `infrastructure/` Infrastructure Pattern

One directory per operator. `base/` holds `helmrepo.yaml`, the `*hr.yaml`
`HelmRelease`, `ns.yaml`, and `vpa.yaml`. `components/monitoring/` adds scrape
config. Serving-relevant operators:

| Operator | Chart / version | Namespace | Role |
| -------- | --------------- | --------- | ---- |
| `envoy-gateway` | `gateway-helm` `v1.9.0` | `envoy-gateway-system` | Envoy Gateway control plane, and it wires the ai-gateway xDS hook |
| `envoy-ai-gateway` | ai-gateway `1.1.0` | `envoy-ai-gateway-system` | Inference extension as an ext-proc filter bundle |
| `cert-manager` | cert-manager | `cert-manager` | Issuers + certificates |
| `external-dns` | `external-dns` `1.21.1` | `external-dns-system` | Cloudflare DNS records |
| `trust-manager` | trust-manager | `trust-manager` | CA `Bundle` distribution |

### `configs/` Global Config

`configs/<area>/base/` holds shared resources — storage classes, issuers,
Gatekeeper mutations. Cluster overlays patch them. Key serving config:

- `configs/cert-manager/overlays/nishir/clusterissuer.yaml` — three
  `ClusterIssuer`s: `nishir-selfsigned` as the bootstrap root, `nishir` as the internal CA
  from `nishir-ca`, and `studio-shikanime` with **Let's Encrypt ACME, DNS-01 via
  Cloudflare** and the `cloudflare-api-token` secret.
- `configs/cert-manager/overlays/{nishir,shana}/bundle.yaml` — trust-manager
  `Bundle`s consumed by Gatekeeper mutations and Gateway `BackendTLSPolicy`.

## GitOps reconciliation flow

```mermaid
flowchart TD
  PR[PR merged to main] --> GH[(Git repo: shikanime-labs/manifests)]
  GH --> SC[Flux source-controller<br/>GitRepository]
  SC --> KC[Flux kustomize-controller]
  KC --> Build[kustomize build<br/>clusters/&lt;cluster&gt;/overlays/&lt;overlay&gt;/kustomization.yaml]
  Build --> Base[base: namespaces, default policies]
  Build --> Comp[components/*: envoy-gateway, cert-manager, tailscale, ...]
  Build --> App[app overlays/*: selected workloads]
  Base --> API[(Kubernetes API server)]
  Comp --> API
  App --> API
  HR[Flux helm-controller<br/>infrastructure/* HelmRelease] --> API
  BS[bootstraps/* HelmChart<br/>installs controllers OOB] -.-> HR
```

## Operational workflow and dependencies

How a change moves through the org, and what each stage depends on:

```mermaid
flowchart TD
  subgraph dev[Authoring]
    A1[Dev edits app overlay in<br/>manifests repo]
    A2[flake.nix encrypted_regex<br/>SOPS field rules]
    A1 --> A2
  end
  subgraph ci[Pre-merge]
    B1[gitlint: title style]
    B2[nix fmt / treefmt<br/>rumdl-check 80 cols]
    B3[Landing protections ruleset<br/>required approving review]
    A1 --> B1 --> B2 --> B3
  end
  subgraph recon[Reconcile]
    C1[Flux source-controller<br/>polls GitRepository]
    C2[kustomize build cluster overlay]
    C3[helm-controller applies<br/>infrastructure HelmRelease]
    C4[aks: Kustomization depends_on<br/>envoy-gateway, envoy-ai-gateway, cert-manager]
    C1 --> C2 --> C4
    C3 --> C4
  end
  subgraph serve[Serving]
    D1[Envoy Gateway programs Gateway]
    D2[cert-manager issues cert<br/>via Cloudflare DNS-01]
    D3[external-dns publishes A/AAAA]
    D4[Tailscale L4 to Envoy]
    C4 --> D1
    D2 --> D1
    D3 --> D1
    D1 --> D4
  end
  B3 --> C1
```

The order below comes from Flux `Kustomization.dependsOn` in
`clusters/nishir/components/external-dns/ks.yaml`:

1. `infrastructure-envoy-gateway` and `infrastructure-envoy-ai-gateway` must be
   `Ready`. That state brings the Gateway API CRDs and the xDS hook.
2. `config-cert-manager` must be `Ready`. That state brings the `studio-shikanime` issuer and
   the trust `Bundle`.
3. Only then `infrastructure-external-dns` reconciles. It needs the Gateway API
   and cert-manager to publish records.

**Cross-organization dependencies:**

- **Cloudflare** — the DNS zone over `shikanime.studio` and `i.shikanime.studio`, and the
  ACME DNS-01 solver with the `cloudflare-api-token` SOPS secret. No Cloudflare, no
  public cert, no external-dns records.
- **Tailscale** — the `tailscale` operator and `tag:*` ACLs own the L4
  transport; the Envoy `EnvoyProxy` `LoadBalancer` is a Tailscale device.
- **GitHub** — `shikanime-labs/manifests`, this repo, is the source of truth.
  The `Landing protections` ruleset gates `main`. `shikanime-labs/machines` carries
  the NixOS fleet that runs the clusters. Node hostnames and tailnet FQDNs are
  the join surface.
- **Shikanime Studio on Google Cloud** — `architecture.excalidraw` shows
  backups land in a Studio GCS bucket. Backup jobs are Longhorn recurring jobs
  / runbook procedures, not part of the serving graph.

## Clusters

Two clusters, both on the `tailnet` overlay:

| Cluster | Serving capability | Distinct components |
| ------- | ------------------ | ------------------- |
| `nishir` | Gateway API + Tailscale L4 + Cloudflare | autoscaler, cert-manager, cluster-api, descheduler, envoy-gateway, envoy-ai-gateway, external-dns, gatekeeper, kubevirt, longhorn, lws, node-feature-discovery, tailscale, trust-manager, victoria-logs, victoria-metrics |
| `shana` | Legacy Tailscale Ingress only | autoscaler, cert-manager, cluster-api, gatekeeper, tailscale, trust-manager, victoria-logs, victoria-metrics |

`nishir` carries the heavier capability set: AI gateway, kubevirt, longhorn,
and external-dns. `shana` is the lighter node and has not begun the migration.

## Cross-Cutting Platform Services

- **TLS / trust:** cert-manager with `studio-shikanime` Cloudflare DNS-01 for
  public and the `nishir` CA for internal, plus a trust-manager `Bundle` distributing
  the CA across workloads and Gateway `BackendTLSPolicy`.
- **Serving:** Envoy Gateway with Gateway API is primary. Tailscale is the L4
  transport behind it. Legacy apps still use Tailscale Ingress.
- **Storage:** Longhorn provides the storage class, settings, and recurring
  jobs. App PVCs bind to Longhorn volumes: `longhorn-standard` and the
  `longhorn-capacity` cold tier.
- **Observability:** VictoriaMetrics + VictoriaLogs + Grafana, exposed over
  Tailscale.
- **Inference:** `apps/llama-cpp/*` router workloads behind an Envoy AI Gateway
  `AIGatewayRoute`, exposed over Tailscale BYOD L4 to preserve mTLS client
  certs end-to-end.

## Secrets and Trust Model

The repo is open-source: SOPS encrypts **only selected fields**, never whole
files. Per-app `encrypted_regex` rules in `flake.nix` match the keys that
become ciphertext, and the rest stays plaintext. Encrypted files use the `*.enc.*`
pattern, for example `.enc.env` and `config.enc.yaml`, and live in a subfolder named
after the secret. Flux decrypts them transparently via its SOPS integration at
reconcile time — no manual filename stripping is committed. Never commit a
decrypted output; change the encrypted source instead.

## Operational Knowledge

Failure-mode recovery and on-call procedures live as agent skills under
[`.agents/skills/`](../.agents/skills/): Longhorn volume recovery, NFS
recovery, kubevirt VM restart-required Flux health, llama.cpp local-floor
throughput optimization, and related procedures.

## Change Conventions

- Plain-text capitalized commit title, no conventional-commit prefix.
- Body with optional `Design:` / `Related:` / `Closes #` labels; wrap Markdown
  at 80 columns and run `nix fmt` under treefmt before shipping.
- `main` is protected by the `Landing protections` ruleset with a required approving
  review and code-owner review — changes land via PR, not direct push.

See `AGENTS.md` for the full convention reference.
