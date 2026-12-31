# mbologna/.github

The shared Renovate preset and the reusable GitHub Actions workflows for the
repositories under `mbologna`. The GitLab projects get the same pipeline from
[`mbologna/ci-templates`](https://gitlab.com/mbologna/ci-templates).

- [`renovate-config.json`](renovate-config.json): the Renovate preset. A
  repository's `renovate.json` extends `github>mbologna/.github//renovate-config.json`
  and keeps only what is specific to it.
- [`.github/workflows/`](.github/workflows): reusable workflows. Callers pin
  them to a commit SHA with a `# main` comment, and Renovate moves the pin.
- [`VERSIONING.md`](VERSIONING.md): how every repository versions its
  releases: SemVer, SemVer with the upstream as build metadata, or no
  releases at all (unversioned).

## Pipeline contract

Every repository that ships something runs the same pipeline, on GitHub and on
GitLab:

| Event | What runs |
|---|---|
| Pull request | Commit check: commitlint over every commit, and no `fixup!` commits (pull requests merge with a merge commit, so the commits land as they are and auto-release reads their subjects). Language tests: lint, format check, tests, and an audit of the runtime dependencies. Image build without push, the image policy check and the smoke test, unless every changed file matches `skip_paths`. hadolint when the Dockerfile changed. Release preview (public repositories): what the next scheduled auto-release would tag if the pull request merged now, in the job summary. |
| Push to the default branch | Security check only: auto-release's `security` strategy releases a CVE fix at once, including a fresh rebuild when the last release is a week old and its image has fixable findings in packages it installs on top of its base. Nothing is built, except with `publish: push` (the Cloud Run repositories, which deploy every push that changes the image). Release preview: what the next scheduled auto-release would tag as the branch stands, in the job summary. |
| Monday 06:00 UTC schedule | Conventional release: auto-release tags `vX.Y.Z` when a `feat`, `fix`, `perf`, `revert` or breaking commit landed since the last tag, or a fresh rebuild is due. Nothing is built or linted, with either `publish` mode: the tag it creates builds. |
| Release tag `vX.Y.Z` (or `vX.Y.Z+<metadata>`, [VERSIONING.md](VERSIONING.md)) | Build, the image policy check and the smoke test; push `X.Y.Z`, `X.Y` and `latest`, then a Trivy report (fixable HIGH and CRITICAL findings; a report, not a gate) and a cosign keyless signature. |

What differs from GitLab, on purpose:

- **Registries:** GHCR here (Docker Hub too for an image that sets
  `push_to_dockerhub`), the GitLab project registry there.
- **Architectures:** images here are built for linux/amd64 and linux/arm64,
  because some consumers run on arm64. GitLab images are amd64 only.
- **Runners:** GitHub-hosted here; the self-hosted runner or gitlab.com's
  shared runners there.

A typical caller, for a Python project that ships an image:

```yaml
on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  python:
    uses: mbologna/.github/.github/workflows/python-ci.yml@<sha> # main
    with:
      python_version: "3.15"

  docker:
    needs: python
    permissions:
      contents: read
      packages: write        # push to GHCR
      id-token: write        # cosign keyless signing
      attestations: write
      security-events: write # Trivy SARIF upload
    uses: mbologna/.github/.github/workflows/docker-ci.yml@<sha> # main
    with:
      image_name: my-app
      publish: release
    secrets: inherit

  auto-release:
    needs: [python, docker]
    permissions:
      contents: write        # the release tag and its Release
      actions: write         # dispatch the tag build
    uses: mbologna/.github/.github/workflows/auto-release.yml@<sha> # main
    with:
      strategy: conventional
      image: ghcr.io/<owner>/my-app
      dockerfiles: Dockerfile
```

plus a `commits.yml` that calls `commits.yml` on `pull_request`. Every
public repository's ruleset allows only merge commits and requires
`commits / Conventional commits`. A private repository, which has no
rulesets and pays a minute per job, sets `commit_check: true` on
`python-ci.yml` (or on `docker-ci.yml` when it has no Python job) instead
and drops its `commits.yml`: the same check then runs as a step of a job
the pull request runs anyway.

## Container images

One standard for every image built here and in the GitLab projects: the
runtime image carries only what the application needs to run. Each package
left in it is one more thing to patch, one more scanner finding, and one
more tool for whoever gets a shell in the container.

| Rule | Why |
|---|---|
| **Pinned bases.** `FROM image:tag@sha256:…`, from the official or upstream image; Renovate moves tag and digest. A language's build and runtime stages use the same digest. | The build is reproducible, auto-release's security strategy compares base images exactly, and compiled extensions match the runtime they run on. |
| **Multi-stage.** Compilers, build headers, package managers, git and curl exist only in the build stage. The runtime stage holds the language runtime, the application, its locked dependencies, and the OS packages the application executes. No pip, uv, npm, npx, corepack, yarn or composer, no compiler, no VCS. | Nothing to fetch or build code with at run time, and no CVEs in tools that never run (pip's vendored packages, npm's bundled dependencies). |
| **Locked dependencies, dev excluded.** Hash- or integrity-checked lock files: `uv sync --locked --no-dev`, `npm ci --omit=dev`, `composer install --no-dev --classmap-authoritative` from `composer.lock`, `go.sum`. | The image runs what CI tested. A changed or substituted artifact fails the build. |
| **Smallest base that works.** Static binaries (Go, Rust) on `scratch` or `gcr.io/distroless/static`. Interpreted runtimes on the upstream `-alpine` variant, or `-slim` when a dependency needs glibc. | Distroless doesn't ship the Python and Node versions we run, so the upstream slim or alpine image is the smallest supported choice. |
| **Non-root.** `USER` with a fixed numeric UID. Files root-owned and not writable by that user unless the application writes there. No setuid binaries added. Runtime writes go to a volume or `/tmp`, so the deployment can set `readOnlyRootFilesystem`. | A compromised process can't rewrite its own code or the OS. A numeric UID lets Kubernetes enforce `runAsNonRoot`. |
| **Clean context and layers.** A `.dockerignore`. No secrets in any layer (`RUN --mount=type=secret` for build secrets, nothing generated at build time that must stay private). No `ADD <url>`: downloads check a pinned checksum, or the checksum the upstream publishes next to the file when Renovate moves the version. | Layers can't be edited after the fact, and a public image is public. |
| **Labelled, scanned, signed.** The pipeline sets `org.opencontainers.image.source`, `.revision` and, on releases, `.version`; release builds get a Trivy report and a cosign signature (see the contract above). | Anyone can tell where an image came from, what it contains, and that this pipeline built it. |

Python images share one pattern: a build stage runs a pinned uv,
`uv sync --locked --no-dev --no-editable` into `/opt/venv` from
`pyproject.toml` and `uv.lock`, with bytecode compiled. The runtime stage
is the same `python:<version>-alpine` or `-slim` digest with `/opt/venv`
copied in, pip and ensurepip removed, a non-root UID, and the entry point
from the virtualenv.

### Image policy check

Every build checks two of these rules on the image it just built, without
running it, and fails when one is broken: a pull request's build, and a
release build before anything tags the image. On GitHub it is the last
step of each `Build (<platform>)` job of docker-ci; on GitLab, part of
kaniko-build's `<job_name>-check` (merge requests) and `<job_name>`
(release tags, before the push) jobs. The check reads the layers and the
config from an OCI layout of the image, so it costs seconds.

- **No build or fetch tools on the binary paths.** None of `pip`, `pip3`,
  `pip3.*`, `uv`, `uvx`, `npm`, `npx`, `corepack`, `yarn`, `pnpm`,
  `composer`, `gcc`, `cc`, `g++`, `c++`, `clang`, `make` or `git` in
  `/usr/bin`, `/usr/local/bin`, `/bin`, `/sbin`, `/usr/sbin`,
  `/usr/local/sbin` or a virtualenv's `bin` (`/opt/venv/bin`, any
  `venv/bin` or `.venv/bin`), after later layers' deletions. A tool inside
  the application's own tree (`node_modules/.bin`, a bundled package
  manager under the install directory) doesn't count.
- **Not root.** The image config's `User` must not be empty, `root` or
  UID `0` (`0`, `0:0`, `root:…`).

The log lists each tool it found and where, and the user. An exception is
an input of the calling workflow or component, with the reason in the
Dockerfile or README:

- `allowed_tools`: the tools the application runs, separated by spaces or
  commas (`allowed_tools: git`).
- `allow_root`: why the image runs as root, as a sentence. The check
  prints it and passes.

Declared exceptions, on both forges:

| Image | `allowed_tools` | `allow_root` | Why |
|---|---|---|---|
| auto-release | `git` | yes | A CI job image: GitHub's `container:` and GitLab's `image:` run the job as the image's user and write the checked-out workspace; git (tags, history) is the job. Its curl, crane, git-cliff, jq and trivy aren't on the list. |
| bitlbee-container | | yes | s6-overlay runs as root as PID 1 to supervise the services, and each service drops to UID 1000 (`s6-setuidgid`); `--user 1000:1000` runs it unprivileged. |
| saltstack-container (master, minion) | | yes | Test fixtures for salt-netapi-client: the minion applies states as root, and the master's salt-api authenticates a PAM user from `/etc/shadow`. |
| Images built on a linuxserver.io image (GitLab) | `git` | yes | linuxserver's s6-overlay starts as root and drops to `PUID`/`PGID`, and its base image ships git for the application. |

One more exception, to the pinning rule: images built on a linuxserver.io
image whose tag comes from linuxserver's releases, a datasource that can't
look up digests, are pinned by tag (linuxserver never re-pushes an `-lsN`
tag).

## Renovate preset

Each rule in [`renovate-config.json`](renovate-config.json) carries a
`description` with its reasoning; this section is the overview.

### Schedules

| What | When (UTC) |
|---|---|
| Weekly groups and lock file maintenance | Saturday or Sunday (`* * * * 0,6`), so a batch merges before the Monday 06:00 release run that ships it |
| Security fixes (`vulnerabilityAlerts`) | At any time, with no age gate |
| Everything else | At any time, once its age gate passes |

Automerge has no schedule (`automergeSchedule: at any time`): the forge
merges a PR as soon as its required checks pass, where it can (a public
GitHub repository with auto-merge allowed). Otherwise Renovate merges it on
its next visit after the checks pass: GitHub Free has no auto-merge for
private repositories. A repository with a merge window sets its own
`automergeSchedule` and `platformAutomerge: false`.

### Groups

Each repository gets at most one weekly maintenance PR, `chore(deps): update
dependencies (maintenance)`, with every patch, minor and digest update that
has no group of its own. A group commit lists each of its updates in the
body, one line each (`- <package> from <old> to <new>`, digests marked
`(digest)`), which auto-release reads for the release notes. A line for build
or CI tooling (pre-commit hooks, GitHub Actions, the copier template, CircleCI
and GitLab CI images and includes) ends ` [tooling]`, one for a dev dependency
` [dev]`: in one weekly group the package name alone cannot tell a hook from a
library, and auto-release leaves both out of the notes. Renovate applies
package rules in order and the last `groupName` wins, so the order of the
rules in the preset is the precedence, lowest first:

| Order | Rule | Effect |
|---|---|---|
| 1 | Narrow weekly groups: GitHub Actions, the `mbologna/.github` pin, non-major PyPI and npm, uv, OpenTofu, dev tooling, Terraform providers, pre-commit hooks, Helm charts | A branch per group in infra only, the one repository outside the maintenance group (it merges one PR per app in its own window). Elsewhere, row 2 takes these updates |
| 2 | **Maintenance**: patch, minor and digest updates, Saturday or Sunday, automerge | One branch for row 1's updates and every other non-major one |
| 3 | `hugo`, `python` | Every pin of Hugo, or of the language version (base image tag, CI input, setup action input), in one PR as soon as its age gate passes: a new version gets its own CI run and a failure doesn't hold the week's batch. A repository can add its own pins to these groups (a Hugo site adds Dart Sass) |
| 4 | Docker base images | Third-party base-image digests in one PR per rebuild wave, unscheduled: the merge is what lets auto-release ship a CVE fix |
| 5 | Copier templates | One PR per template update (`groupName: null`), on the weekend schedule: `copier update` never ran inside a group branch, which only got Renovate's `#copier updated` placeholder line |
| 6 | Majors | One PR each (`groupName: null`), automerged after 30 days on green CI, except a shared denylist (databases, cluster plumbing, infrastructure-as-code, backup and auth tools) and Terraform provider majors outside the repositories whose CI plans against live resources (infra only), which wait for a person |
| 7 | Manual rules (digest-pinned ghcr version bumps, branch commits) | One PR each, for a person |
| 8 | Lock-step majors: `stylelint` | One major PR for packages whose majors peer-depend on each other (`stylelint` and `stylelint-config-*`): alone, neither PR could update the npm lock file |
| last | Security fixes (`vulnerabilityAlerts`) | One PR each, at any time; Renovate applies this block after every rule |

Lock file maintenance is always a branch of its own, on the same weekend
schedule.

Every update automerges after its age gate and CI, so the weekly maintenance
PR is one group on one branch (`renovate/maintenance`). A rule that turned
`automerge` off would hold the whole group; the preset's CI rejects such a
rule. A repository rule with its own `groupName` comes after the preset's and
wins.

The maintenance branch opens only on the schedule days. Once open, it stays
in play all week (`updateNotScheduled: true`): with `false`, Renovate skipped
the branch outside the schedule before its automerge check, so a PR that
went green late on Sunday waited a week where the forge couldn't merge it.
`rebaseWhen: conflicted` keeps a push to main from rebasing it; a midweek
release in the group still rebuilds it. infra keeps `false` on its
`mbologna/.github` pin branch.

### Age gates and releases with no date

The gates (`minimumReleaseAge`: 30 days for majors, 14 for minors, 7 for
patches) run with Renovate's default
`minimumReleaseAgeBehaviour=timestamp-required`. A release whose datasource
gives no date never passes its gate. Renovate logs that only at debug level.
When the release shares a branch with dated updates, the Dependency Dashboard
doesn't show it either. Give such a package a dated lookup: a `custom.*`
datasource, `github-tags` for an image built from tagged sources, or
`custom.dockerhub-suffix` for a Docker Hub image with more than 1,000 tags.

Digest updates and lock file maintenance never carry a release date into
their branch. A digest update's gate runs at lookup, against the newest
release its tag matches, and keeps the update out of every branch until it
passes. The branch then gets no `minimumReleaseAge` (the last package rule),
so Renovate neither holds it for good nor logs "Some upgrade(s) did not have
a releaseTimestamp", which the Dependency Dashboard lists as a repository
problem. Lock refreshes get no `minimumReleaseAge` either: each package
manager holds them to releases at least 7 days old. uv and pip-compile use
`exclude-newer`. npm and Poetry use the preset's `npm` and `poetry` objects
(`minimumReleaseAgePackageManagerSync` with a 7-day
`minimumReleaseAgePackageManager`), which Renovate passes as
`npm install --before` and `POETRY_SOLVER_MIN_RELEASE_AGE`. An npm refresh
that hits a release younger than that fails instead of retrying without
`--before`. The same 7 days are what every other npm lock file update now
gets as `--before`: before, it was the first update's own gate (14 days for
a minor, 30 for a major), and npm retried with no cutoff when another update
in the branch was newer. An own package younger than 7 days lowers it to the
package's 1 minute, and the PR says so. The gates themselves don't change.

A dependency built from a GitHub branch, pinned to a commit, uses
`custom.github-commits` rather than `git-refs`. Each commit becomes a dated
release, `1.0.<committer date>`, with its SHA as the digest. A new commit then
waits 7 days like a patch and automerges on green CI, where `git-refs` (no
dates) holds every update for a manual review. The pin's `# renovate:` comment
carries `datasource=custom.github-commits depName=<owner/repo>
branch=<default branch> version=1.0.<date>` next to the SHA, read by the
repository's own regex manager (bitlbee-container's Dockerfile is an example).

A floating Docker Hub tag (`13-slim`, `3.15-alpine`) is dated by its latest
rebuild, so only its digest updates (the rebuilds) have a gate that can pass:
3 days, above the 2-day digest policy. Its minor and major updates take the
normal gates on a date that keeps resetting, so they are held. Track such a
release from a dated source instead: a `.python-version` is looked up in
actions/python-versions, and bitlbee-container takes the Debian major from
endoflife.date. openSUSE Leap has a shared dated lookup,
`custom.opensuse-leap`, and Leap images are capped below the legacy 42.x
numbering.

Each row of a Renovate PR's table carries a hidden comment in its Released
cell (`<!-- ra manager=... datasource=... package=... source=... -->`), which
renovate-alert reads to check, after the merge, that the update waited out its
gate.

renovate-alert reports these privately, through Apprise: it reads the logs of
the self-hosted Renovate runs, and of a weekly lookup-only run on GitHub, whose
hosted Renovate writes no log. It also reports a dated update still pending 95
days after its release, longer than any gate.

### Abandoned packages

`abandonments:recommended` (from Renovate's `config:best-practices`) marks a
package abandoned when its newest release is more than a year old, with
Renovate's community list of exceptions for libraries that are finished rather
than dead. The Dependency Dashboard lists them under Abandoned Dependencies.
It only reports: no PR, gate or schedule changes, and a package whose source
has no release dates is never flagged.

## Reusable workflows

Check names (`<caller job> / <job name>`) are what the repositories' rulesets
require, so job names don't change.

### docker-ci.yml

Lint (hadolint, yamllint), a native per-platform build (`Build (linux/amd64)`,
`Build (linux/arm64)`) that ends with the image policy check, a smoke
test and an optional integration test, then the multi-arch
manifest, SBOM, Trivy, cosign, the Docker Hub description and GHCR cleanup. Optionally runs `auto-release.yml`
and `gcp-deploy.yml` as nested jobs.

In a private repository, the image is private on GHCR too, and two steps
change. Trivy writes its report to the job summary, because GitHub Free has
no code scanning for private repositories to take the SARIF. Cosign signs
nothing, because a keyless signature records the repository and workflow
names in the public Rekor log. Builds there use the account's Actions
minutes: `platforms: linux/amd64` halves them for an image that runs only on
amd64 hosts. With no rulesets to satisfy (GitHub Free has none for private
repositories), a build job with nothing to build is skipped there rather than
run empty, which would bill a minute. For the same reason a private release
build scans with Trivy and cleans up GHCR as the last steps of the merge job
(`Merge multi-arch manifest`), not in `Security Scan (trivy)` and `Cleanup old
package versions`: two jobs fewer per release. A private image with one
platform (`platforms: linux/amd64`) goes further: one job, `Lint and build
(linux/amd64)`, runs the `Lint`, `Build (linux/amd64)` and `Merge multi-arch
manifest` jobs' steps in order (the same steps, through YAML anchors), so a
pull request that builds pays one job instead of two, and a release build one
instead of three. Its merge steps tag the image the build step pushed by
digest, as the merge job would, with no digest artifact in between. Public
repositories keep those jobs, whose names their rulesets require, and so do
images with more than one platform.

hadolint runs when the pull request or push changed the Dockerfile or
`.hadolint.yaml`, and whenever the compare API can't list the changed files
(release tags, manual runs, a new branch, a force-push); yamllint runs on
every pull request and branch push.

The smoke test runs each platform's image right after the image policy
check, loaded from the same OCI layout, with no network and a 120-second
limit. A failure stops the build job before it exports the digest, so the
merge job never tags the image: a broken base image or dependency fails the
pull request that brought it, or the release build, instead of the deploy.
(With `push` on, the per-platform image is already in GHCR by digest,
untagged, as with the image policy check; GHCR cleanup deletes untagged
versions.) `smoke_cmd` decides what runs:

- a shell command, run with `sh -c` in the image instead of its entrypoint,
  as the image's user: `python -c 'import my_app'`, `my-tool --version`. A
  non-zero exit fails the build. An application that reads required
  settings at import time needs them on the command line
  (`APP_URL=http://example.invalid python -c 'import my_app'`).
- empty (the default): the image's entrypoint with `--help`. A failure is
  only a warning: a server never exits, and an image whose entry point needs
  its environment, or that has only a `CMD`, doesn't exit 0 there. Set
  `smoke_cmd` to turn the test into a gate.
- `none`: no smoke test (an image without a shell whose entrypoint can't
  answer `--help`).

| Input | Default | Meaning |
|---|---|---|
| `image_name` | required | Image name without registry |
| `publish` | `push` | `release`: only `v*` tags push, and `latest` goes to the newest release. `push`: the default branch and tags push (the Cloud Run repositories). A schedule builds nothing in either mode; it only runs auto-release |
| `skip_paths` | `.github/*`, `docs/*`, `tests/*`, `*.md`, `renovate.json`, `.pre-commit-config.yaml`, `.gitignore`, `LICENSE` | A pull request or branch push whose changed files all match builds nothing |
| `dockerfile` | `Dockerfile` | Dockerfile path |
| `allowed_tools` | empty | Tools the image policy check lets the image keep on its binary paths, separated by spaces or commas (see [Container images](#container-images)) |
| `allow_root` | empty | Why the image runs as root; non-empty lets the image policy check pass a root image and prints the reason |
| `legacy_image_names` | empty | Former image names that keep getting the same tags |
| `cleanup_keep_tags` | empty | Regular expression of extra tags the GHCR cleanup keeps, joined to the built-in exclusions (`latest`, release tags) |
| `smoke_cmd` | empty | Smoke test: a shell command that must exit 0 in the built image; empty runs the entrypoint with `--help` and only warns; `none` skips it |
| `version_command` | empty | Command run in the image that prints a version to tag |
| `extra_tags` | empty | Extra docker/metadata-action tag rules |
| `push_to_dockerhub` | `false` | Also push to Docker Hub (`DOCKER_USERNAME`, `DOCKER_PASSWORD`) |
| `dockerhub_short_description` | repository description, if at most 100 bytes | Docker Hub's short description; with `push_to_dockerhub`, every push also copies `README.md` there (the token needs the read/write/delete scope) |
| `enable_cosign` | `true` | Sign the images (never in a private repository) |
| `platforms` | `linux/amd64,linux/arm64` | Platforms to build, each on a native runner; `linux/amd64` is required |
| `enable_integration_test` | `false` | Run `scripts/integration-test.sh` in each platform's build job, on pull requests too, with `IMAGE_REF` naming the image just built |
| `yamllint_paths` | `.github/workflows/` | Paths for yamllint |
| `commit_check` | `false` | On pull requests, lint every commit as [commits.yml](#commitsyml) does, as a step of `Lint` (or `Lint and build (linux/amd64)`) instead of a workflow of its own; for a private repository with no `python-ci.yml` job |
| `deploy_type` | empty | `service` or `job`: deploy the image just pushed, by digest, to Cloud Run after a push or manual run on the default branch that pushed an image; empty deploys nothing |
| `deploy_name` | `image_name` | Cloud Run service or job |
| `region` | `us-central1` | Cloud Run region |

Output: `digest`, the multi-arch digest, or the image's digest from `Lint
and build (linux/amd64)` (empty when nothing was pushed).

### auto-release.yml

**CI minutes decide when to release out of band.** Standard runners are free
and unlimited only in public GitHub repositories. Private GitHub repositories
share the account's included minutes (about 2,000 Linux minutes a month on
GitHub Free, every job billed as at least a whole minute), and every GitLab
project, public ones included, shares the namespace's 400 compute minutes. In
a public GitHub repository an out-of-band release costs nothing; in a metered
one:

- no manual out-of-band release (a manual run after a merge, "Run now" on the
  release schedule): releases come from the weekly schedule. The automatic
  security release on a push stays.
- one pull request per task, its commits pushed together;
- no second run of the pull request's checks on its merge: a private caller
  skips its `python` and `docker` jobs on the push of a merge commit
  (`Merge pull request #`) and on the schedule, and gives `auto-release` an
  `if` that accepts skipped needs, for example
  `!cancelled() && !contains(needs.*.result, 'failure')`. A reusable-workflow
  call whose jobs are all skipped reports `skipped`, and a dependent job
  without such an `if` is skipped too, which would drop the security release
  on that push. A release's tag build still runs the tests.

Runs the [auto-release](https://github.com/mbologna/auto-release) image: tags
the next version and publishes its Release. Its release job gates itself: it
runs on a schedule, or on a push or manual run on the default branch, and skips
everything else. A push runs the `security` strategy, a manual run `commits`,
a schedule the caller's `strategy`. The calling job grants `contents: write`
and `actions: write`; the caller lists `workflow_dispatch` in its `on:`.

Its `preview` job runs `auto-release plan` with the caller's `strategy` on
pull requests, and writes the next version and its notes, or "No release
due", to the job summary, as if the pull request merged now. It needs only
`contents: read`. A push to the default branch runs the same step at the end
of the release job, after any release, as the branch stands: that job runs on
every push anyway, and a second job would bill another minute. In a private
repository the pull request preview is skipped, for the same reason: its
whole-minute job on every pull request adds up, and the push's step shows the
same plan once the pull request merges.
Its summary lists two releases it can't foresee. auto-release measures the
last tag's age when it runs, so a maintenance release (`conventional`) or a
fresh rebuild that only becomes due by the scheduled run shows up on that run
alone. The preview scans no image either, but a fresh rebuild due now doesn't
wait for the schedule: the push's `security` run releases it.

Inputs: `strategy` (required, `conventional` or `commits`), `image`,
`images` (several images for the fresh rebuild, `IMAGE=DOCKERFILE` entries;
a repository that builds more than one image lists them all, since `image`
with several Dockerfiles gets no fresh rebuild), `dockerfiles`,
`base_image_pattern`, `dispatch_tag_build` (default `true`),
`dispatch_workflow`, `metadata_command` (the upstream as build metadata,
[VERSIONING.md](VERSIONING.md)),
`dry_run` (also true when the caller's `workflow_dispatch` has a `dry_run`
input set to true).

### gcp-deploy.yml

Deploys `<image_registry>/<image_name>@<image_digest>` to a Cloud Run service
or job with Workload Identity Federation; with no `image_digest` it deploys the
`sha-<commit>` tag. docker-ci calls it through `deploy_type` and passes the
digest it pushed, so a revision always runs that exact image. Inputs:
`image_name`, `deploy_name` (required), `image_digest`, `deploy_type` (default
`service`), `region` (default `us-central1`), `image_registry`.
Secrets: `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`.

### python-ci.yml

`Lint` (no merge conflict markers and no template update that changed only Renovate's `#copier updated` line, `ruff check`, `ruff format --check`; in a private repository the `Lint and test` job runs these) and `Test` (pytest, then
pip-audit on the locked runtime dependencies:
`uv export --frozen --no-dev --no-emit-project --no-hashes --format requirements-txt | uvx pip-audit==<pin> -r /dev/stdin --no-deps --disable-pip`).
uv only, with `uv sync --locked`, so a stale `uv.lock` fails. Inputs:
`python_version` (default `3.15`; callers set the Python their Dockerfile
ships), `coverage_fail_under`, `enable_codecov` (default `true`),
`pip_audit_version` (tracked by Renovate; callers leave it), `commit_check`
(default `false`: on pull requests, lint every commit as
[commits.yml](#commitsyml) does, as the first step of `Test` or `Lint and
test`, so a private repository can drop its `commits.yml` and pay one job
fewer per pull request).

In a private repository, which pays for its Actions minutes a whole minute
per job, the two run as one job, `Lint and test`, and `Lint` is skipped. A
scheduled run, whose payload names no repository, keeps both.

The coverage gate: pytest runs with `--cov`, and fails below
`coverage_fail_under` percent of total coverage. Empty (the default) leaves
the threshold to the project's coverage config, `fail_under` under
`[tool.coverage.report]` in `pyproject.toml`, which pytest-cov reads on its
own; with neither, there is no gate. The config is the better place: the
threshold then lives next to the code and applies to local runs too.

### go-ci.yml

`Lint` and `Test`. Inputs: `go_version_file` (default `go.mod`), `test_flags`
(default `-race`), `coverage_fail_under` (empty: no gate). With a threshold,
the tests run with `-coverprofile` and the job fails when the total statement
coverage over every package (`go tool cover -func`) is below it; a package
without tests counts as uncovered.

### node-ci.yml and npm-publish.yml

node-ci: tests on one Node.js version or a matrix, an optional build artifact
and an optional `npm audit`. Inputs: `node_version`, `node_versions`,
`package_manager`, `test_command`, `coverage_fail_under`, `enable_audit`,
`audit_level`, `audit_omit_dev`, `build_command`, `build_artifact_name`,
`build_artifact_path`, `build_artifact_retention_days`.

The coverage gate (`coverage_fail_under`, empty by default: no gate) uses
Node.js's own test runner coverage, so the test script must run
`node --test`, on Node.js 22.8 or later. The workflow adds
`--experimental-test-coverage --test-coverage-lines=<threshold>` to every
`node --test` the script starts, through a `node` shim on `PATH` (node
accepts neither flag in `NODE_OPTIONS`, and ignores them after the file
arguments). The job fails below the threshold, and also when no coverage
report comes out, so a script that doesn't use `node --test` can't pass the
gate unchecked.

npm-publish: publishes the tagged version to npm with provenance. Inputs:
`node_version`, `package_manager`. The caller runs it on the tag build that
auto-release dispatches.

Both default `node_version` to a Node.js major Renovate moves, age-gated like
any other update; `lts/*` moved on a release's first day.

### terraform-ci.yml

Terraform and OpenTofu fmt and validate, tflint, yamllint, actionlint, a Trivy
config scan and optional ShellCheck. Inputs: `terraform_version`,
`opentofu_version`, `working_dir`, `example_dir`, `enable_shellcheck`,
`shellcheck_files`. tflint uses the repository root's `.tflint.hcl`, if any, for
every module directory; yamllint checks `gitops/` and `.github/workflows/`,
whichever exist.

`terraform_version` and `opentofu_version` default to exact releases Renovate
moves, age-gated; a range such as `~> 1.9` installed each release on its
first day.

### commits.yml

`Conventional commits`: lints every commit of the pull request with
[mbologna/commitlint-config](https://github.com/mbologna/commitlint-config)'s
action, the shared commit rules: config-conventional, 72-character header
and body lines (Renovate's `update … from … to … (<type>)` headers up to
100), no `Co-authored-by` or AI "Generated with" lines, and no `fixup!`,
`squash!` or `amend!` commits. Its job declares `contents: read` and
`pull-requests: read`, and GitHub starts no run whose called job asks for
more than the caller grants, so a caller grants both. It replaced `pr-title.yml` on 2026-11-18;
since 2026-11-19 every forge merges with a merge commit, so the linted
commits are the ones that land.

`python-ci.yml` and `docker-ci.yml` run the same check as a step when the
caller sets `commit_check: true`, for a private repository that would
otherwise pay a whole minute for this job on every pull request. The step
runs `commitlint-range` from the
[commitlint-config](https://github.com/mbologna/commitlint-config) image,
the GitLab commits job's, over the pull request's history in a full
checkout, so its job needs only `contents: read`. The image's tag and
digest are tracked by this repository's own `renovate.json`.

### Branch protection and break-glass

Every public repository's default branch takes changes only through a pull
request whose required checks pass: no direct pushes, no force pushes, no
deletion, and no bypass actor, since agents act with the same admin token.
The one exception is upgrade-aged, whose ruleset lets the dotfiles mirror's
deploy key push. When CI itself is broken, set the ruleset's enforcement to
`disabled` through the API, merge, set it back to `active`, and record why
in the pull request.

`renovate-config-validate.yml` is not reusable: it validates
`renovate-config.json` when it changes here, and fails on a rule that waives
the age gate (`minimumReleaseAgeBehaviour: timestamp-optional`) outside
security fixes, lock file maintenance, digest updates and own builds, or that
sends updates to a person (`automerge: false`, the `manual-review` label,
reviewers, dashboard approval).

## Why not an existing tool

- [docker/github-builder](https://github.com/docker/github-builder)
  (Docker's reusable build workflows) covers the multi-platform build, the
  SBOM and cosign signing. It has no hadolint or yamllint checks, no image
  policy check or smoke test before the push, no Trivy SARIF upload, no
  registry cleanup, no release step and no Cloud Run deploy.
- No upstream project publishes reusable workflows for uv-based Python CI,
  OpenTofu CI or npm trusted publishing.
- The shared Renovate preset is already Renovate configuration, so there is
  no other tool to swap in.

Checked 2026-11-23.

## Versioning

This repository is unversioned, as [VERSIONING.md](VERSIONING.md) describes:
no tags or releases. Workflow callers pin a commit SHA, which Renovate moves;
Renovate reads the preset from `main`.
