---
type: Reference
title: Repository Quickstart
description: Routes contributors through repository ownership, prerequisites, common commands, and deeper OpenWiki pages.
tags: [quickstart, repository, validation, routing]
sources:
  - id: openwiki-source-221fbcadfaee50736b8d2109
    resource: repo://.github/workflows/dependencies.yml
  - id: openwiki-source-4d1d392666be6dfdd7a91a2e
    resource: repo://.github/workflows/release.yml
  - id: openwiki-source-7437def7410a3f1ed2549b16
    resource: repo://.node-version
  - id: openwiki-source-27406d23c7732a24a700fbf9
    resource: repo://apps/name_placeholder/Cargo.toml
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-c8b1a2a9f2113ec43d4066da
    resource: repo://Makefile.toml
  - id: openwiki-source-5093b074f16e0b77479219b2
    resource: repo://package-lock.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-b7793decf9d7c9ba48e57e0f
    resource: repo://rust-toolchain.toml
generated: { by: "codex", at: "2026-12-17T15:59:34.348Z" }
verified:
  - by: openwiki/0.10.0
    at: 2026-12-17T15:59:34.348Z
---

# Repository Quickstart

## What This Repository Is

This is a Rust 2024, workspace-first monorepo **template**, not an adopted product. Its runnable Rust example is still named `name_placeholder`, its private npm tool package is still named `name-placeholder-workspace`, public metadata still says `description_placeholder`, and the README contains unfinished product, dependency, configuration, and platform sections. Treat those values as replacement markers, not product facts.

The root Cargo manifest lists `apps/name_placeholder` explicitly. Add new Rust apps to `workspace.members` and inherit the workspace lints in each member. Other apps can use their own build systems. `packages/` is reserved for shared libraries. `scripts/` contains the tracked template-marker inventory and its integration test.

Sources: `README.md`, `Cargo.toml`, `rust-toolchain.toml`, `package.json`, `tsconfig.json`, `apps/name_placeholder/Cargo.toml`, `apps/name_placeholder/README.md`, `scripts/list-template-markers.ts`.

## Start Here

Prerequisites for the common local path:

- Rust via `rust-toolchain.toml` (stable with the minimal profile and only the Clippy component).
- Separately managed nightly rustfmt for the explicit `rustup run nightly` format task.
- Node.js `26.8.1` and npm `11.19.0` through mise; `npm ci --ignore-scripts` installs the repository-local TypeScript compiler, Node type definitions, Oxfmt, Oxlint, and `oxlint-tsgolint` graph from `package-lock.json`.
- `cargo-make` to invoke repository-native tasks.
- `cargo-vstyle` and `cargo-nextest` for source checks. Use Taplo for TOML formatting.
- `cargo-deny` and `cargo-machete` for dependency checks.

Build and run the template CLI:

```sh
cargo build -p name_placeholder
cargo run -p name_placeholder -- --help
cargo run -p name_placeholder -- --placeholder example
```

List tracked template markers through the TypeScript adoption helper:

```sh
npm ci --ignore-scripts
cargo make list-template-markers
```

Run the repository-defined source-validation aggregate:

```sh
cargo make check
```

`cargo make check` runs TypeScript type checking, Clippy, Oxlint, vstyle, nextest and Node tests. Use `cargo make fmt` separately to correct formatting.

After a dependency change, run `cargo make check-deps`. This checks unused Rust dependencies, the Cargo policy in `deny.toml` and npm advisories. It needs network access. The same check runs each Monday and before release publication. See [Operations](operations.md#release-pipeline) for the tag checks and the crates.io opt-in.

## Wiki Map

- [Architecture and Runtime](architecture-and-runtime.md) — workspace ownership, CLI/bootstrap behavior, build metadata, placeholders, and generated/local state.
- [Operations](operations.md) — every repo-native validation and build command, tooling, CI coverage, and failure interpretation.
- [Template Adoption](template-adoption.md) — the ordered procedure for turning this template into a real repository.
- [Knowledge Maintenance](knowledge-maintenance.md) — OpenWiki routing, claim ownership, evidence/drift rules, the migrated documentation decision, and historical context.

## Repository Status And Boundaries

- `apps/` owns runnable products; `packages/` owns reusable packages shared by products. A Rust package under `packages/` is **not** a workspace member until root `Cargo.toml` deliberately includes it.
- `scripts/` owns repository-maintenance TypeScript programs. Root `package.json` and `package-lock.json` own the pinned Node/npm contract plus the local TypeScript, Node type-definition, Oxfmt, Oxlint, and `oxlint-tsgolint` implementations. `tsconfig.json`, `.oxfmtrc.json`, and `.oxlintrc.json` own compiler, formatter, schema, and type-aware lint policy.
- Root `Cargo.toml` owns membership, shared metadata, profiles, lints and dependency versions. Each app selects its dependencies.
- `Makefile.toml` defines the local tasks. `.github/workflows/dependencies.yml` checks dependencies. `.github/workflows/release.yml` builds and publishes tagged releases. No tracked workflow runs the full source checks on pull requests, merge queues or branch pushes.
- `openwiki/` is the sole maintained repository knowledge surface. Do not create a competing `docs/` or wiki root.

## Before Changing Anything

1. Read the page that owns the affected contract.
2. Verify exact behavior in the cited source/config; prefer source when prose conflicts.
3. Preserve ownership boundaries and replace template placeholders consistently.
4. Run the narrowest relevant checks, then `cargo make check` when the required external tools are available.
5. Update the owning OpenWiki page when behavior, commands, layout, status, or workflows change; record durable rationale or drift evidence when appropriate.

Use this page as the agent router and [Knowledge Maintenance](knowledge-maintenance.md) for the full update policy.
