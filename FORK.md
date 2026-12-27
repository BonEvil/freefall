# Maintaining the Linux development fork

[BonEvil/freefall](https://github.com/BonEvil/freefall) tracks
[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall).
Both use `main`. Keep fork-specific edits small and preserve the [MIT license](LICENSE)
and Freefall contributors' attribution.

## Bring upstream changes into the fork

Start with a clean clone of the fork. Configure the fetch source once.

```sh
git clone https://github.com/BonEvil/freefall.git
cd freefall
git remote add upstream https://github.com/walidboulanouar/freefall.git
git remote set-url --push upstream DISABLED
git remote -v
```

Verify that only `origin` pushes to GitHub and that it points to BonEvil.
For each sync, use a fresh branch name and review incoming changes.

```sh
git fetch --no-tags origin main
git fetch --no-tags upstream main
git switch -c sync/upstream-main origin/main
git log --oneline HEAD..upstream/main
git merge upstream/main
```

Resolve conflicts on the sync branch or use `git merge --abort` to reconsider.
Review changes to `.github/workflows/`, manifests and locks. Keep GitHub Actions
disabled on the fork. Release tags can create drafts and Scorecard can publish
results. After checks, push only the review branch with
`git push --no-follow-tags -u origin HEAD`. Explicitly select **BonEvil/freefall**
and **main** as the PR base. Never force-push over fork work.

## Headless Linux checks

From the repository root, use Rust with rustfmt, Clippy and a C linker.
CI pins 1.98.1. These commands also passed with 1.98.0 on x86_64 Linux.
Fetch dependencies first in a clean environment.

```sh
cargo fetch --locked --manifest-path clients/Cargo.toml --target x86_64-unknown-linux-gnu
```

Run offline with no host credentials, display, session bus or audio devices.
Leave `FREEFALL_LINUX_E2E` and `FREEFALL_LINUX_E2E_WM` unset. The Xvfb
test wrappers then return early. The default build omits optional PipeWire.

```sh
cargo fmt --manifest-path clients/Cargo.toml --all -- --check
cargo build --locked --offline --manifest-path clients/Cargo.toml -p freefall-linux
cargo test --locked --offline --manifest-path clients/Cargo.toml -p freefall-linux
cargo clippy --locked --offline --manifest-path clients/Cargo.toml -p freefall-linux --all-targets -- -D warnings
```

For protocol and audit checks, use Python 3.11+ with the pinned development
dependencies from [pyproject.toml](pyproject.toml) in an isolated environment.

```sh
PYTHONPATH=src python -m pytest -q tests/test_protocol_spec.py tests/test_ci_audit_ignores.py
```
