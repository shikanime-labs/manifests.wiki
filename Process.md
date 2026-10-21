<!-- owner: Automata | zone: technical | purpose: PR gates, commit envelope, and CI workflows for contributing to manifests -->

# Process

How a change lands in [shikanime-labs/manifests](https://github.com/shikanime-labs/manifests).
Full convention reference: [AGENTS.md](https://github.com/shikanime-labs/manifests/blob/main/AGENTS.md).

## PR gates

- Branch fresh off `origin/main`; rebase before submitting.
- Verify with `kustomize build` before shipping. For fleet-wide changes, build
  every directory containing a `kustomization.yaml`.
- PR bodies follow the template (`.github/PULL_REQUEST_TEMPLATE.md`): a `Why`
  section, a `What` section (one-line summary, then delivered scope), and a
  `References` section with full issue URLs.
- CI runs on every non-draft PR to `main` (`.github/workflows/integration.yaml`):
  the Nix workflow (`nix flake check`, package builds, Cachix push) and the
  Skaffold workflow (build and render every profile, upload the manifest
  artifact).
- `main` is protected by the Landing protections ruleset: required approving
  review and code-owner review (`.github/CODEOWNERS`). Changes land via PR,
  never direct push.
- Squash-merge after checks pass: `gh pr merge N --squash --admin`; reset
  local `main` to `origin/main` afterwards.
- Comment commands on PRs (`.github/workflows/commands.yaml`): `.backport`,
  `.close`, `.rebase`, `.run`, executed by the operator GitHub App.
- Stack workflow: `gh stack init` / `add` / `submit` / `rebase` / `merge` for
  stacked PRs. Never `gh pr merge` a stacked PR and never force-push stack
  branches.

## Commit envelope

- Plain-text capitalized title, no conventional-commit prefix. The `gitlint`
  commit-msg hook enforces it locally.
- Body labels: `Design:`, `Related:`, `Closes #`. Wrap Markdown at 80 columns.
- Required trailers (gitlint rejects a commit without `Signed-off-by`):

  ```
  Signed-off-by: Shikanime Deva <william.phetsinorath@shikanime.studio>
  Co-authored-by: Automata <automata@shikanime.studio>
  ```

- Run `nix fmt` (treefmt) before shipping; the tree is format-clean and a run
  is a no-op. Re-encrypt a `.enc.yaml` with `sops` after the formatter
  re-indents it, otherwise its MAC no longer verifies.
- Never commit a decrypted secret output; change the encrypted `*.enc.*`
  source instead.

## Environment

The repo ships `.envrc` for direnv: `direnv allow` once, and the Nix flake dev
shell loads on every directory change. Without direnv, run `nix develop`.
