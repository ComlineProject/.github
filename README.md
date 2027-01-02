# ComlineProject/.github

Organization-wide defaults and shared CI for the ComlineProject repositories.

- [`SECURITY.md`](SECURITY.md): the default security policy, shown on every
  repository that has none of its own.
- [`CONTRIBUTING.md`](CONTRIBUTING.md), the
  [pull request template](.github/PULL_REQUEST_TEMPLATE.md) and the
  [bug form](.github/ISSUE_TEMPLATE/bug.yml): the rules for outside contributions,
  also for every repository that has none of its own. A repository's own file
  replaces the one here, so it should link to it.
- [`renovate-config.json`](renovate-config.json): the shared Renovate preset.
- [`.github/workflows/`](.github/workflows): reusable workflows
  ([`rust-ci.yml`](#rust-ciyml), [`toolchains.yml`](#toolchainsyml),
  [`fuzz.yml`](#fuzzyml), [`generator-build.yml`](#generator-buildyml)).

## Renovate

In a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ComlineProject/.github:renovate-config"]
}
```

The preset runs weekly (before 6am on Monday, UTC) and opens at most five pull
requests at a time. It pins GitHub Actions and Docker images by digest, and
groups what it can: all GitHub Actions in one pull request, the
`ghcr.io/comlineproject/ci-rust` digest in another (never automerged), crates.io
and npm dependencies in one each, updating the lockfile only. Vulnerability
alerts are on and labelled `security`. Git dependencies in `Cargo.toml` (the
cross-repo `rev =` pins) are not updated: bump them by hand.

A workflow that passes the CI image to `fuzz.yml` as
`image: ghcr.io/comlineproject/ci-rust:<tag>@sha256:<digest>` is found by the
preset's regex manager, so its digest is bumped too.

## Calling the reusable workflows

A caller references them by commit, not by branch or tag:

```yaml
uses: ComlineProject/.github/.github/workflows/rust-ci.yml@<full commit sha> # <this repo's tag or date>
```

Each workflow asks for `contents: read` at the top and `timeout-minutes` on
every job. Concurrency belongs to the caller: none of them sets any, so put a
`concurrency:` group on the caller's workflow or job. A called workflow cannot
hold more permissions than the caller's job gives it; each section below says
what to grant. Required status checks are named after the caller's job and the
called job (`ci / test (stable)`), so they change when a repository moves to
these workflows.

### rust-ci.yml

Builds and tests a Cargo project: a toolchain matrix on `ubuntu-24.04` (stable
unless the caller says otherwise), stable on `ubuntu-24.04-arm`,
`macos-15-intel` and `windows-2025`, and stable on `ubuntu-26.04` as a canary
that may fail without failing the run. Toolchains are installed with
`dtolnay/rust-toolchain` and exported as `RUSTUP_TOOLCHAIN`, so they win over a
`rust-toolchain.toml`. Jobs that are special to one
repository (other targets, generated-file checks, harnesses) stay in its own
workflow, next to the call. Every job's first step is `step-security/harden-runner`
in audit mode (it supports Linux, macOS and Windows hosted runners; audit only
on the last two).

The Mac is an Intel one. GitHub has too few Apple silicon Macs for now: it
cancels a job that doesn't get one in time, and until then that job takes one of
the five places the organization has for Macs. The default branch uses the Intel
Mac as well, so a pull request can start from its cached build.
[`toolchains.yml`](#toolchainsyml) tests Apple silicon on a schedule. GitHub keeps
the Intel Macs until August 2027.

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `toolchains` | string (JSON) | `["stable"]` | Toolchains of the matrix job. |
| `features` | string | empty | Features for one more `cargo test --features` run; empty for none. |
| `features-package` | string | empty | `-p <package>` for that run; empty for the root package. |
| `build-args` | string | empty | Extra arguments for every `cargo build` (e.g. `--locked`). |
| `test-args` | string | empty | Extra arguments for every `cargo test` (e.g. `--locked`). |
| `targets` | string | empty | Comma-separated extra rustup targets to install. |
| `cross-platform` | boolean | `true` | Run the other-OS jobs. |
| `platforms` | string (JSON) | `["ubuntu-24.04-arm","macos-15-intel","windows-2025"]` | Their runners. |
| `canary` | boolean | `true` | Run the `ubuntu-26.04` canary job. |
| `working-directory` | string | `.` | Where the Cargo workspace is. |
| `extra-setup` | string | empty | A bash script run in every job before the build. |

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
concurrency:
  group: ci-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    uses: ComlineProject/.github/.github/workflows/rust-ci.yml@<sha>
    with:
      features: tokio
      features-package: comline-runtime
      test-args: --locked
```

### toolchains.yml

Builds and tests a Cargo project on beta and nightly, and on Apple silicon, on a
schedule rather than on pull requests: neither a compiler change nor a missing
Mac can block one. It runs `rust-ci.yml`'s two matrices. When a job fails, it
opens an issue titled `Scheduled tests failed`, or comments on the one that is
already open. A job GitHub had no Mac for turns the run red but isn't a failure:
it is reported once it hasn't run for three weeks, in an issue titled
`Scheduled tests get no machine`.

Schedules only run in the repository that declares them, so each repository has
a caller of its own, with the same build and test inputs as its CI call:

```yaml
name: Toolchains
on:
  schedule:
    - cron: "23 4 * * 1"
  workflow_dispatch:
permissions:
  contents: read
jobs:
  toolchains:
    permissions:
      contents: read
      issues: write
    uses: ComlineProject/.github/.github/workflows/toolchains.yml@<sha>
    with:
      features: tokio
      features-package: comline-runtime
      test-args: --locked
```

The inputs are `toolchains` (`["beta","nightly"]` by default), `platforms`
(`["macos-15"]` by default) and these of `rust-ci.yml`'s: `features`,
`features-package`, `build-args`, `test-args`, `targets`, `working-directory`
and `extra-setup`.

It is a workflow of its own because opening an issue takes `issues: write`.
GitHub doesn't start a run when a called workflow asks for more than its caller
grants, even in a job that would be skipped, so as an option of `rust-ci.yml` it
would stop every caller that grants `contents: read` alone.

### bench.yml

There is no shared one: core and runtime each have their own, which calls
[langsframew's bench actions](https://kinflou.github.io/langsframew/setting-up/benchmarks.html).

### fuzz.yml

cargo-fuzz, one job per target, in the CI image (nightly toolchain, cargo-fuzz,
bash, git, `gh` and python3). A pull request runs each target for
`pr-duration` seconds. Any other run (the nightly, a manual one) runs each for
`duration` seconds on every core, from a corpus cached between runs, and opens
an issue on a failure (one per target while one is open). The fuzz job holds
`issues: write` and nothing else does. A report is combined from the targets'
results with the Observatory's `report-fuzz` action, uploaded and summarized;
with `publish`, a run on the default branch commits it to the `reports` branch.

The caller's job needs `contents: read` and `issues: write`, and `contents:
write` with `publish`. The targets come from the caller, so a repository that
keeps them in one list computes them in a job of its own and passes the output
(`targets: ${{ needs.targets.outputs.list }}`). A caller's own jobs (property
tests) stay in its file; ones that upload a `fuzz-stats-*` artifact are combined
into the report when the fuzz job `needs` them.

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `image` | string | required | The CI image, with its digest. |
| `targets` | string (JSON) | required | An array of target names, or of `{"target": ..., "dict": ...}` objects (`dict` is a file in `fuzz-dir`). |
| `fuzz-dir` | string | required | The cargo-fuzz directory, from the repository root. |
| `report-path` | string | required | Where the report is written, from the repository root. |
| `duration` | number | `600` | Seconds per target when not a pull request. |
| `pr-duration` | number | `60` | Seconds per target on a pull request. |
| `working-directory` | string | `.` | Where cargo-fuzz is run from. |
| `libfuzzer-args` | string | empty | Extra libFuzzer arguments (e.g. `-max_len=1024`). |
| `seed-script` | string | `<fuzz-dir>/seed-corpus.sh` | A `sh` script that seeds the corpus, if it exists. |
| `crash-format` | string | `text` | `text` or `hex`, for the crash in the issue. |
| `report-subject` | string | empty | The report's `runtime` field. |
| `publish` | boolean | `false` | Publish the report from the default branch. |
| `default-branch` | string | `main` | The branch published from. |
| `reports-readme` | string | `.github/reports-branch.md` | The reports branch's README. |

The job timeout is 30 minutes plus the longer of the two durations.

```yaml
name: Fuzz
on:
  pull_request:
    paths: ["core/**", "Cargo.toml"]
  schedule:
    - cron: "47 3 * * *"
  workflow_dispatch:
permissions:
  contents: read
jobs:
  fuzz:
    uses: ComlineProject/.github/.github/workflows/fuzz.yml@<sha>
    permissions:
      contents: write
      issues: write
    with:
      image: ghcr.io/comlineproject/ci-rust:<tag>@sha256:<digest>
      fuzz-dir: core/fuzz
      targets: '[{"target":"ids_parse","dict":"ids.dict"},{"target":"waiver_oracle"}]'
      libfuzzer-args: -max_len=1024
      report-path: reports/core.fuzz.json
      publish: true
```

### generator-build.yml

Builds a Comline generator's `.wasm` for a release, and packages it in one
workflow artifact, as files named after the binary:

| File | Holds |
| --- | --- |
| `<bin>.json` | What the release is: the component's name, version and hashes, its answer to `Describe`, and each archive's file name, size and SHA-256. |
| `<bin>.tar.gz` | The generator, stripped, and `component.json`: the same as `<bin>.json` without the archives, in the form it's installed with. |
| `<bin>-symbols.tar.gz` | The same build with its debug symbols. It runs in the stripped one's place, and has the same build id. |
| `<bin>-source.tar.xz` | The source with every dependency, and `build-generator.sh`, which builds the same bytes from it offline. |

The released generator is built from that source, with that script, so an
incomplete source archive fails the build. Each file has its checksum beside it
(`<file>.sha256`), and each archive one per file inside (`SHA256SUMS`). The last
step unpacks all three, runs the generator, and checks that the manifest matches
it and that it states the package's version.

On a tag, the build fails if the commit isn't on the repository's default branch.

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `package` | string | required | The Cargo package that has the generator's binary. |
| `bin` | string | required | The binary, which also names the files. |
| `component` | string | required | The name it's installed under, `<owner>/<name>`. |
| `manifest` | string | `codegen/Cargo.toml` | That package's manifest, for its version. |
| `tag-prefix` | string | `generator-v` | What a release tag has before the version. On any other tag the build fails. |

The repository needs a committed `Cargo.lock`, `LICENSE` and `README.md` at its
root, the exact toolchain as `channel` in `rust-toolchain.toml`, and this profile
in its `Cargo.toml`:

```toml
[profile.dist]
inherits = "release"
debug = "line-tables-only"
strip = "none"
```

It needs `contents: read`, so a pull request can run it too. Attesting the
archives and creating the release take more, which a called workflow can't ask
for without its pull request runs failing to start, so those are jobs of the
caller:

```yaml
name: Release
on:
  push:
    tags: ["generator-v*"]
  pull_request:
    paths: [".github/workflows/release.yml", "Cargo.lock"]
permissions:
  contents: read
jobs:
  build:
    uses: ComlineProject/.github/.github/workflows/generator-build.yml@<sha>
    with:
      package: comline-codegen-rust
      bin: comline-gen-rust
      component: comline/rust
  # `attest` and `release`, on a tag only: see comline-rust's release.yml.
```

## Checks

`lint.yml` runs actionlint on every workflow here and validates
`renovate-config.json`. `selftest.yml` calls `rust-ci.yml` and `toolchains.yml`
on the fixture crate in `selftest/`. `fuzz.yml` needs the CI image and a
repository's own targets, and `generator-build.yml` needs a generator, so only
actionlint checks them here.

### lint.yml

`lint.yml` is also reusable: a repository calls it to run actionlint on its own
workflows, and optionally to validate a Renovate config.

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `renovate-config` | string | empty | A Renovate config to validate with `--strict`, from the repository root; empty skips the check. |

```yaml
jobs:
  lint:
    uses: ComlineProject/.github/.github/workflows/lint.yml@<sha>
    with:
      renovate-config: renovate.json
```

## License

MPL-2.0 ([LICENSE](LICENSE)). Calling a workflow from here puts no license on your
repository.
