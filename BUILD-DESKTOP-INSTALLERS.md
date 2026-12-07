# Build Your Own Cap Desktop Installers (A–Z)

A beginner-friendly guide for this fork, `vcabis/Cap-Desk-fork`, to get to locally testable Linux `.deb`, macOS `.dmg`, and Windows `.exe` installers through GitHub Actions.

> **Status:** planning and diagnosis only. The existing workflows have not been renamed or edited. The workflow organization below is a proposal to review before applying it. The one change made in this task is this guide.
>
> **Important:** This produces artifacts from your fork; it does not publish an official Cap release. For personal testing you can use unsigned installers. Public distribution requires platform signing/notarization and the release secrets described below.

## Contents

1. [Current state and diagnosis](#1-current-state-and-diagnosis)
2. [Proposed workflow organization](#2-proposed-workflow-organization)
3. [A–Z: the complete process](#3-a-z-the-complete-process)
4. [Workflow implementation plan](#4-workflow-implementation-plan)
5. [Download and test the artifacts](#5-download-and-test-the-artifacts)
6. [Troubleshooting](#6-troubleshooting)
7. [Assumptions and limitations](#7-assumptions-and-limitations)
8. [References](#8-references)

## 1. Current state and diagnosis

The repository is already a fork of `CapSoftware/Cap`, and the default branch is `main`. The desktop app that ships from version 0.6.1 onward is the native Rust/GPUI app in `apps/desktop-gpui`; it is not the old Tauri UI. Tauri CLI is still used as a **packager**, as documented in `apps/desktop-gpui/README.md`.

The custom workflow currently in `.github/workflows/desktop-build.yml`:

- runs on `workflow_dispatch` (manual launch);
- builds helper binaries and `cap-gpui`;
- uploads executables, not installers;
- does not invoke the platform bundling scripts;
- uses `if-no-files-found: warn`, so it could appear successful without the intended package.

The first run, [Build Desktop Apps run 1](https://github.com/vcabis/Cap-Desk-fork/actions/runs/47679027618), failed compiling Rust crate `libspa` with type/missing-field errors. That happens before the intended installer artifacts are produced. The log excerpt available in this review does not prove which exact environment mismatch caused those errors. Do not paper over this by switching to a newer Linux image: the app's package is intentionally built on Ubuntu 22.04 to keep the glibc floor compatible with older supported distributions.

### Confirmed build pipeline pieces

- `scripts/setup.js` downloads/prepares platform native libraries and writes Cargo configuration. Set `RUST_TARGET_TRIPLE` before running it.
- `scripts/prepare-gpui-dependency.sh` checks out the pinned Zed/GPUI source and applies this fork's patches **beside** the repository at `../zed-cap`.
- `scripts/build-desktop-binaries.sh <target>` builds the Cap helper binaries (muxer and CLI sidecars).
- `scripts/bundle-gpui.mjs <target> ...` builds/stages the GPUI app and invokes the Tauri bundler for the current host platform.
- `scripts/stage-pipewire-headers.sh` stages pinned PipeWire headers for Linux; the workflow needs to add its output to `PKG_CONFIG_PATH` before Rust compilation.
- `scripts/build-linux-packages.mjs` performs extra Linux package finalization and requires `TAURI_SIGNING_PRIVATE_KEY`. It is part of the production-style path, not a no-secret first build.

## 2. Proposed workflow organization

**Review this structure before making workflow changes.** GitHub Actions only discovers workflow YAML directly inside `.github/workflows/`. Moving the old workflow files to a sibling archive directory preserves their contents but stops them from being parsed or manually dispatched.

### Target layout

```text
.github/
  workflows/
    custom-desktop-build.yml       # only personal build workflow; manual dispatch
  workflows-archive/
    original-arch-package.yml
    original-baseline-diff.yml
    original-ci.yml
    ...                            # every other pre-existing workflow, unchanged content
    original-desktop-release.yml
    original-publish.yml
    original-publish-nightly.yml
    original-promote-nightly.yml
  actions/                          # keep reusable composite actions in place
    install-desktop-deps/
    setup-js/
    setup-rust-cache/
```

The proposed `custom-desktop-build.yml` is a renamed version of the existing personal `desktop-build.yml`, changed to produce installers. All other currently listed workflows are classified as `original-*` for archival unless you identify another one as yours. No original file is to be discarded.

### Safe move procedure and dependency checks

1. In GitHub, open **Actions**, select each original workflow, open its `…` menu, and choose **Disable workflow** before moving files. Check for and cancel any runs that you do not want to continue. This closes the dispatch/schedule window while you reorganize.
2. In your local clone or the GitHub web editor, move each existing original file from `.github/workflows/` to `.github/workflows-archive/` and prefix its basename with `original-`. Preserve its YAML content exactly. Do not put the archive inside `.github/workflows/` or in a subdirectory beneath it.
3. Move the current personal workflow from `.github/workflows/desktop-build.yml` to `.github/workflows/custom-desktop-build.yml` and change it only as described in this guide.
4. Check for references before moving: the existing `publish.yml`, `publish-nightly.yml`, and `promote-nightly.yml` call `./.github/workflows/desktop-release.yml`. Archiving **all four** together makes those callers inert too, because they are outside the discovery directory. If you choose to keep any caller active, its reusable workflow reference must be updated to a real active workflow, and its release secrets/permissions reviewed first.
5. Keep `.github/actions/**` where they are. Composite actions are not workflows and continue to be reusable by a custom workflow.
6. Search the repo for `.github/workflows/<old-name>` and `workflow_run`/workflow-name references. Also inspect repository **Settings → Branches / Rules** for required status checks tied to a workflow name that will disappear. Update or remove those checks intentionally; otherwise merges can remain blocked.
7. After the archive, open **Actions** and verify only the custom build is active/dispatchable. The archived YAML files should remain browsable in Code, but must not appear as runnable workflows.

> **Why move them outside `.github/workflows/`?** Merely prefixing a YAML filename with `original-` while leaving it in that directory does not disable its triggers. GitHub still discovers a workflow based on its YAML content. Moving it outside the discovery directory is the reliable opt-out while preserving its full contents.

### Current workflow inventory reviewed

The current `.github/workflows/` listing contains: `arch-package.yml`, `baseline-diff.yml`, `ci.yml`, `database-profile-reliability.yml`, `desktop-build.yml`, `desktop-release.yml`, `docker-build-media-server.yml`, `docker-build-web.yml`, `engine-verify-label.yml`, `engine-verify-os.yml`, `engine-verify.yml`, `glass-probe.yml`, `gpui-app-bench.yml`, `gpui-bench.yml`, `gpui-profile.yml`, `infra-database.yml`, `instant-reliability.yml`, `linux-desktop-reliability.yml`, `meetings-reliability.yml`, `merge-queue.yml`, `perf-budget.yml`, `performance-regressions.yml`, `picker-smoke.yml`, `promote-nightly.yml`, `publish-chrome-extension.yml`, `publish-nightly.yml`, `publish.yml`, `status.yml`, `sync-tests.yml`, `test-self-hosting.yml`, `validate-migration-journal.yml`, `verify-crash.yml`, `verify-recording-probe-ab.yml`, `verify-recording.yml`, `windows-recording-encoder.yml`, and `windows-targets.yml`.

`desktop-build.yml` is the known personal workflow from the current task. Confirm whether any additional workflows are your own before labeling them `original-*`.

## 3. A–Z: the complete process

### A — Fork the source repository

Already done. The source is `CapSoftware/Cap`; your fork is `vcabis/Cap-Desk-fork`. If starting again, open the source repo on GitHub and click **Fork** → **Create fork**.

### B — Create a safe working branch

In the repo page, use the branch selector (currently `main`) → **View all branches** → **New branch**. Name it, for example, `build/desktop-installers`, based on `main`. Make workflow and guide edits on this branch so you can review a diff before merging.

### C — Review Actions and the failed run

Open **Actions** → **Build Desktop Apps** → run 1. Record the first actual `error:` lines and the step heading above them. In this run the reported failure is in `libspa`; do not start changing package settings until Rust compilation is green.

### D — Decide the intended distribution

For this guide, the output goal is one x64 Linux `.deb`, one Apple Silicon `.dmg`, and one x64 Windows NSIS `.exe` installer. Extra architectures and signed public releases are out of scope initially.

### E — Propose and approve workflow organization

Use the archive layout in section 2. Disable original workflows in Actions, preserve/move them outside the discovery directory, check references and branch protections, and keep only the custom installer workflow active. Do not rename/move before deciding whether any original CI checks or release behavior are still required.

### F — Fix the Linux `libspa` failure

In the Linux job, after the PipeWire staging command and before compilation, temporarily add diagnostics:

```bash
pkg-config --modversion libpipewire-0.3 libspa-0.2
pkg-config --variable=includedir libspa-0.2
pkg-config --cflags libspa-0.2
```

Confirm the include directory and flags point at the staged PipeWire/SPA headers from `scripts/stage-pipewire-headers.sh`, not an unintended system header tree. Ensure the script's printed directory is appended to `$GITHUB_ENV` as `PKG_CONFIG_PATH` and that all subsequent commands inherit it. Re-run the workflow. If `libspa` still fails, use the *first* compiler error and Cargo's resolved/locked crate versions to determine whether the Rust PipeWire crate and staged headers are incompatible; make the smallest compatible dependency/header pin and test it. Do not silently upgrade/downgrade PipeWire, remove the staging step, or build against Ubuntu 24.04 without validating the resulting glibc floor.

### G — Configure access and secrets

For a private build, GitHub-hosted runners and artifact upload generally need no release secrets. In the repository, open **Settings → Secrets and variables → Actions** only if you later choose signing/release steps. Never paste secrets into YAML, logs, or this guide.

The production Linux finalizer requires `TAURI_SIGNING_PRIVATE_KEY`. Public macOS distribution needs Apple Developer signing and notarization credentials. Windows Authenticode signing in the production workflow uses SignPath credentials. These are optional for personal, unsigned testing and should not be added until needed.

### H — Prepare the repo checkout and tools

The custom job must use a supported host runner per platform, checkout your selected commit, set Node 24, Bun 1.4.4, and Rust 1.95.0 for the GPUI build. Linux runner: Ubuntu 22.04; macOS runner: macOS 15 (Apple Silicon); Windows runner: Windows Server 2022. Each runner can package only its native platform in `bundle-gpui.mjs`—this is not one cross-compilation job.

### I — Install native Linux prerequisites

Keep the repository composite action step `uses: ./.github/actions/install-desktop-deps` on Linux. Then stage the pinned PipeWire headers:

```bash
dir="$(bash scripts/stage-pipewire-headers.sh "$RUNNER_TEMP/pipewire-headers")"
echo "PKG_CONFIG_PATH=$dir${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}" >> "$GITHUB_ENV"
```

The `$GITHUB_ENV` value is available to later workflow steps, not the current step.

### J — Install JavaScript workspace dependencies

Run `bun install --frozen-lockfile` at the repository root. This uses the committed lockfile. Do not use `bun install` without the frozen flag in CI.

### K — Prepare native dependencies

Set `RUST_TARGET_TRIPLE` to the current matrix target, then run `node scripts/setup.js`. It stages FFmpeg and ONNX Runtime (plus DXC/VC runtime on Windows), writes `.cargo/config.toml`, and may take time on a cold runner. Do not commit generated machine-specific `.cargo/config.toml` or downloaded `target/` outputs.

### L — Prepare patched GPUI

Run:

```bash
node scripts/sync-desktop-versions.mjs
./scripts/prepare-gpui-dependency.sh
```

The second command creates/updates `../zed-cap`, a sibling checkout, then applies the patches in `apps/desktop-gpui/patches/`. The `patch` table in the GPUI Cargo manifest points there; it is not a missing file inside the fork.

### M — Build the helper sidecars

Run:

```bash
./scripts/build-desktop-binaries.sh "$RUST_TARGET_TRIPLE"
```

This produces platform-specific `cap-muxer` and `cap-cli` binaries under the app's `binaries/` directory. They are required in the installer; uploading `cap-gpui` alone is not a complete app.

### N — Build and package on the matching OS

Use the repository's packaging script, not a bare `cargo build` followed by an upload:

```bash
# Linux runner
node scripts/bundle-gpui.mjs x86_64-unknown-linux-gnu --bundles deb

# Apple Silicon macOS runner
node scripts/bundle-gpui.mjs aarch64-apple-darwin --bundles app,dmg

# Windows x64 runner
node scripts/bundle-gpui.mjs x86_64-pc-windows-msvc --bundles nsis
```

Set `RUST_TARGET_TRIPLE` in the job environment and create the root `.env` required by the existing packaging command. Start with a minimal, non-secret production-mode `.env` only after checking the actual Tauri configuration and packaging scripts for referenced variables; do not copy production secrets from upstream. The production workflow has a more elaborate `.env` because it creates updater/release metadata. If bundling reports a missing env variable, identify which config reads it and add only a safe build-time value or a GitHub Actions secret as appropriate.

`bundle-gpui.mjs` uses the host platform and rejects mismatched target/runner pairs. On Linux, direct bundling is the unsigned first-build route. The production wrapper `scripts/build-linux-packages.mjs` additionally finalizes `.deb`/RPM/AppImage outputs and requires `TAURI_SIGNING_PRIVATE_KEY`; its default output set includes more than the `.deb` requested here.

### O — Upload package artifacts

Replace the current raw-binary upload step with `actions/upload-artifact@v4`. Use these paths and make missing files a hard failure:

```text
apps/desktop-gpui/target/x86_64-unknown-linux-gnu/release/bundle/deb/*.deb
apps/desktop-gpui/target/aarch64-apple-darwin/release/bundle/dmg/*.dmg
apps/desktop-gpui/target/x86_64-pc-windows-msvc/release/bundle/nsis/*.exe
```

Give each artifact a clear name such as `cap-linux-deb`, `cap-macos-arm64-dmg`, and `cap-windows-x64-installer`. Set `if-no-files-found: error` and a reasonable retention period. Upload each platform's artifact in its own matrix job.

### P — Test the workflow without releasing

Commit the custom workflow and this guide on the working branch. Open **Actions → custom-desktop-build → Run workflow**, select your branch, and start it. Inspect each matrix job independently. A green raw Rust compile is not enough: confirm the package file exists and the package step succeeded.

### Q — Check generated packages

Use an explicit `test -s`/PowerShell `Test-Path` check before upload. For `.deb`, inspect metadata with `dpkg-deb -I file.deb` and contents with `dpkg-deb -c file.deb`. For `.dmg`, ensure exactly one non-empty `.dmg` exists. For Windows, ensure the NSIS `.exe` exists and is non-empty.

### R — Review the security/signing boundary

Unsigned artifacts are suitable for controlled personal testing. They will not carry the same publisher trust as signed release downloads. Never claim unsigned packages are notarized, Authenticode-valid, or production-ready. Do not add a publish/release action as part of this build-only workflow.

### S — Download artifacts

Open the successful Actions run, scroll to **Artifacts**, and download each platform ZIP. Extract it locally to reveal the `.deb`, `.dmg`, or `.exe` inside. Artifacts expire according to the retention set by the workflow.

### T — Test the Linux `.deb`

On a compatible x86_64 Debian/Ubuntu machine or VM, install with the system package installer (or `sudo apt install ./<file>.deb`) and launch Cap from the desktop app launcher. Use a disposable VM first. If dependencies are reported missing, inspect the package `Depends` field and the runtime libraries; do not blindly install unrelated FFmpeg development packages to fix an installed app.

### U — Test the macOS `.dmg`

On Apple Silicon macOS 12.3 or later, open the disk image, drag Cap to Applications, then launch it. Unsigned builds may be blocked or show an unidentified-developer warning; this is expected for unsigned personal builds and is not evidence the package is notarized. Test screen/audio permissions on the target Mac.

### V — Test the Windows `.exe`

On Windows x64, run the NSIS installer and launch Cap. An unsigned installer may show Windows SmartScreen/unknown-publisher warnings. This differs from a broken installer; do not distribute it as a trusted public build.

### W — Validate actual functionality

Confirm the app opens and the target OS permits its screen/microphone permissions. Basic install success is not a complete functional test. Screen recording, camera, media codecs, and GPU rendering are platform-sensitive.

### X — Diagnose failed jobs by the first real error

Open the failed matrix job, locate the first compiler or packaging error (not the final “exit code 1”), and classify it: dependency/toolchain, missing native library/header, bundler config, absent binary sidecar, or signing requirement. Use section 6 and fix that category only.

### Y — Review and merge your changes

In **Pull requests → New pull request**, compare your working branch with `main`. Review the workflow file moves, references, branch protection checks, artifacts, and the guide. Merge only when the custom build is reproducible and originals are safely archived.

### Z — Keep this guide current and retain working artifacts

Download the successful artifacts before retention expires. Update this single guide whenever a workflow, target, toolchain, secret requirement, output path, or troubleshooting result changes. Record the exact tested commit and platform in the status block at the top. The end state is one `.deb`, one `.dmg`, and one Windows `.exe` that have each been installed/launched on their matching systems.

## 4. Workflow implementation plan

The existing custom workflow should be revised rather than copied as a raw Rust build. Its job steps should follow this order:

1. `actions/checkout@v4`.
2. Linux only: `./.github/actions/install-desktop-deps`, then stage PipeWire headers and export `PKG_CONFIG_PATH`.
3. Set up Rust 1.95.0 and the matrix target; set up Node 24 and Bun 1.4.4.
4. `bun install --frozen-lockfile`.
5. Set `RUST_TARGET_TRIPLE` and run `node scripts/setup.js`.
6. `node scripts/sync-desktop-versions.mjs` and `./scripts/prepare-gpui-dependency.sh`.
7. `./scripts/build-desktop-binaries.sh "$RUST_TARGET_TRIPLE"`.
8. Invoke exactly one OS-specific `bundle-gpui.mjs` command from section N.
9. Assert the expected package exists; upload the package directory with `if-no-files-found: error`.

Before implementing the `.env` step, check environment substitutions in `apps/desktop-gpui/tauri.conf.json`, platform config files generated by setup, and the bundling scripts. The current workflow skips `.env` preparation, whereas the macOS packaging helper explicitly invokes dotenv against the root `.env`. This is a configuration gap to resolve, not a reason to commit a real `.env`.

### Linux compile acceptance criteria

The build is not ready to package until all are true:

- the pinned staged PipeWire/SPA `pkg-config` files are being selected;
- the `libspa` Rust compilation succeeds on the supported Linux runner;
- the app links against the intended FFmpeg/native dependency bundle;
- the `.deb` exists, has sensible `Depends`, installs, and launches on the target baseline.

## 5. Download and test the artifacts

### Expected output names/locations

Tauri may add version and architecture to actual filenames. Do not hard-code the display filename; upload the matching package glob.

| Runner | Target | Package output directory | Expected format |
|---|---|---|---|
| Ubuntu 22.04 x64 | `x86_64-unknown-linux-gnu` | `apps/desktop-gpui/target/x86_64-unknown-linux-gnu/release/bundle/deb/` | `.deb` |
| macOS 15 Apple Silicon | `aarch64-apple-darwin` | `apps/desktop-gpui/target/aarch64-apple-darwin/release/bundle/dmg/` | `.dmg` |
| Windows 2022 x64 | `x86_64-pc-windows-msvc` | `apps/desktop-gpui/target/x86_64-pc-windows-msvc/release/bundle/nsis/` | installer `.exe` |

### What “working” means here

The GitHub workflow can verify file creation and package metadata, but it cannot prove the packaged desktop app works on every physical machine. Install and launch each artifact on its own OS, check permissions, and test recording/media functions. Keep the matching target architecture in mind: Apple Silicon DMG is not the Intel Mac build.

## 6. Troubleshooting

### `libspa` fails with Rust type or missing-field errors

- Confirm the first compiler error and the actual job step in the Actions log.
- Print `pkg-config --modversion libpipewire-0.3 libspa-0.2`, `--variable=includedir libspa-0.2`, and `--cflags libspa-0.2` after staging.
- Confirm `PKG_CONFIG_PATH` persisted via `$GITHUB_ENV`; a variable exported in one `run` step alone does not persist to later steps.
- Confirm the Rust dependency lock resolves a crate compatible with the staged PipeWire API. If it does not, pin a compatible version pair and run the Linux build again.
- Do not install Ubuntu FFmpeg `-dev` packages: `.github/actions/install-desktop-deps/action.yml` warns this can make the linker use an FFmpeg soname that does not match the shipped bundle.

### `bundle-gpui` says wrong platform/target

Run each target on its native OS runner. `scripts/bundle-gpui.mjs` intentionally checks `process.platform` against the target.

### Missing GPUI path or patch failure

Run `./scripts/prepare-gpui-dependency.sh` from the repository root and verify the sibling checkout exists at `../zed-cap`. Do not replace the pinned GPUI revision or omit the repository patches.

### Missing sidecar binary

Run `scripts/build-desktop-binaries.sh` for the *same* target used by the package job. The filename includes the target triple; a sidecar from a different target cannot be used.

### Linux bundler reports a missing `.env` or signing key

The macOS helper loads `../../.env`; create a build-only env file from the exact non-secret values referenced by this fork's config. The production Linux finalization wrapper requires `TAURI_SIGNING_PRIVATE_KEY`; direct `bundle-gpui` packaging avoids that updater-signing requirement. Never use a placeholder secret or commit an actual private key.

### Artifact upload says no files found

Check the preceding package command and the output path under the target-specific `release/bundle/<format>/` directory. Keep `if-no-files-found: error`; weakening it can hide a packaging failure.

### App installs but does not launch

Check OS runtime dependencies, bundled sidecars and dynamic library resolution. Inspect Linux `.deb` metadata and contents. On macOS check Gatekeeper/signing status and app permissions. On Windows check the installer contents and missing runtime DLLs. The release workflow includes extensive platform-specific verification; a minimal build-only pipeline does not automatically inherit those checks.

## 7. Assumptions and limitations

- The intended architecture is Linux x64, Apple Silicon macOS, and Windows x64. Intel macOS requires another build job with target `x86_64-apple-darwin` on a macOS runner.
- The first desired Linux output is an unsigned/directly bundled `.deb`; the repository's production package wrapper adds finalization and updater signing requirements.
- The public `desktop-release.yml` encodes a release pipeline with secrets and publishing behavior. It should not be run casually from a personal fork. The proposal archives it and its callers together unless you explicitly want to maintain release publishing.
- No exact root cause is asserted for the observed `libspa` errors because the available log excerpt establishes the compiler failure but not whether headers or resolved dependency versions are mismatched.
- GitHub Actions run with the fork's permissions, billing limits, secrets, and runner availability. Check Settings and Actions usage if a job is blocked before it starts.

## 8. References

- [Cap repository (source)](https://github.com/CapSoftware/Cap)
- [This fork](https://github.com/vcabis/Cap-Desk-fork)
- [GPUI desktop README](https://github.com/vcabis/Cap-Desk-fork/blob/main/apps/desktop-gpui/README.md)
- [Current custom workflow](https://github.com/vcabis/Cap-Desk-fork/blob/main/.github/workflows/desktop-build.yml)
- [Production release workflow](https://github.com/vcabis/Cap-Desk-fork/blob/main/.github/workflows/desktop-release.yml)
- [Tauri v2 bundling documentation](https://v2.tauri.app/distribute/)
- [GitHub: Fork a repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub: Disable and enable workflows](https://docs.github.com/en/actions/using-workflows/disabling-and-enabling-a-workflow)
- [GitHub: Store and share data with workflow artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts)
- [Rust: Install Rust](https://www.rust-lang.org/tools/install)
