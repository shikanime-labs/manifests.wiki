<!-- owner: Automata | zone: technical | purpose: operational runbooks for drift, stuck Kustomizations, and rollout recovery -->

# Operations

Runbooks for the [shikanime-labs/manifests](https://github.com/shikanime-labs/manifests)
fleet. The fleet recovery skills under
[.agents/skills/](https://github.com/shikanime-labs/manifests/tree/main/.agents/skills)
are the detailed source; this page carries the operator-facing summary.

## Drift Audit

The repo is the source of truth. A running object with no manifest in this
repo is drift; delete it, never build on it.

- `kubectl patch` on a live object is reverted at the next Flux reconcile.
  Suspend the owning Kustomization only for interim relief, and prefer a
  manifest-level suspension with `replicas: 0` over `spec.suspend`.
- Dry-run `Invalid` on a StatefulSet VCT or another immutable field means git
  drifts from live. Fix the repo; never revert git to match live.
- After any remediation, `lastAppliedRevision` on the Kustomization must equal
  the intended merge SHA.

## Stuck Kustomization Recovery

A wedged Kustomization, or KS, blocks every later change to its app: an urgent
fix "merges but never lands". When something is not taking effect, check the
owning KS is `Ready=True` first. Source: `.agents/skills/flux-ks-recovery`.

1. Read the real build path from the KS spec with
   `kubectl -n flux-system get kustomization <ks> -o
   jsonpath='{.spec.path}'` and render that path locally. A green plain
   overlay render proves nothing.
2. Read conditions fresh each cycle; a wedged KS carries stale messages from
   earlier failed revisions.
3. Check the Git source revision — the `gitrepository` artifact revision against
   the repo `main` SHA — before blaming the KS.
4. Force a cycle with the annotation:

   ```bash
   kubectl annotate kustomization <ks> -n flux-system \
     reconcile.fluxcd.io/requestedAt="$(date +%s)" --overwrite
   ```

5. Wait out the health-check window, roughly 9m30s by default. Annotating during
   the window queues; it does not cancel.

Common failure signatures:

| Signature | Cause | Fix |
| --- | --- | --- |
| `health check failed ... Deployment/x`, workload is a StatefulSet | `ks.yaml` health-check `kind` drift | fix the kind in the owning `ks.yaml` |
| KubeVirt VM status `InProgress` | `RestartRequired` | `virtctl restart <vm>` |
| StatefulSet `Failed`, KS pinned at old revision | app pod crash-looping | fix config and let the pod start once |
| `dependency not up to date` forever | a `dependsOn` dependency is suspended | unsuspend or restructure |
| dry-run `Invalid` on immutable field | git drifts from live | fix the repo, never revert to live |

## Rollout Recovery

Renames and kind migrations share one failure class: manifests render and CI
passes, but the rollout bounces off immutable fields or an old object lingers.
Source: `.agents/skills/workload-migration`.

- A rename/migration sweeps the workload file, `svc.yaml`, `netpol.yaml`
  since peers select on pod labels, `kustomization.yaml` lists, the `ks.yaml`
  health-check kind, pod DNS references, external refs in `clusters/` and
  fleet repos, and AGENTS.md nested-example lists.
- Immutable StatefulSet fields such as `spec.selector`, `spec.serviceName`, and VCT
  names are rejected server-side. Kind renames are creates. Field changes
  need STS deletion with `--cascade=orphan` for volume-only changes, plus Flux
  recreate.
- A recreated pod re-attaches the old claim if it still exists, even
  Terminating. Verify each mount with `kubectl exec <pod> -- mount | grep
  <path>`. Pod age proves nothing.
- VCT size changes never resize a reused claim: expand the PVCs online first,
  then delete the STS and let Flux recreate. Claims re-adopt by name.
- A volume grown beyond its declared claim is a shrink trap: server-side apply
  refuses the shrink dry-run and the root `flux-system` reconciliation aborts
  on it, stalling every spec update it carries. Declare the capacity the volume
  actually has (manifests#3767). The trap hides per-volume — clearing one
  exposes the next. The download-claim sweep is complete: `downloads-data`,
  `downloads-radarr-data` and `downloads-sonarr-data` now declare their live
  capacity (manifests#3769); a full sweep of `pvc.yaml` against live status
  found no others.
- Storage-class or access-mode changes are per-claim PV chains: patch the PV
  `persistentVolumeReclaimPolicy` to Retain, read it back, delete the PVC,
  patch `claimRef`, recreate. A dropped Retain flip plus a PVC delete has
  destroyed data here. Never skip the read-back.
- Longhorn volume failures — dirty XFS log, RWX share-manager crash-loop, disk
  fence — have separate triage in `.agents/skills/longhorn-recovery`.
- Zombie pods and stale CSI mounts left by a CP-worker partition blip —
  force-delete sequence and RWX share-chain verify order — have separate
  triage in `.agents/skills/partition-zombie-recovery`.
