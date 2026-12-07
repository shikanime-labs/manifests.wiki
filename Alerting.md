<!-- owner: Automata | zone: technical | purpose: Summary of the fleet-specific VMRule catalog, linking to the canonical doc. -->

# Alerting

Beyond per-chart alerts, the fleet carries its own `VMRule` groups for
failure classes only this fleet exhibits:

- **comin deploy state** — build/deploy failures, suspension, and the
  scraper-gone blind spot that once hid a two-week builder wedge.
- **node-local DNS** — the forward plugin never recovers a broken upstream on
  its own; the alert exists because nothing self-heals.
- **restart pressure** — restart storms and slow crashloops that keep
  reporting Ready, i.e. hide behind a green surface.
- **node resolver health** — per-node `systemd-resolved` probes that catch
  node-level breakage while in-cluster DNS stays green.
- **Longhorn** — orphaned detached/released volumes (runbook in
  `docs/longhorn-orphan-reclaim.md`) and a `vlogs`-based snapshot integrity
  check whose known cause is a purge/coalesce race, not real corruption.

Every rule's condition, triage action, source file, and incident references:
[docs/fleet-alerting.md](https://github.com/shikanime-labs/manifests/blob/main/docs/fleet-alerting.md).
