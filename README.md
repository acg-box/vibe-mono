<div align="center">

# Vibe Mono

A Rust CLI template with local checks and release builds for macOS, Linux and Windows.

[![License](https://img.shields.io/badge/License-GPLv3%20or%20later-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-stable-orange.svg)](rust-toolchain.toml)
[![Docs](https://img.shields.io/badge/Docs-OpenWiki-blue.svg)](openwiki/quickstart.md)
[![Release](https://img.shields.io/badge/Release-version%20tag-238636.svg)](.github/workflows/release.yml)

**[Use this template](https://github.com/acg-box/vibe-mono/generate)** · [Quick start](#quick-start) · [Development](#development)

</div>

<a id="usage"></a>
<a id="installation"></a>
<a id="build-from-source"></a>

## Quick Start

Create a repository from the template and clone it. With stable Rust available,
run the sample test from the repository root.

```sh
cargo test --locked
```

The test checks the default message of the sample CLI.
You only need Node.js when you work on the repository tools.

## Customize the Template

Use the Node.js version in [`.node-version`](.node-version) and the npm version in
[`package.json`](package.json). Run the following commands with `cargo-make` available.

```sh
npm ci --ignore-scripts
cargo make list-template-markers
```

The second command lists matches in tracked files. Use the list to review each change.

1. Rename the sample directory under [`apps/`](apps/) and its Cargo package.
   Update the executable name in the [release workflow](.github/workflows/release.yml).
2. Set the project description, authors, homepage and repository in [`Cargo.toml`](Cargo.toml).
   Set the npm workspace name in `package.json`. Review the app data directory in `src/main.rs`
   inside the renamed package.
3. Replace this introduction and setup guide with your product name, a first
   example and the result users should see. Keep links that work for your project.
4. Check the license for your project. Keep the grant, badges and package metadata
   consistent. Preserve licenses for third-party material.
5. Refresh the lockfiles with Cargo and npm. Update generated documentation
   through OpenWiki. Review the remaining matches and run the local checks.

See the [template adoption guide](openwiki/workflows/template-adoption.md) for details.

## Development

<a id="workspace-posture"></a>
<a id="architecture"></a>

### Project Layout

Keep a virtual Cargo workspace at the root, even with one package. Put
each program in `apps/<name>/` and each reusable library in `packages/<name>/`.
Keep the lockfile, common dependencies and lint rules at the root.
Create directories only when the project uses them.

| Path | Purpose |
| --- | --- |
| [`apps/`](apps/) | Runnable products, including the sample CLI |
| `packages/` | Add this directory and the `packages/*` member glob with the first library. |
| [`scripts/`](scripts/) | TypeScript tools for repository maintenance |
| [`openwiki/`](openwiki/quickstart.md) | Architecture, setup and operations |

After adoption, remove the marker scanner, its tests and its task. If the
project has no other TypeScript or JavaScript tools, also remove the Node
configuration and the associated local and release steps. Keep the Rust
dependency checks and tests.

### Local Checks

The [task definitions](Makefile.toml) use stable Rust for builds and tests.
Only Rust formatting uses nightly. See the [tooling guide](openwiki/operations/development.md)
for prerequisites.

| Command | What it does |
| --- | --- |
| `cargo make check` | Check types, apply fixes, format files and run tests |
| `cargo make check-rust` | Check and format Rust and TOML, then run Rust tests without Node.js |
| `cargo make lint` | Apply fixes with Clippy, Oxlint and vstyle |
| `cargo make fmt` | Format Rust, TOML and TypeScript |
| `cargo make test` | Run the Rust and TypeScript tests |
| `cargo make check-deps` | Check unused dependencies, advisories, licenses and the npm lockfile |

Review the diff after `check`, `check-rust`, `lint` or `fmt`. Each can change files.

<a id="release"></a>

### Releases

A new `vX.Y.Z` tag starts the [release workflow](.github/workflows/release.yml).
It checks dependencies, runs tests and verifies the CLI version and commit.
It publishes three archives and their SHA-256 checksums on GitHub.
Publishing to crates.io also requires a public repository and
`PUBLISH_TO_CRATES_IO=true`.

<a id="appreciation"></a>
<a id="additional-acknowledgements"></a>

## Acknowledgements

[Clap](https://github.com/clap-rs/clap) parses the sample CLI arguments.
[Tracing](https://github.com/tokio-rs/tracing) records application events.

## Support Me

If you find this project helpful and would like to support its development, you can buy me a coffee!

Your support is greatly appreciated and motivates me to keep improving this project.

- **Fiat**
    - [Ko-fi](https://ko-fi.com/hack_ink)
    - [Afdian](https://afdian.com/a/hack_ink)
- **Crypto**
    - **Bitcoin**
        - `bc1pedlrf67ss52md29qqkzr2avma6ghyrt4jx9ecp9457qsl75x247sqcp43c`
    - **Ethereum**
        - `0x3e25247CfF03F99a7D83b28F207112234feE73a6`
    - **Polkadot**
        - `156HGo9setPcU2qhFMVWLkcmtCEGySLwNqa3DaEiYSWtte4Y`

Thank you for your support!

---

<div align="right">

### License

<sup>Licensed under [GPL-3.0-or-later](LICENSE).</sup>

</div>
