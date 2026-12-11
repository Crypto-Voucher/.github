# Crypto-Voucher / .github

Org-wide defaults for the **Crypto-Voucher** GitHub organization. GitHub
automatically picks up the contents of this repo as fallbacks for every
other repo in the org.

## What lives here

### PR templates

| File                                  | When                                         |
|---------------------------------------|----------------------------------------------|
| `pull_request_template.md`            | **Default** — auto-applied to every new PR. Use for Jira-linked work. |
| `PULL_REQUEST_TEMPLATE/chore.md`      | Hotfixes, dependency bumps, docs, refactor — anything without a Jira task. Pick via URL param. |

To open a PR with the `chore` template, append `?template=chore.md` to the
new-PR URL, e.g.:

```
https://github.com/Crypto-Voucher/<repo>/compare/master...feature-branch?template=chore.md
```

A repo can override either by adding its own `.github/pull_request_template.md`
or `.github/PULL_REQUEST_TEMPLATE/*.md`.

### `workflows/*.yml`

Reusable workflows (declared with `on: workflow_call`) that service repos
invoke from their own thin wrappers:

| File                   | Purpose                                                          |
|------------------------|------------------------------------------------------------------|
| `pr-compliance.yml`    | Branch naming (`CV-\d{4,5}`) + PR description sections check     |
| `code-quality.yml`     | Node lint + unit tests (`.nvmrc` for version, npm by default)    |
| `sast.yml`             | SonarQube scan; separate Sonar projects for the default branch, other branches and PRs |
| `security-build.yml`   | Trivy FS + config + image scan, CycloneDX SBOM upload to Dependency-Track |
| `deploy.yml@v1`           | Build → push to ECR+GHCR → `helm upgrade` on EKS → Telegram notify (legacy) |
| `deploy.yml@v2`        | Build → push to ECR+GHCR → image summary → Slack `#ci-builds`; deployment is promoted manually by GitOps |
| `terraform.yml`        | IaC repos: plan on PR (sticky comment per root), apply on merge to the default branch |

Inputs and required secrets/variables for each workflow are documented in
header comments inside the file. The corresponding service-repo wrapper
templates live in
[`Crypto-Voucher/github_iac`](https://github.com/Crypto-Voucher/github_iac/tree/master/templates/service-repo).

### `terraform.yml`

Used by the IaC repos (`github_iac`, `gmc_iac`, `jit_access_iac`,
`security_iac`, `old_iac`). Each repo lists its Terraform roots in its
wrapper; the workflow plans the roots a PR touches with a read-only role and
comments the plan, and after merge re-plans and applies them with the apply
role inside the `production` environment. Roots marked `"apply": false` are
plan-only. The required check is `terraform / status`. Inputs, root fields and
the role contract are documented in the header of the file; the roles
themselves are defined in `gmc_iac/ci-terraform-roles`.

### `sast.yml`

SonarQube Community Edition has no branch analysis, so each scan replaces the
previous result of its project. The workflow picks the project by what
triggered the scan, so the default-branch project only ever shows the default
branch:

| Trigger                       | Project key          | Project name               |
|-------------------------------|----------------------|----------------------------|
| push to the default branch    | `<repo>`             | `Cv Api`                   |
| push to another branch        | `<repo>-<branch>`    | `Cv Api (stage)`           |
| pull request to `<base>`      | `<repo>-pr-<base>`   | `Cv Api (PR to master)`    |

A PR project holds the last scanned PR to that base; its analysis version
(`PR#<number>_<branch>`, Activity tab) says which one. Projects are created on
the first scan, so the CI `SONAR_TOKEN` needs the *Create Projects* permission.

### Runners

Every reusable workflow except `deploy.yml` takes a `runs_on` input (JSON list
of labels). Since `v2.6` it defaults to the self-hosted CI pool
`["self-hosted", "linux", "x64", "ci"]`: ephemeral spot instances from
[`gmc_iac/github-runners-v2`](https://github.com/Crypto-Voucher/gmc_iac/tree/master/github-runners-v2),
one job per instance, no AWS permissions. `deploy.yml` keeps its
`eks-access` + environment labels, which the `deploy-stage`/`deploy-prod`
pools serve. To fall back to GitHub-hosted runners for one repo:

```yaml
jobs:
  sast:
    uses: Crypto-Voucher/.github/.github/workflows/sast.yml@v2.6
    with:
      runs_on: '["ubuntu-latest"]'
    secrets: inherit
```

## Versioning

Service repos pin reusable workflows to a major tag:

```yaml
uses: Crypto-Voucher/.github/.github/workflows/ci.yml@v1
```

Tagging convention:

- `vX.Y.Z` — immutable specific release. Created on every push to `master`
  that changes a workflow.
- `vX` — mutable, points at the most recent `vX.Y.Z`. Service repos use
  this so they get bug fixes for free without re-pinning.

`vX.Y` and `vX.Y.Z` cannot be moved or deleted (ruleset `release-tags`,
github_iac `repositories/configs/_github.yaml`): the IaC repos run
`terraform.yml@vX.Y` with production roles, so a release tag must keep
pointing at the reviewed commit it was created on. A fix is a new tag.

### Releasing a patch / non-breaking change

```bash
git tag v1.0.1
git tag -f v1 v1.0.1
git push origin v1.0.1
git push origin v1 --force
```

### Releasing a breaking change

```bash
git tag v2.0.0
git tag v2
git push origin v2.0.0 v2
# v1 stays on the last v1.x.y — existing callers keep working until they migrate
```

## Editing workflows

PRs to this repo go through the standard org gate (PR + admin review). Once
merged, **tag immediately** — without a tag bump, no service consumes the
change.

When adding a new input or changing defaults:

- Non-breaking (new optional input, default value tweak that doesn't break
  existing callers) → bump minor (`v1.1.0`), move `v1`.
- Breaking (rename input, remove input, change required input semantics) →
  bump major (`v2.0.0`), do not move `v1`. Update consumer wrapper
  templates in `github_iac/templates/service-repo/` to point at `@v2`.

## Related repos

- **[github_iac](https://github.com/Crypto-Voucher/github_iac)** — Terraform that
  manages this repo's existence, branch protection, teams, and the
  `protected_repos` allowlist of services pinned to these workflows.
- **[infra_charts](https://github.com/Crypto-Voucher/infra_charts)** —
  Helm `microservice` chart that legacy `deploy.yml@v1` pulls from
  `oci://<ecr>/charts/microservice`.
