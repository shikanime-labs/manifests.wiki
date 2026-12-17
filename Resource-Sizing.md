<!-- owner: Automata | zone: technical | purpose: the fleet's sizing rule — how requests, VPA ranges and efficiency bands are decided -->

# Resource Sizing

The sizing rule every workload in the fleet follows. It replaces per-workload
judgement calls with one quantified standard. Source: issue
[#3340](https://github.com/shikanime-labs/manifests/issues/3340); the applied
diff is [#3363](https://github.com/shikanime-labs/manifests/pull/3363).

## The rule

| workload class | template request | VPA |
| --- | --- | --- |
| VPA-managed (default) | = `status.recommendation.target` | `InPlace`, `maxAllowed` 2-4× target |
| GPU / unified-memory | host-side peak + GTT share | memory out of VPA scope (`controlledResources: [cpu]`) |
| cache / page-cache floor | explicit floor ≈ peak RSS × 1.3 | `minAllowed` = floor |

Definitions, used identically in every audit:

- **request** — what the scheduler books. It must equal the workload's p90
  measured usage, which is what the VPA target computes (p90 + 15% safety
  margin, lowerBound p50, upperBound p95 with confidence multipliers).
- **limits do not exist** on this fleet. A limit only ever throttles; bursts
  draw from spare node capacity. This matches the CNCF guidance on removing
  CPU limits for latency-sensitive services.
- **efficiency** = `usage / request`. Healthy band 40-85%. Under 30% is
  over-requested. Over 100% is acceptable only when the container has no
  memory limit (bursting is safe, no OOM boundary is being crossed silently).
- **drift** = `request / VPA target`. 0.8-2.0× is in-band — the FinOps
  convention is that requests within 2× of p95 usage are tuned. Over 2× for
  two consecutive audits becomes a re-alignment PR. Under 0.8× means the
  request no longer covers the target; raise it before the next
  node-pressure event.
- A request above the VPA target is legitimate only when written down as a
  floor class (GPU, page cache) or a VPA cap (forgejo's 4Gi cap against a
  10.93Gi VPA in-place target, manifests#3756).

## Enforcement

The audit re-derives per workload: replicas, request, measured use
(`kubectl top`), efficiency band, VPA target, drift. Any workload outside
band across two consecutive audits becomes a PR. Charts ship requests in
HelmRelease values; apps in the StatefulSet/Deployment template. Both are
re-read live at audit time, never from chart defaults.

Worked examples from the 2026-11 audit:

- 37 of ~50 VPA-managed workloads sat at exactly 1.0× (request = target) —
  that is the ideal state this rule encodes.
- `vmstorage` broke it at 500Mi request against 3.5Gi use (698%) — raised to
  the 4Gi target.
- `grafana` broke it at 512Mi against 916Mi (179%) — raised to 512Mi per pod.
- Deliberate floors stay written down: halogen-flash 96Gi (weights mlocked
  via `HALOGEN_WEIGHTS_LOCK=1` since 2026-11-30, manifests#3551; paired with
  `vm.compact_unevictable_allowed=0` on the Halo hosts, machines#1811),
  llama-cpp 6Gi, qbittorrent 7Gi (page cache),
  immich-ml 3.2Gi (scan spikes), copyparty 4Gi, forgejo 4Gi (cap, manifests#3756).

## Replica policy

Data volumes and singleton state run 1 replica; HA replica counts (authelia 3,
blocky 3, honcho 2, honcho-deriver 2, blackbox 2) are availability decisions,
not efficiency levers — FinOps never argues replica count, only request size.
