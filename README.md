# workflows

Shared reusable GitHub Actions workflows for IUCLabs repos. Every third-party
action is pinned by commit SHA; Dependabot bumps them weekly.

| Workflow | What it does |
|---|---|
| `pre-commit.yml` | `uvx pre-commit run --all-files`, or [prek](https://github.com/j178/prek) |
| `actions.yml` | `lint` (actionlint, with shellcheck on `run:` blocks) and `audit` (zizmor) |
| `go-ci.yml` | `lint` (go vet, optional golangci-lint), `test` (optional coverage gate) and `build` jobs |
| `terraform.yml` | `fmt`, `tflint`, `validate`, a lock-free terragrunt `plan`, and `apply` on push to the default branch, queued per repo |
| `kustomize-diff.yml` | `kustomize build` of every root at the PR base and head, diffed per resource into a job summary, an artifact and one sticky PR comment |
| `release-goreleaser.yml` | goreleaser release: whatever `.goreleaser.yml` builds (RPMs, raw binaries), checksums signed via the Vault gpg engine, and (unless `image: false`) the `ghcr.io/iuclabs/<repo>:<tag>` image |
| `release-vault-plugin.yml` | Deprecated, removed in v0.2.0: wrapper that calls `release-goreleaser.yml` |
| `release-terraform-provider.yml` | goreleaser release, then PUTs the linux_amd64 zip to the artifactapi `terraform-unkin` registry |
| `release-go-image.yml` | ko build of `ghcr.io/iuclabs/<repo>:<tag>`, then moves `latest` |
| `container-image.yml` | `docker build` per `distros/<distro>/` from its `distro.env`; on `v*` tags `docker push` to the artifactapi docker registry |

The goreleaser release workflows log in to Vault at
`https://vault.service.consul:8200` via `jwt/github/iuclabs`. They expect the
caller's `.goreleaser.yml` to keep `release: {use_existing_draft: true, mode:
keep-existing}`, so `make patch|minor|major` drafts the release and the tag
push fills and publishes it.

Every workflow takes a `runs_on` string input (runner label) used by all of its
jobs: `ubuntu-latest` for CI workflows, `iuclabs-release` for release ones,
`iuclabs-infra` for terraform ones and `iuclabs-build` for `container-image.yml`.

## Caller job ids

Checks from a reusable workflow render as `<caller job id> / <callee job id>`.
Use these caller job ids so every repo reports the same names; those names are
what branch protection requires.

| Caller job id | Uses | Checks rendered |
|---|---|---|
| `ci` | `pre-commit.yml` | `ci / pre-commit` |
| `actions` | `actions.yml` | `actions / lint`, `actions / audit` |
| `go` | `go-ci.yml` | `go / lint`, `go / test`, `go / build` |
| `terraform` | `terraform.yml` | `terraform / fmt`, `terraform / tflint`, `terraform / validate`, `terraform / plan`, `terraform / apply` |
| `kustomize` | `kustomize-diff.yml` | `kustomize / render`, `kustomize / comment` |
| `image` | `container-image.yml` | `image / distros`, `image / build (<distro>)`; tag runs: `image / push (<distro>)` |

## Inputs

### pre-commit.yml

Permissions: `contents: read`.

| Input | Type | Default | Description |
|---|---|---|---|
| `tool` | string | `pre-commit` | `pre-commit` or `prek`, run via `uvx`; prek treats `working_directory` as its project root |
| `runs_on` | string | `ubuntu-latest` | Runner label |
| `working_directory` | string | `.` | Directory holding `.pre-commit-config.yaml`; hooks still see every file in the repo |
| `python_version` | string | `""` | Python for uv to run pre-commit with; empty uses uv's default |
| `go_version_file` | string | `""` | go.mod or `.go-version` path from the repo root, for hooks that need Go; empty skips setup-go |

### actions.yml

Permissions: `contents: read`. actionlint v1.7.12 and zizmor 1.32.0 are pinned;
`lint` fails if shellcheck is not on the runner. zizmor reports as annotations,
so no `security-events: write`.

| Input | Type | Default | Description |
|---|---|---|---|
| `runs_on` | string | `ubuntu-latest` | Runner label |
| `working_directory` | string | `.` | Directory holding the `.github/` to check |
| `min_severity` | string | `low` | Lowest zizmor severity that fails: `unknown`, `informational`, `low`, `medium`, `high` |
| `zizmor_config` | string | `""` | zizmor config path relative to `working_directory`; empty uses zizmor's discovery |

### go-ci.yml

Permissions: `contents: read`, `pull-requests: read` (lint only-new-issues).

| Input | Type | Default | Description |
|---|---|---|---|
| `runs_on` | string | `ubuntu-latest` | Runner label |
| `working_directory` | string | `.` | Directory holding go.mod |
| `go_vet` | boolean | `true` | Run `go vet ./...` in `lint` |
| `golangci_lint_version` | string | `""` | golangci-lint version; empty skips it |
| `golangci_lint_only_new_issues` | boolean | `false` | Report only issues introduced by the change |
| `test_args` | string | `-count=1 ./...` | Arguments to `go test` |
| `cover_min` | number | `0` | Minimum total coverage percent; 0 disables the gate |
| `cover_exclude` | string | `""` | Extended regex of coverage profile lines left out of the gate |
| `strip` | boolean | `true` | Build with `-trimpath -ldflags="-s -w"` |

### terraform.yml

Permissions: `contents: read`, `id-token: write`, `pull-requests: write`
(only the `plan-comment` job uses it; `plan` has no write access). Output: `applied` (`'true'`
when the apply step ran). Each job installs pinned tofu, terragrunt and tflint
(sha256-checked), exports `env` (after the Vault login), and runs `terragrunt
run --all` per `environments_dir` line.

`apply` runs only when `github.event_name == apply_event` and the ref is
`apply_ref` (default branch when empty); elsewhere it reports skipped. It
needs `validate` and applies without a prior plan. On
`terraform-apply-<repo>`, running applies are never cancelled; at most one is
queued, and a newer queued run replaces an older one. On a run that applies, `fmt`,
`tflint`, `validate` and `plan` are skipped unless `checks_on_apply` is set.

On `pull_request`, one PR comment per terragrunt unit is upserted, titled
`plan: <environments_dir>/<unit>`: the resource changes through the `Plan:`
line as a `diff` block, or `No changes.`. With `plan_comment_no_changes: false`,
a `No changes.` unit gets no new comment, but an existing one is updated. A unit whose plan errors gets
`Plan failed` with a link to the run log, and the job still fails; a unit
that errors and then plans on a terragrunt retry gets its plan. If `init` (or
any step before the plan) fails, every existing comment under an
`environments_dir` gets `Plan failed`. `plan` formats the comments, replacing every
`tf_env` value, `plan_vault_secrets` value and the Vault token with `***`,
and hands them as an artifact to `plan-comment`, which alone holds
`pull-requests: write` and updates only `github-actions[bot]` comments not
written by a newer run. `plan-comment` jobs for one PR, `working_directory`
and `environments_dir` run one at a time; a third run queueing cancels the
older pending one, and the run-id check keeps the newest comment. Comments over 65,536 characters are truncated with a
link to the run log. Without `pull-requests: write` the caller's run fails to
start; formatting or posting errors (e.g. a fork PR's read-only token) only
warn and never fail the plan.

| Input | Type | Default | Description |
|---|---|---|---|
| `runs_on` | string | `iuclabs-infra` | Runner label |
| `working_directory` | string | `.` | Directory holding the terraform/terragrunt tree |
| `environments_dir` | string | `.` | Newline-separated terragrunt dirs, relative to `working_directory` |
| `plan_parallelism` / `apply_parallelism` | number | `4` / `2` | terragrunt `--parallelism` for plan / apply |
| `init_args` | string | `-upgrade` | Arguments after `--` for `init` |
| `plan_args` / `apply_args` | string | `-lock=false` / `""` | Arguments after `--` for `plan` / `apply` |
| `apply_event` | string | `push` | `github.event_name` that applies |
| `apply_ref` | string | default branch | The ref allowed to apply |
| `apply_concurrency_group` | string | `terraform-apply-<repo>` | Concurrency group that serialises applies |
| `checks_on_apply` | boolean | `false` | Also run `fmt`, `tflint`, `validate`, `plan` on a run that applies |
| `download_base` | string | `https://github.com` | Base for `<owner>/<repo>/releases/download/<tag>/<file>` tool downloads; `https://`, no trailing slash |
| `tofu_version`, `terragrunt_version`, `tflint_version` (+ `_sha256`) | string | `1.10.3`, `1.0.3`, `0.62.0` | Tool versions and linux_amd64 checksums |
| `ca_file` | string | `/etc/vault-ca/ca.crt` | Appended to the system bundle, used for the tool downloads, exported as `CA_BUNDLE`, `VAULT_CACERT`, `SSL_CERT_FILE`; empty skips |
| `vault_addr` | string | `https://vault.service.consul:8200` | Exported as `VAULT_ADDR`; also the JWT audience |
| `vault_path` | string | `jwt/github/iuclabs` | JWT auth mount |
| `plan_vault_role` / `apply_vault_role` | string | `""` | Plan / apply Vault role; empty skips the login |
| `plan_vault_secrets` / `apply_vault_secrets` | string | `""` | Plan / apply `hashicorp/vault-action` `secrets` mapping |
| `plan_reachability_urls` | string | `""` | Plan only: newline-separated literal URLs (not expanded, so write the full URL, e.g. `https://vault.service.consul:8200/v1/sys/health`) that must answer with any HTTP status before planning |
| `plan_comment` | boolean | `true` | On `pull_request`, post the plan as one PR comment per unit |
| `plan_comment_no_changes` | boolean | `true` | With `plan_comment`, post a new comment for a unit whose plan is `No changes.`; `false` posts none but still updates that unit's existing comment, so a stale plan is not left behind |
| `env` | string | `""` | Newline-separated `KEY=value` exported before terragrunt; keys match `^[A-Z_][A-Z0-9_]*$` or `TF_VAR_<name>`; each line needs `=`, else the run fails |

Secret `tf_env` takes the same `KEY=value` lines, masked, and reaches only
`plan` and `apply`; with `secrets: inherit` a repo or org secret named `TF_ENV`
fills it. Prefer Vault.

### kustomize-diff.yml

Permissions: callers grant `contents: read` and `pull-requests: write` (only
the `comment` job uses it; `render` has no write access and no secrets).

`render` checks out with `fetch-depth: 2` and adds HEAD's first parent as a
`git worktree` for the base. On `pull_request` HEAD is the merge commit, so
its first parent is the base the PR was merged onto and the diff is exactly
what merging changes; `github.event.pull_request.base.sha` can lag behind the
merge commit's base and would mix base-branch commits into the diff. On other
events the base is the previous first-parent commit, and comments are only
posted on `pull_request` from the same repo. With `base_working_directory`,
that repo dir is the base tree instead.

Each `roots` line is searched for `kustomization.yaml`, `kustomization.yml` or
`Kustomization`; every dir holding one is a root, on either side, and a line
that matches no directory on either side is warned about. Each root is built on both sides with pinned
kustomize (sha256-checked, like yq and helm), with `--enable-helm` and
`--helm-kube-version` only when `enable_helm` is set; exec functions and
alpha plugins stay off. A build that fails or exceeds 5 minutes is retried
once. yq splits the output into one file per resource,
`<group>_<version>_<kind>_<namespace>_<name>.yaml` (empty group for the core
group, so `v1` and `core/v1` stay distinct; empty namespace when
cluster-scoped; every field percent-encoded outside `[A-Za-z0-9.-]`); a name
over 200 bytes becomes its first 180 bytes, `_` and 12 hex digits of its
sha256. A root whose file count differs from its resource count, because two
names still collide, is marked failed. Every `Secret` `data`/`stringData` value and its
`kubectl.kubernetes.io/last-applied-configuration` annotation are replaced by
`sha256:` and 12 hex digits of a hash salted per run, so equal values still
compare equal across base and head; a `data` or `stringData` that is not a map,
or that still holds anything but such hashes after masking, is replaced whole.
Only `Secret` `data`/`stringData` values are masked (keys are not): a value
copied out of them into a non-Secret resource or another field (e.g. by
kustomize `replacements`) shows in the diff. `diff -ruN` then runs per root.

With `enable_helm`, kustomize inflates charts into each kustomization's
`helmGlobals.chartHome` (default `charts/` beside it), so roots that share a
base with `helmCharts` can race on that dir when built in parallel; vendor the
charts into the repo or set `parallelism: 1`.

The body (a hidden marker, a table of changed and failed roots, and one
`<details>` per changed root with a `diff` block) goes to the job summary and, with the full
untruncated `full.diff`, to the `kustomize-diff-<run id>-<key>` artifact
(1-day retention). The body is kept under GitHub's 65,536-character comment
limit, with a pointer to that artifact when diffs are cut. The result is
advisory: a render failure on either side is reported and the job stays green.
kustomize and helm errors can quote Secret values, so a failed root says only
which side failed; its stderr is printed to the `render` job log alone, never
to the summary, artifact or comment. A failed base with a good head shows the
head as all added, and a root that fails on both base and head is listed but
does not count as a change. A tool download or checksum failure fails
`render`, and so does an incomplete render (the render step did not finish, no
roots were found, or a root has no render result), which is reported as
"Render incomplete", never as no changes.

On `pull_request` from the same repo, `comment` upserts one comment per
`working_directory` and `roots`, edits only `github-actions[bot]` comments
not written by a newer run, and runs one at a time per PR. The comment key is
derived in the `comment` job itself; the artifact supplies only the body and
the changed/status flags. A run with no rendered changes, only roots that fail
on both sides, or an incomplete render updates an existing comment to say so
but never creates one.
It never checks out or runs PR content; posting errors only warn.

Outputs: `status`, the `render` result: `changed`, `unchanged`, `failed` (only
roots that fail on both sides) or `incomplete`; empty when the diff was not
formatted. `render` fails unless it is `changed`, `unchanged` or `failed`.

| Input | Type | Default | Description |
|---|---|---|---|
| `runs_on` | string | `ubuntu-latest` | Runner label |
| `working_directory` | string | `.` | Directory that `roots` are relative to |
| `roots` | string | `.` | Newline-separated dirs searched recursively for `kustomization.yaml`, `kustomization.yml` or `Kustomization` |
| `base_working_directory` | string | `""` | Repo dir used as the base tree; empty uses `working_directory` at HEAD's first parent |
| `enable_helm` | boolean | `false` | Install helm and pass `--enable-helm` |
| `helm_kube_version` | string | `""` | With `enable_helm`, `--helm-kube-version`; empty leaves helm's default |
| `kustomize_version`, `helm_version`, `yq_version` (+ `_sha256`) | string | `5.8.1`, `4.1.4`, `4.53.3` | Tool versions and linux_amd64 checksums; helm only with `enable_helm` |
| `download_base` | string | `https://github.com` | Base for kustomize and yq `<owner>/<repo>/releases/download/<tag>/<file>`; `https://`, no trailing slash |
| `helm_download_base` | string | `https://get.helm.sh` | Base for `helm-v<version>-linux-amd64.tar.gz`; `https://`, no trailing slash |
| `ca_file` | string | `/etc/vault-ca/ca.crt` | Appended to the system bundle, used for the tool downloads, exported as `SSL_CERT_FILE` and `GIT_SSL_CAINFO`; empty skips |
| `parallelism` | number | `4` | kustomize builds run at once |
| `timeout_minutes` | number | `20` | `render` job timeout |
| `comment` | boolean | `true` | On `pull_request`, upsert the PR comment |

```yaml
# .github/workflows/kustomize-diff.yml
name: kustomize-diff

on:
  pull_request:

permissions: {}

concurrency:
  group: kustomize-diff-${{ github.ref }}
  cancel-in-progress: true

jobs:
  kustomize:
    uses: IUCLabs/workflows/.github/workflows/kustomize-diff.yml@v0.4.0
    permissions:
      contents: read
      pull-requests: write
    with:
      runs_on: iuclabs-k8s
      roots: apps/overlays
      enable_helm: true
      helm_kube_version: 1.33.7
      # artifactapi's GitHub and get.helm.sh proxies; reachable from internal runners only
      download_base: https://artifactapi.k8s.syd1.au.unkin.net/api/v1/remote/github
      helm_download_base: https://artifactapi.k8s.syd1.au.unkin.net/api/v1/remote/get-helm
```

### release-goreleaser.yml

Permissions: `contents: write`, `id-token: write`, `packages: write`. Outputs:
`artifacts` (goreleaser `dist/artifacts.json`), `image` (`<ref>:<tag>@<digest>`)
and `image_configs` (JSON array of each platform image's config).
goreleaser runs with `--skip=docker --draft`; crane then pushes
`ghcr.io/iuclabs/<project_name>:<tag>` and `latest` without a Docker daemon
(`FROM scratch`, each linux binary at `/<binary>` as the entrypoint, OCI
source/version/revision labels, one index entry per arch) and only then
publishes the draft. A caller's `dockers_v2` block and Dockerfile are unused.
The image ships without an SBOM attestation. With `image: false`, crane, the
ghcr login and the image step are skipped, the draft is still published, and
`image` and `image_configs` are empty. Callers must still grant
`packages: write`, because the called job declares it statically.

| Input | Type | Default | Description |
|---|---|---|---|
| `vault_role` | string | `release` | Role on the `jwt/github/iuclabs` mount |
| `snapshot` | boolean | `false` | `goreleaser release --snapshot --clean --skip=publish,sign,docker`; no Vault, image pushed to a job-local registry |
| `image` | boolean | `true` | Build and push the image; `false` for callers that ship no image |
| `runs_on` | string | `iuclabs-release` | Runner label |
| `working_directory` | string | `.` | Directory holding `.goreleaser.yml` |

### release-vault-plugin.yml (deprecated)

Removed in v0.2.0. It takes the same inputs, needs the same permissions and
returns the same outputs as `release-goreleaser.yml`, which it calls. Two
things change for a caller that bumps its pin onto it: the Vault
`job_workflow_ref` claim names `release-goreleaser.yml`, and checks render
one level deeper (`release-snapshot / release / release`). Switch to
`release-goreleaser.yml` instead, which keeps the `<caller> / release` names.

### release-terraform-provider.yml

Permissions: `contents: write`, `id-token: write`. Output: `artifacts`. The
upload goes to `terraform-unkin/files/<namespace>/<type>/`, with `<type>` taken
from the repo name `terraform-provider-<type>`.

| Input | Type | Default | Description |
|---|---|---|---|
| `namespace` | string | `unkin` | Provider namespace in the registry |
| `vault_role` | string | `release` | Role on the `jwt/github/iuclabs` mount; needs `identity/oidc/token/artifactapi-writer` |
| `snapshot` | boolean | `false` | Snapshot build; no Vault, signing, publishing or upload |
| `runs_on` | string | `iuclabs-release` | Runner label |
| `working_directory` | string | `.` | Directory holding `.goreleaser.yml` |

### release-go-image.yml

Permissions: `contents: read`, `packages: write`.

| Input | Type | Default | Description |
|---|---|---|---|
| `main` | string | `./cmd/<repo>` | Main package for ko |
| `push` | boolean | `true` | Push and move `latest`; `false` only builds |
| `runs_on` | string | `iuclabs-release` | Runner label |
| `working_directory` | string | `.` | Directory holding go.mod and `.ko.yaml` |

It builds the Go image only. Repos with extra images (artifactapi's UI) keep
that build and its `latest` tag in their own job with `needs:` on this one.

### container-image.yml

Permissions: `contents: read`, `id-token: write` (only the tag-run push jobs
use it; callers grant it statically). The matrix is the directory names under
`distros/`. Each job uses the plain docker CLI against the runner's Docker
daemon, which must trust artifactapi (`/etc/docker/certs.d/`); a buildx
`docker-container` builder would not. No `make` is needed. Pushing runs when
`push` is true, the event is `push` and `github.ref` is a `v*` tag.

The `distros` job fails if more than one distro sets `DEFAULT="true"` or two
distros would push the same ref. Each build job sources
`distros/<distro>/distro.env` and, from `working_directory`, runs
`docker build --build-arg DISTRO=<distro> [--build-arg NAME=value…] --target <test_target> .`
when `test_target` is set, then
`docker build --build-arg DISTRO=<distro> [--build-arg NAME=value…] [--target <target>] -t <ref> .`,
with one `--build-arg` per `BUILD_ARGS` name. `<ref>` is
`artifactapi.k8s.syd1.au.unkin.net/docker-internal/<IMAGE>:<version>[-<TAG_SUFFIX>]`
and `<version>` is the tag without its `v` (`dev` on other refs). Tag runs then
`docker push` it after a fresh Vault login and `docker login`.

| distro.env key | Required | Effect |
|---|---|---|
| `IMAGE` | yes | Image name under `docker-internal/` |
| `TAG_SUFFIX` | no | Appended to the tag as `-<TAG_SUFFIX>` |
| `DEFAULT` | no | `"true"` on a distro with `TAG_SUFFIX` also pushes the same image as `:<version>`; at most one distro |
| `BUILD_ARGS` | no | Space-separated shell variable names from distro.env, each passed as `--build-arg NAME=value` |

The login token is `identity/oidc/token/artifactapi-writer`, minted after the
build because it lives 15 minutes. Single-image repos move to one
`distros/<name>/` directory.

| Input | Type | Default | Description |
|---|---|---|---|
| `push` | boolean | `true` | Push on `v*` tag push runs; `false` never pushes; other refs and events never push |
| `target` | string | `""` | Dockerfile stage to build and push; empty builds the last stage |
| `test_target` | string | `""` | Stage built (never pushed) before `target` on every run, e.g. a smoke test |
| `vault_role` | string | `release` | Role on the `jwt/github/iuclabs` mount; needs `identity/oidc/token/artifactapi-writer` |
| `runs_on` | string | `iuclabs-build` | Runner label; needs a Docker daemon that trusts artifactapi |
| `working_directory` | string | `.` | Directory holding the Dockerfile and `distros/` |

```yaml
# .github/workflows/image.yml
on:
  pull_request:
  push:
    tags: ["v*"]

permissions: {}

jobs:
  image:
    uses: IUCLabs/workflows/.github/workflows/container-image.yml@v0.2.0
    permissions:
      contents: read
      id-token: write
```

No secrets are passed: the workflows use the caller's `GITHUB_TOKEN` and Vault
OIDC.

## Example

```yaml
# .github/workflows/release.yml
name: release

on:
  push:
    tags: ["v*"]

permissions: {}

jobs:
  release:
    uses: IUCLabs/workflows/.github/workflows/release-goreleaser.yml@v0.1.1
    permissions:
      contents: write
      id-token: write
      packages: write
```

```yaml
# .github/workflows/ci.yml, dry-running the release config on every PR
jobs:
  ci:
    uses: IUCLabs/workflows/.github/workflows/pre-commit.yml@v0.1.0
    permissions:
      contents: read
    with:
      go_version_file: go.mod
  actions:
    uses: IUCLabs/workflows/.github/workflows/actions.yml@v0.1.0
    permissions:
      contents: read
  go:
    uses: IUCLabs/workflows/.github/workflows/go-ci.yml@v0.1.0
    permissions:
      contents: read
      pull-requests: read
  release-snapshot:
    uses: IUCLabs/workflows/.github/workflows/release-goreleaser.yml@v0.1.1
    permissions:
      contents: write
      id-token: write
      packages: write
    with:
      snapshot: true
      runs_on: ubuntu-latest
```

Switching a repo to these workflows renames its checks, so update its required
status checks to the names above.

```yaml
# terraform repo: .github/workflows/terraform.yml
name: terraform

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

concurrency:
  group: terraform-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  terraform:
    uses: IUCLabs/workflows/.github/workflows/terraform.yml@v0.1.0
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environments_dir: environments
      # artifactapi's GitHub proxy; reachable from internal runners only, not ubuntu-latest
      download_base: https://artifactapi.k8s.syd1.au.unkin.net/api/v1/remote/github
      plan_reachability_urls: https://vault.service.consul:8200/v1/sys/health
      plan_vault_role: terraform_example_plan
      plan_vault_secrets: |
        consul_root/au/syd1/creds/terraform-example-plan token | CONSUL_HTTP_TOKEN
      apply_vault_role: terraform_example
      apply_vault_secrets: |
        consul_root/au/syd1/creds/terraform-example token | CONSUL_HTTP_TOKEN
      # init_args: ""  # terraform-authentik inits without -upgrade
```

## Development

`make pre-commit`, `make lint` (actionlint and zizmor) and `make test` (runs
`act` when installed). `self-test.yml` runs every workflow against `testdata/`
with snapshot and no-push modes, and checks actionlint rejects
`testdata/actions/bad/`. Releases: `make patch|minor|major`.

This repo's own required checks are `pre-commit` and `lint`.

actionlint and zizmor versions are pinned in `actions.yml`, `self-test.yml`,
`Makefile` and `.pre-commit-config.yaml`; bump them together.
