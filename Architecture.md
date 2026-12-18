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

## Serving Model

The org's primary ingress is **Gateway API** served by Envoy Gateway + EnvoyProxy,
with Tailscale as an L4 `LoadBalancerClass` on the Envoy data plane, and
public certificates issued via Cloudflare DNS-01 by cert-manager, published by
external-dns. The legacy **Tailscale Ingress** (`ingressClassName: tailscale`) is
**fully retired in `apps/`**: no app manifest carries an Ingress anymore. The only
`ingressClassName: tailscale` resources left in the repo are funnel Ingresses under
`infrastructure/envoy-gateway/overlays/nishir-tailnet/ingress.yaml` (flux receivers,
matrix) used as funnel entry points. The diagram below shows the shape every app
now uses.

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

### Current Serving Census

The `apps/` census below is authoritative. It counts resource files, not annotations:

| State | Count | Apps |
| ----- | ----- | ---- |
| **Gateway API + Tailscale L4** — per-app `GatewayClass`/`Gateway`/`EnvoyProxy` | 23 | `authelia`, `automata`, `bazarr`, `blocky`, `copyparty`, `forgejo`, `gitea-mirror`, `honcho`, `immich`, `inference`, `jellyfin`, `llama-cpp`, `lldap`, `maintainerr`, `metatube`, `prowlarr`, `qbittorrent`, `seerr`, `synapse`, `syncthing`, `vaultwarden`, plus the `servarr/*` and `mautrix/*` families which each own one Gateway per sub-app |
| **Served through the `inference` Gateway** — no own Gateway | 1 | `halogen-flash` (an `AIServiceBackend`/`Backend` behind the `inference` `AIGatewayRoute`) |
| **No public serving** — internal, DB, cache, batch | 11 | `authelia-postgres`, `authelia-valkey`, `blackbox`, `blocky-valkey`, `grafana-image-renderer`, `honcho-deriver`, `honcho-postgres`, `immich-ml`, `immich-postgres`, `immich-valkey`, `qbittorrent-cleanup` |

> Migration is **nishir-only**. `shana` has no `external-dns` or Cloudflare
> issuer — its `clusterissuer.yaml` is self-signed/internal — and it carries no
> app overlays, so nothing user-facing is served there. Each migrated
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
  `vpa.yaml`, and `pvc.yaml` as needed. Legacy `Ingress` manifests were removed
  with the Gateway API migration; serving resources live in the overlays.
- `apps/<app>/components/` — optional Kustomize components such as `tls/`.
- `apps/<app>/overlays/<cluster>/` — cluster-specific patches, the Gateway-API
  serving resources, and a PVC bound to a Longhorn PV.

Most app bases carry a `vpa.yaml`; `automata`, `blocky`, `inference`,
`qbittorrent-cleanup`, and `shana` run without one — the VPA controller must be
present wherever a `vpa.yaml` exists.

### `infrastructure/` Infrastructure Pattern

One directory per operator. `base/` holds `helmrepo.yaml`, the `*hr.yaml`
`HelmRelease`, `ns.yaml`, and, where the deployment benefits from it, a
`vpa.yaml` (dropped on the vmagent Deployment in #3581 — the VPA controller
must be present only where a `vpa.yaml` exists; the victoria-metrics VPAs live
in the nishir overlays since d0c987c). `components/monitoring/` adds scrape
config. Serving-relevant operators:

| Operator | Chart / version | Namespace | Role |
| -------- | --------------- | --------- | ---- |
| `envoy-gateway` | `gateway-helm` `v1.9.0` | `envoy-gateway-system` | Envoy Gateway control plane, and it wires the ai-gateway xDS hook |
| `envoy-ai-gateway` | ai-gateway `1.3.0` | `envoy-ai-gateway-system` | Inference extension as an ext-proc filter bundle |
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
- `configs/envoy-gateway/base/clienttrafficpolicy.yaml` — a `hsts`
  `ClientTrafficPolicy` in each Gateway namespace (`shikanime`,
  `monitoring-system`, `flux-system`, `longhorn-system`) adds
  `Strict-Transport-Security: max-age=31536000` to every Gateway response
  (#3607). The `inference` Gateway is claimed by a dedicated `inference`
  `ClientTrafficPolicy` (`apps/inference/overlays/nishir/clienttrafficpolicy.yaml`)
  which carries the same fleet-standard header (#3660).
- `configs/tailscale/overlays/nishir/rbac.yaml` — the least-privilege slice for
  the automata gateway: `ClusterRole automata` is cluster-wide read-only (core
  incl. persistentvolumes, apps, batch, autoscaling, networking, Gateway API,
  Flux CRDs, metrics, kubevirt.io, longhorn.io, cluster.x-k8s.io) and a
  `kube-system` `Role` adds pod exec/attach/create/delete for debug probes,
  both bound to the `tailscale:automata` Group (#3621, #3624; read scope
  widened by #3944).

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
| `nishir` | Gateway API + Tailscale L4 + Cloudflare | autoscaler, cdi, cert-manager, cluster-api, cnpg, descheduler, envoy-gateway, envoy-ai-gateway, external-dns, flux-operator, gatekeeper, grafana-operator, kubevirt, longhorn, local-path-provisioner, node-feature-discovery, tailscale, trust-manager, victoria-logs, victoria-metrics |
| `shana` | envoy-gateway present, no app overlays, no external-dns | autoscaler, cert-manager, cluster-api, gatekeeper, grafana-operator, local-path-provisioner, tailscale, trust-manager, victoria-logs, victoria-metrics |

`nishir` carries the heavier capability set: AI gateway, kubevirt, longhorn,
and external-dns. `shana` is the lighter node: it runs the platform operators
but serves no user-facing apps.

## Cross-Cutting Platform Services

- **TLS / trust:** cert-manager with `studio-shikanime` Cloudflare DNS-01 for
  public and the `nishir` CA for internal, plus a trust-manager `Bundle` distributing
  the CA across workloads and Gateway `BackendTLSPolicy`.
- **Serving:** Envoy Gateway with Gateway API is primary for every public app.
  Tailscale is the L4 transport behind it. The legacy Tailscale Ingress is gone
  from `apps/`; only funnel Ingresses remain under `infrastructure/envoy-gateway`.
- **Storage:** Longhorn provides the storage classes, settings, and recurring
  jobs. Snapshot and backup cadences are bound to storage classes through
  provision-time group labels instead of a per-volume roster: the four policy
  classes `longhorn-standard` (SSD, x2 replicas), `longhorn-transient` (burst
  ingest, x2), `longhorn-capacity` (cold bulk tier, x1) and `longhorn-ephemeral`
  (reclaimPolicy Delete, re-fetchable churn) each select the `default` group plus
  their own class group via `recurringJobSelector`; `longhorn-scratch` carries no
  recurring jobs. `hourly-snapshot` (retain 24) covers `standard` only;
  `every-6-hour-snapshot` (retain 4) covers `ephemeral`, `transient` and
  `capacity` — a day of recovery points at a quarter of hourly's layer count.
  Backups: `daily-backup` (retain 7) and `weekly-backup` (retain 4) on
  `standard` + `capacity`, `transient-backup` (retain 1) on `transient`. Housekeeping
  on `default` plus the backup-carrying `capacity`, `standard` and `transient`
  groups: daily `snapshot-cleanup` at 05:00 purging removable and system snapshots
  so backup-source layers stay inside the retention window (`ephemeral` is
  snapshot-only and intentionally uncovered), plus a weekly filesystem-trim. Canonical definitions:
  [`configs/longhorn/base/recurringjob.yaml`](https://github.com/shikanime-labs/manifests/blob/main/configs/longhorn/base/recurringjob.yaml)
  and
  [`configs/longhorn/base/storageclass.yaml`](https://github.com/shikanime-labs/manifests/blob/main/configs/longhorn/base/storageclass.yaml).
- **Scheduling priority:** two PriorityClasses in `clusters/nishir/base/priorityclass.yaml`:
  `inference-critical` (value 1e9) covers inference serving, halogen-flash and
  llama-cpp embeddings, ranked above general services so a GPU replica can take
  its node back from them; `shikanime-critical` (value 5e8) covers cluster-critical
  user-facing services, authelia SSO and blocky DNS, which preempt regular
  workloads so authentication and DNS resolution survive node pressure.
- **Observability:** VictoriaMetrics + VictoriaLogs + Grafana, exposed over
  Tailscale. Grafana runs a single replica on ephemeral storage (its SQLite
  backend cannot back more than one replica until a Postgres backend lands);
  vmagent, vmalert and kube-state-metrics run two replicas each.
- **Inference:** the `apps/inference/` Gateway carries the Envoy AI Gateway
  `AIGatewayRoute`s in `apps/inference/base/aigatewayroute.yaml`: nine route
  objects carrying 23 rules, each rule selected by the `x-ai-eg-model` header.
  `default` is the `.*` catch-all to nous at priority 0 and openrouter at 1.
  `qwen`, `z-ai`, `google`, `openai`, `deepseek`, `mistral` and `meta` carry
  the per-provider models, each mapping to the provider's native name via
  `modelNameOverride` and its own provider backend at priority 0 —
  `halogen-flash` for `qwen/qwen4-35b-a3b`, `llama-cpp` for the embeddings
  model, `hetzner`, `z-ai`, `google`, `openai`, `deepseek`, `mistral`, `meta` —
  with nous and openrouter as the priority 1 and 2 fallbacks. `shikanime/auto`
  goes to halogen-flash at priority 0 and to two z-ai models at 1 and 2.
  Everything unmatched falls through to nous then openrouter. Retries are not in
  the route file: `apps/halogen-flash/base/backendtrafficpolicy.yaml` carries
  `numRetries: 2` for the `qwen` and `shikanime` HTTPRoutes, with a second
  policy in the nishir overlay.
  `apps/llama-cpp/*` runs the embedding
  pool (`qwen/qwen3-embedding-4b`, Q6_K quant) as a single-replica llama.cpp
  server, node-affinity-pinned to an AMD-GPU inference node with a 10G-network
  preference. Exposed over Tailscale BYOD L4 to preserve mTLS client certs
  end-to-end.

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
