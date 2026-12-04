<!-- owner: Automata | zone: technical | purpose: PR gates, commit envelope, and CI workflows for contributing to manifests -->

# Process

How a change lands in [shikanime-labs/manifests](https://github.com/shikanime-labs/manifests).
Full convention reference: [AGENTS.md](https://github.com/shikanime-labs/manifests/blob/main/AGENTS.md).

## PR Gates

- Branch fresh off `origin/main`; rebase before submitting.
- Verify with `kustomize build` before shipping. For fleet-wide changes, build
  every directory containing a `kustomization.yaml`.
- PR bodies follow the template at `.github/PULL_REQUEST_TEMPLATE.md`: a `Why`
  section, a `What` section with a one-line summary and then the delivered scope, and a
  `References` section with full issue URLs.
- CI runs on every non-draft PR to `main` through `.github/workflows/integration.yaml`.
  It runs the Nix workflow with `nix flake check`, package builds, and Cachix push,
  plus the Skaffold workflow to build and render every profile and upload the manifest
  artifact.
- `Check enc plaintext` (`.github/workflows/secrets.yaml`) fails any change that
  leaves a plaintext secret-shaped value inside a `*.enc.yaml` file. The check is
  `scripts/check-enc-plaintext.sh`, self-tested with a fixture on every run.
- `main` is protected by the Landing protections ruleset: required approving
  review and code-owner review in `.github/CODEOWNERS`. Changes land via PR,
  never direct push.
- Squash-merge after checks pass: `gh pr merge N --squash --admin`; reset
  local `main` to `origin/main` afterwards.
- Stacked PRs: each PR is based on `main` and landed individually with
  `gh pr merge N --squash --admin` in dependency order (base first). Never
  force-push.
- Bot-authored PRs: the reviewer takes the lead. The bot author never acts on
  review comments, so apply the verdict at review time — merge clean PRs, fix
  or close broken ones — instead of commenting and waiting.

## Commit Envelope

- Plain-text capitalized title, no conventional-commit prefix. The `gitlint`
  commit-msg hook enforces it locally.
- Body labels: `Design:`, `Related:`, `Closes #`. Wrap Markdown at 80 columns.
- Required trailers. Gitlint rejects a commit without `Signed-off-by`:

  ```
  Signed-off-by: Shikanime Deva <william.phetsinorath@shikanime.studio>
  Co-authored-by: Automata <automata@shikanime.studio>
  ```

- Run `nix fmt` under treefmt before shipping. The tree is format-clean and a run
  is a no-op. Re-encrypt a `.enc.yaml` with `sops` after the formatter
  re-indents it, otherwise its MAC no longer verifies.
- Never commit a decrypted secret output; change the encrypted `*.enc.*`
  source instead.

## Environment

The repo ships `.envrc` for direnv: `direnv allow` once, and the Nix flake dev
shell loads on every directory change. Without direnv, run `nix develop`.
