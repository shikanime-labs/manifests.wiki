<!-- owner: Automata | zone: technical | purpose: repo architecture overview; in-repo docs/architecture.md is canonical -->

# Architecture

This wiki page summarizes the architecture. The canonical document is
[`docs/architecture.md`](https://github.com/shikanime-labs/manifests/blob/main/docs/architecture.md)
in the repo. The wiki page never overrides it; changes to architecture land in
the repo first.

## What the repo is

[shikanime-labs/manifests](https://github.com/shikanime-labs/manifests) is the
declarative source of truth for the Shikanime Kubernetes clusters. Flux
reconciles the manifests into live state. Kustomize composes per-cluster
variants from shared bases. Nothing in a cluster is hand-edited; every change
flows through a PR.

## Repository layout

The tree separates what runs an app, what the platform provides, and how
operators are installed. Files are YAML. Within each tree, every manifest file
is named `<short-kube-resource-name>.yaml` (for example `sts.yaml`, `svc.yaml`,
`vpa.yaml`, `hr.yaml`, `netpol.yaml`).

| Directory | Role |
| --- | --- |
| `apps/` | Application workloads. One directory per app. |
| `infrastructure/` | Per-operator platform deployments, mostly Flux `HelmRelease`. |
| `configs/` | Global operator-dependent config not tied to one app. |
| `modules/` | Reusable Kustomize/Terraform modules shared across trees. |
| `clusters/` | Entrypoints composing cluster base + components + app overlays. |
| `bootstraps/` | Out-of-band controller/operator installation (Flux `HelmChart`). |

Each app follows `apps/<app>/base/` + `components/` + `overlays/<cluster>/`.
Every app base carries a `vpa.yaml`; the VPA controller must be present.
Secrets use the `*.enc.*` pattern with SOPS field-level `encrypted_regex`
rules from `flake.nix`; Flux decrypts them at reconcile time.

## Clusters and overlays

Two clusters, both built through the `tailnet` overlay
(`clusters/<cluster>/overlays/tailnet/`):

| Cluster | Capability | Distinct components |
| --- | --- | --- |
| `nishir` | Gateway API + Tailscale L4 + Cloudflare | autoscaler, cert-manager, cluster-api, descheduler, envoy-gateway, envoy-ai-gateway, external-dns, gatekeeper, kubevirt, longhorn, lws, node-feature-discovery, tailscale, trust-manager, victoria-logs, victoria-metrics |
| `shana` | Legacy Tailscale Ingress | autoscaler, cert-manager, cluster-api, gatekeeper, tailscale, trust-manager, victoria-logs, victoria-metrics |

Each `Kustomization` in the cluster `ks.yaml` maps one app overlay path
(`path: ./apps/<app>/overlays/<cluster>-tailnet`), carries SOPS decryption, and
declares `dependsOn` on the infrastructure Kustomizations it needs. Hostnames
split by overlay: `overlays/nishir/` carries `*.i.shikanime.studio` only;
`overlays/nishir-tailnet/` carries `*.taila659a.ts.net` only.

## Serving model

The org migrates primary ingress from Tailscale Ingress
(`ingressClassName: tailscale`) to Gateway API (Envoy Gateway + EnvoyProxy),
with Tailscale demoted to an L4 `loadBalancerClass` on the Envoy data plane.
Public certificates come from cert-manager (Let's Encrypt DNS-01 via
Cloudflare) and external-dns publishes records. A migrated app owns four
resources in its `overlays/<cluster>-tailnet/`: `gatewayclass.yaml`,
`gateway.yaml`, `httproute.yaml`, and `envoyproxy.yaml`. The migration is
nishir-only; `shana` stays on legacy Tailscale ingress. Details and the
current migration census live in the canonical doc.

## Reconciliation flow

1. A PR merges to `main`.
2. Flux source-controller picks up the new `GitRepository` artifact.
3. kustomize-controller builds `clusters/<cluster>/overlays/<overlay>/`.
4. helm-controller applies `infrastructure/` `HelmRelease`s.
5. Dependency order: envoy-gateway and envoy-ai-gateway first, then
   config-cert-manager, then external-dns.

## Cross-cutting services

- TLS/trust: cert-manager issuers plus a trust-manager `Bundle`.
- Serving: Envoy Gateway primary; Tailscale is the L4 transport behind it.
- Storage: Longhorn storage classes and recurring jobs.
- Observability: VictoriaMetrics + VictoriaLogs + Grafana, exposed over
  Tailscale.
- Inference: `apps/llama-cpp/` router workloads behind an Envoy AI Gateway
  `AIGatewayRoute`, exposed over Tailscale BYOD L4 to keep mTLS client certs
  end to end.

## Secrets

SOPS encrypts only selected fields, never whole files. Per-app
`encrypted_regex` rules in `flake.nix` name the keys that become ciphertext.
Encrypted files use the `*.enc.*` pattern and live in a subfolder named after
the secret. Never commit a decrypted output.
