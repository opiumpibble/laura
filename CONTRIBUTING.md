# Contributing to LAURA

Thank you for helping improve LAURA! LAURA is a fork of [AURA](https://github.com/nogueiraaaabb/aura)
(the `larp` lineage of Xbox Series-to-Windows compatibility layers), maintained by
[@opiumpibble](https://github.com/opiumpibble). It targets NVIDIA GPUs on Windows
(GTX 16 series / DXR 1.0 and newer). Please follow these guidelines so changes can be
reviewed and merged quickly and safely.

> The upstream projects (larpcity/larp, nogueiraaaabb/aura) run their own contribution
> processes, maintainer teams and release channels; those do not apply to this fork.
> For the engine's full history see [docs/README-larpcity.md](docs/README-larpcity.md).

## Pull Request Rules

1. **Keep PRs small and focused.** One PR = one bug fix, optimization, or feature. Large multi-feature PRs are hard to bisect and will be asked to split.
2. **Never break Windows NVIDIA (`main`), LAURA's target platform.** Any AMD-only or Linux/Wine-only code must stay cleanly vendor-gated (`is_amd()`, `on_wine()`) — this fork has no separate release branches.
3. **State cache impact honestly.** Any change to `crates/larp-shader/` or `shaders/` invalidates users' compiled shader/pipeline caches — note `NONE`, `PARTIAL`, or `FULL` in the PR template.
4. **Add tests and report real hardware honestly.** Always run:
   ```pwsh
   cargo test --workspace
   cargo check --workspace --features diagnostics
   cargo build --release -p larp
   ```
   Clearly state whether a change was tested in-game (and on which GPU/driver/OS) or unit-tested only.
5. **Respect the PSO blob scoping invariant (upstream PR #376).** Native Windows PSO blobs must stay scoped by adapter, driver version, and PIX mode (`legacy_windows_blobs_are_ignored_and_incomplete_identity_reuses_only_memory` must pass).
6. **Pure LF on Linux scripts.** All files under `linux/` must use LF line endings and pass `bash -n`.
7. **Zero copyrighted or binary files.** Never commit `.exe`, `.dll`, `.pdb`, game files, dumps, keys, or piracy/repack links. All contributions are licensed under **GPL-3.0-or-later**.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/): a type, optionally a
scope, then a short imperative description — e.g. `fix: wait for the loading-screen
allocation`, `docs(readme): correct the branch reference`, `chore: bump toolchain`.
Types in use: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

## Reporting issues

Open an issue with the bug or feature template and attach `zip-logs` output plus your
GPU, driver version, CPU, RAM, and OS build. Reports without logs and hardware details
are hard to diagnose and may be closed as incomplete.
