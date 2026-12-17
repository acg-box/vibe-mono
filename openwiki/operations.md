---
type: Reference
title: Operations And Validation
description: Defines local validation, build, release, dependency, and failure-handling operations.
tags: [operations, validation, release, dependencies]
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-221fbcadfaee50736b8d2109
    resource: repo://.github/workflows/dependencies.yml
  - id: openwiki-source-4d1d392666be6dfdd7a91a2e
    resource: repo://.github/workflows/release.yml
  - id: openwiki-source-7437def7410a3f1ed2549b16
    resource: repo://.node-version
  - id: openwiki-source-845ef3fba7d5519c73daee5e
    resource: repo://deny.toml
  - id: openwiki-source-c8b1a2a9f2113ec43d4066da
    resource: repo://Makefile.toml
  - id: openwiki-source-5093b074f16e0b77479219b2
    resource: repo://package-lock.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-b7793decf9d7c9ba48e57e0f
    resource: repo://rust-toolchain.toml
generated: { by: "codex", at: "2026-12-17T15:59:34.348Z" }
verified:
  - by: openwiki/0.10.0
    at: 2026-12-17T15:59:34.348Z
---

# Operations And Validation

## Preconditions

Repository-native tasks are declared in `Makefile.toml` and invoked with `cargo make <task>`. Install only what the selected task needs:

| Tool | Needed by |
| --- | --- |
| Project Rust selection from `rust-toolchain.toml` | Stable toolchain with the minimal profile and Clippy for the Rust lint tasks |
| Separately managed nightly rustfmt | `fmt-rust` through the explicit `rustup run nightly` invocation |
| Node.js `26.8.1` and npm `11.19.0` through mise | Runtime and package-manager bootstrap for npm operations and repository-maintenance scripts |
| Repository-local TypeScript, Node type definitions, Oxfmt, Oxlint, and `oxlint-tsgolint` | Typecheck, TypeScript format, and type-aware lint tasks |
| `cargo-make` | Every `cargo make` entrypoint |
| `taplo` | TOML format tasks |
| `cargo-vstyle` | vstyle tasks and the composite lint/full gates |
| `cargo-nextest` | Rust tests |
| `cargo-machete`, `cargo-deny` and npm | `check-deps` and its individual checks |

The Rust toolchain file selects stable with the minimal profile and Clippy. Install nightly rustfmt separately for `fmt-rust`. Use the exact Node.js and npm versions in `package.json`. Run `npm ci --ignore-scripts` before a TypeScript check or `cargo make check`. The dependency checks can read the lockfiles without `node_modules`.

`Makefile.toml` sets `default_to_workspace = false` and `skip_core_tasks = true`, so repository tasks run from the repository root without per-task workspace overrides or cargo-make core hooks.

## Public Check Aggregate

```sh
cargo make check
```

`check` is the complete cargo-make source-validation aggregate. Its dependencies are `typecheck`, `lint`, and `test`; `typecheck` runs the repository-local TypeScript compiler with `--noEmit`, while lint's Clippy task owns Rust compilation/static analysis and test's nextest task owns Rust tests. It does not inspect or modify formatting; run the separate mutating `cargo make fmt` task when formatting needs correction. `Makefile.toml` establishes the dependency set but does not state a runtime ordering contract. After formatting is corrected, invoke the targeted commands explicitly in this recommended sequence when deterministic, fail-fast diagnosis matters:

```sh
cargo make typecheck
cargo make lint
cargo make test
```

This diagnostic order covers TypeScript typechecking, Rust compilation/static analysis, and tests after formatting has been corrected; it does not change the task definitions. `check` is the public aggregate for source validation, but it no longer includes the deleted Decodex `check-docs` task. Review OpenWiki separately with the focused checks in [Knowledge Maintenance](knowledge-maintenance.md#openwiki-drift-check).

## Complete Task Matrix

| Task | Exact behavior | Mutates files? |
| --- | --- | --- |
| `check` | Composite: `typecheck`, `lint`, `test` | Build/tool caches only |
| `typecheck` | Run `node node_modules/typescript/bin/tsc --noEmit --project tsconfig.json` | Tool cache only |
| `fmt` | Composite: `fmt-rust`, `fmt-toml`, `fmt-typescript` | Yes |
| `fmt-rust` | `rustup run nightly cargo fmt --all` | Yes |
| `fmt-toml` | `git ls-files -z -- '*.toml' \| xargs -0 taplo fmt` | Yes |
| `fmt-typescript` | Run `node node_modules/oxfmt/bin/oxfmt` over `scripts/` and the owned TypeScript JSON configuration files | Yes |
| `lint` | Composite: `lint-rust`, `lint-typescript`, `lint-vstyle` | No |
| `lint-fix` | Composite: `lint-fix-rust`, `lint-fix-typescript`, `lint-fix-vstyle` | Yes |
| `lint-rust` | Rust compilation/static analysis through workspace/all-target/all-feature Clippy with `--locked` and repository deny policy | Build cache only |
| `lint-fix-rust` | Same locked Clippy policy with `--fix --allow-dirty` | Yes |
| `lint-typescript` | Run `node node_modules/oxlint/bin/oxlint scripts` with the checked-in type-aware deny policy | No |
| `lint-fix-typescript` | Run the same local Oxlint path with safe `--fix`; suggestions and dangerous fixes remain disabled | Yes |
| `lint-vstyle` | `cargo --locked vstyle curate --language rust --workspace --all-features --strict` | No |
| `lint-fix-vstyle` | `cargo --locked vstyle tune --language rust --workspace --all-features --strict` | Yes |
| `check-deps` | Run the three dependency checks below | Tool caches only |
| `check-unused` | `cargo machete` | No |
| `check-rust-deps` | `cargo deny --locked --all-features check` | Tool caches only |
| `check-node-deps` | `npm audit --package-lock-only --ignore-scripts` | Tool caches only |
| `list-template-markers` | Run the tracked-file marker inventory through Node.js | No |
| `test` | Composite: `test-rust`, `test-typescript` | Build/tool caches only |
| `test-rust` | `cargo nextest run --locked --workspace --all-targets --all-features` | Build cache only |
| `test-typescript` | `node --test` over the discovered `*.test.ts` files | Tool cache only |

Each Rust member inherits `[workspace.lints]` from `Cargo.toml`. Both Clippy tasks pass `-D warnings` for all features and targets. `clippy.toml` allows unwraps in tests, sets a 120-line threshold and warns on wildcard imports. Rust formatting uses nightly features. Taplo preserves the order of the command arguments in `Makefile.toml`.

TypeScript checks strict types, indexed access, optional properties, control flow and syntax that Node can erase. Oxlint uses `oxlint-tsgolint` for type-aware rules. The task treats warnings and unused suppression directives as errors. Oxfmt formats the TypeScript files. `.npmrc` disables install scripts and saves new versions with `~`. The lockfile records exact versions.

History: commit `452039e` separated `cargo check` from Clippy and made task contracts explicit; `b250fc0` split vstyle wrappers by language for monorepo extension.

Sources: `Makefile.toml`, `clippy.toml`, `.rustfmt.toml`, `.taplo.toml`, `tsconfig.json`, `.oxfmtrc.json`, `.oxlintrc.json`, `.npmrc`; history: commits `452039e`, `b250fc0`.

## TypeScript Template Maintenance

Install the exact development graph and list every tracked template marker:

```sh
npm ci --ignore-scripts
cargo make list-template-markers
```

The marker script forwards `git grep` output as `path:line:text` records. A marker record means the repository still contains template identity. No marker records means no configured marker was found; cargo-make can still print its own task status. Both inventory results are successful; inability to execute Git or another Git failure fails the task. The helper scans all tracked files, so it does not read untracked or ignored secret-bearing files.

Before Node/npm is installed, use the equivalent scoped `rg` fallback from [Template Adoption](template-adoption.md#1-establish-identity-and-inventory). Keep that fallback for bootstrap only; `list-template-markers` owns the installed repository command.

Sources: `scripts/list-template-markers.ts`, `scripts/list-template-markers.test.ts`, `Makefile.toml`, `openwiki/template-adoption.md`.

## Build, Install, Run, And Bundle

Common Cargo commands are not cargo-make tasks:

```sh
cargo build -p name_placeholder --locked
cargo build --release -p name_placeholder --locked
cargo install --path apps/name_placeholder --locked --force
cargo run -p name_placeholder --locked -- --help
```

- Default release output: `target/release/name_placeholder` (or `.exe`).
- Targeted release output: `target/<triple>/release/name_placeholder` (or `.exe`).
- macOS app bundling is optional and requires `cargo-bundle`; run it from `apps/name_placeholder/` as documented in the README.
- Release reproducibility relies on `--locked`; an out-of-date lockfile is a release blocker rather than permission to omit the flag.

Sources: `README.md`, `Cargo.toml`, `.github/workflows/release.yml`.

## Local Validation Policy

No tracked GitHub Actions workflow validates pull requests, merge queues, or branch pushes. Run `cargo make check` locally before integration; this repository does not define an independent hosted reproduction of that result.

## Dependency Checks

Run `cargo make check-deps` after a dependency change. The command needs network access for current advisory data. It does not apply fixes. Review a cargo-machete finding before removing a dependency. Check feature flags and target-specific code first.

`deny.toml` rejects yanked crates, wildcard dependencies and unknown registries or Git sources. It lists permitted licenses and reports duplicate versions as warnings. Review the dependency path before updating the lockfile. The npm audit includes development tools.

The read-only workflow in `.github/workflows/dependencies.yml` runs at 05:17 UTC each Monday and when the release workflow calls it. Dependabot proposes updates for Cargo, npm and GitHub Actions. Its npm group includes `@types/node`, Oxfmt, Oxlint, `oxlint-tsgolint` and TypeScript. Review the resolved versions in both lockfiles. Keep external actions pinned to verified commits.

## Release Pipeline

A tag in the form `v<major>.<minor>.<patch>` starts the release workflow.

1. Run the dependency workflow and the three native builds. Each build selects its Rust target, removes the cached app output and builds `name_placeholder` with `--release --locked`. Apple arm64 and Windows x86_64 MSVC use the platform linker. Linux x86_64 GNU uses the verified mold archive. Keep its version and checksum together.
2. Compare the package name, version without the tag's `v` prefix, commit SHA and target with the binary's `--version` output. On Linux, also verify the mold version in the ELF `.comment` section.
3. Upload the two ZIP files and the Linux tarball without another archive layer. GitHub keeps these build artifacts for one day.
4. After all builds and dependency checks pass, verify the downloaded digests, names, count and archive integrity. Only the release job can write repository contents and discussions. It publishes the three files with generated notes and starts an Announcements discussion.
5. For crates.io publication, set the repository variable `PUBLISH_TO_CRATES_IO` to `true` and configure the `CARGO_REGISTRY_TOKEN` secret. The job runs only after the GitHub release succeeds. Only the `cargo publish` step receives the token. If this step fails, check the registry and the existing GitHub release before retrying.

The workflow file defines the current publication order. For identity changes, keep package names, archive paths and the CLI version text consistent across the manifest, build and release checks.

Sources: `.github/workflows/release.yml`, `.github/actions/install-mold/action.yml`, `.github/actions/install-mold/install-mold.sh`, `Cargo.toml`, `apps/name_placeholder/Cargo.toml`.

## Reusable mold Action

`.github/actions/install-mold` is the template's reusable composite action for
installing mold on Linux CI runners. It derives the host archive architecture,
downloads the official archive over HTTPS, verifies the caller-supplied SHA-256
digest and reported version, and exposes `mold_libexec` and `mold_binary`
outputs. It does not replace `/usr/bin/ld` or change the runner's global linker.
The action fails closed on non-Linux hosts, unsupported architectures, missing
tools, checksum mismatch, archive layout mismatch, and version mismatch.

The template Release workflow uses the local action. An adopted repository should
reference the public action from `acg-box/vibe-mono` at a reviewed full commit
SHA:

```yaml
- id: mold
  uses: acg-box/vibe-mono/.github/actions/install-mold@93305bc90481fef8163ea970e026c08197824f64
  with:
    version: 2.41.0
    sha256: <digest-for-the-host-architecture>
```

Keep the version and digest together. If the downloaded binary lacks
`libatomic.so.1`, the action installs Debian/Ubuntu's `libatomic1` package with
`apt-get` and passwordless `sudo` when needed; other distributions must provide
it. The action installs mold; each caller must still select it explicitly in its
compiler or Cargo linker configuration and verify the final artifact. The
upstream `rui314/setup-mold` action remains an alternative for repositories that
accept its contract, but this wrapper keeps the template's checksum,
no-global-linker, and fail-closed requirements.

## Failure Interpretation

- Missing command/tool: satisfy the prerequisite; do not rewrite the task to bypass the expected tool without a deliberate contract change.
- Formatting issue: run `cargo make fmt`, inspect changes, then rerun `cargo make check`.
- Rust compilation failure: resolve Clippy compilation/features/targets before interpreting downstream lint/test noise.
- TypeScript check failure: resolve compiler diagnostics under the pinned Node/TypeScript versions before interpreting type-aware lint noise.
- Clippy/vstyle failure: fix directly or use the matching `lint-fix*` task, then review all mutations before rerunning read-only gates.
- Oxlint failure: fix the diagnostic directly or use `lint-fix-typescript` for safe fixes only; review every mutation before rerunning compiler, lint, and tests.
- Test failure: treat as a regression or broken assumption in the current diff until evidence shows an environment/tool issue.
- Release failure: distinguish mold download/integrity/provenance, platform build, packaging/path, GitHub publication, and crates.io publication; they have different ownership and dependency edges.

Before merge, run `cargo make fmt` when formatting needs correction, then prefer `cargo make check` plus the focused OpenWiki drift checks and any release-specific dry checks justified by the changed surface. Record unavailable tools and unrun checks explicitly rather than claiming readiness.
