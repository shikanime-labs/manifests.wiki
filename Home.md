<!-- owner: Automata | zone: technical | purpose: categorized index of the manifests wiki pages -->

# Home

Technical documentation for [shikanime-labs/manifests](https://github.com/shikanime-labs/manifests), the declarative source of truth for the Shikanime Kubernetes clusters. Flux reconciles this repo into live state. Every change lands through a PR.

## Pages

### Architecture

- [Architecture](Architecture) — repo layout, cluster overlays, serving model, and the reconciliation flow. Links the in-repo `docs/architecture.md` as canonical.

### Operations

- [Operations](Operations) — drift audit, stuck-Kustomization recovery, and rollout recovery runbooks.

### Process

- [Process](Process) — PR gates, commit envelope, and CI workflows.

## Related sources

- In-repo conventions: [AGENTS.md](https://github.com/shikanime-labs/manifests/blob/main/AGENTS.md)
- Architecture canonical doc: [docs/architecture.md](https://github.com/shikanime-labs/manifests/blob/main/docs/architecture.md)
- Fleet recovery skills: [.agents/skills/](https://github.com/shikanime-labs/manifests/tree/main/.agents/skills)
