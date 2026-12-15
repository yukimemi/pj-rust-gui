# pj-rust-gui

A [Kata](https://github.com/yukimemi/kata) layer for native Rust desktop binaries, based on the distribution requirements of Mihari. Compose it after `pj-base` and `pj-rust`, not alongside `pj-rust-cli`.

```sh
kata init github.com/yukimemi/pj-presets:rust-gui
```

The shared Rust layer supplies CI, format and lint settings, and version tagging. This layer adds a desktop release workflow for x86-64 Linux (glibc), x86-64 Windows (MSVC), and Apple Silicon macOS. The Linux build uses GNU instead of static musl so a GUI can load OpenGL and window-system libraries at runtime. The workflow uploads ZIP or tar.gz archives of the binary; it does not create installers, sign binaries, or run a GUI in a headless job.

The binary name defaults to the repository name. Set the GitHub Actions variable `RUST_GUI_BIN_NAME` if the names differ. Tag pushes create a GitHub Release. Publishing to crates.io is opt-in: set `RUST_GUI_PUBLISH=true` and provide the `CARGO_REGISTRY_TOKEN` secret to enable it. The toolkit, artwork, Windows resource script, and native runtime dependencies belong to the application.

## Native build dependencies

To install native build dependencies, commit a repository-owned composite action at `.github/actions/setup-build-deps/action.yml`. The desktop release workflow runs it after checkout and Rust toolchain setup, before building on each matrix runner and before `cargo publish` when publishing is enabled (Cargo normally verifies the package by building it). The asset-only release job does not run it.

The file's presence is the only opt-in: the workflow skips the step if the file is absent and passes no inputs or extra variables. The filename must be `action.yml`; `action.yaml` does not match the workflow's file check.

Use `runner.os` in the action to install only the packages needed on each OS; the publish job has no matrix context. To make changes available to later Cargo steps in the same job, append `NAME=value` lines to `$GITHUB_ENV` and append directory paths, one per line, to `$GITHUB_PATH`. Keep Cargo build outputs under the checkout's `target/` directory, where archive steps expect them, and do not rely on a shared build cache.

For example, a repository that needs `pkg-config` on Linux could use this `.github/actions/setup-build-deps/action.yml`:

```yaml
name: Set up build dependencies
description: Install repository-specific native build dependencies
runs:
  using: composite
  steps:
    - name: Install pkg-config on Linux
      if: runner.os == 'Linux'
      shell: bash
      run: |
        sudo apt-get update
        sudo apt-get install -y --no-install-recommends pkg-config
```

## License

MIT.
