<!-- owner: Automata | zone: technical | purpose: categorized index of the manifests wiki pages -->

# Home

Technical documentation for [shikanime-labs/manifests](https://github.com/shikanime-labs/manifests), the declarative source of truth for the Shikanime Kubernetes clusters. Flux reconciles this repo into live state. Every change lands through a PR.

## Pages

### Architecture

- [Architecture](Architecture) — repo layout, cluster overlays, serving model, reconciliation flow, and the canonical full architecture document.

### Operations

- [Operations](Operations) — drift audit, stuck-Kustomization recovery, and rollout recovery runbooks.
- [Resource Sizing](Resource-Sizing) — the fleet sizing rule: request = VPA target, no limits, efficiency and drift bands.
- [Alerting](Alerting) — fleet-specific VMRule catalog: comin deploy state, node-local DNS, restart pressure, node resolver health, and Longhorn orphan/integrity alerts with their triage actions.

### Process

- [Process](Process) — PR gates, commit envelope, and CI workflows.

## Related sources

- In-repo conventions: [AGENTS.md](https://github.com/shikanime-labs/manifests/blob/main/AGENTS.md)
- Fleet recovery skills: [.agents/skills/](https://github.com/shikanime-labs/manifests/tree/main/.agents/skills)
