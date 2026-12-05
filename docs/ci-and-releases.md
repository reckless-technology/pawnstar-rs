# CI, matches, coverage and releases

Moved out of `CLAUDE.md` (issue #47). Read the section you need.

## CI

CI runs the same gates on **Linux and Windows** (`.github/workflows/ci.yml`, six jobs): `cargo build/test
--release`, `cargo fmt --check`, and the bench determinism signature on both, plus coverage, a
`v12-shape` job that builds and tests the retired shape no other job exercises, and a `shape-signature` job
running `tools/new-shape-signature.sh` over the synthetic net. The signature is derived
from `GOLDEN_TOTAL` in `tests/bench_golden_test.rs` — never write a second copy of the number into a
workflow; that drift once kept CI red for three commits in the sibling repo. Every job, in CI and in the
release, runs on a GitHub-hosted image named by its version (`ubuntu-24.04`, `windows-2025`, `macos-15`), free for a
public repository. Each starts empty: `dtolnay/rust-toolchain` brings the stable toolchain `rust-toolchain.toml` names,
and a job installs anything else it needs (coverage builds the pinned cargo-llvm-cov and caches its binary with
`actions/cache`). The organization's Actions policy allows GitHub's own actions, verified creators' and few others -
`dtolnay/rust-toolchain` among them, `Swatinem/rust-cache` not - and any other action fails the run. Note
`test/uci_test.sh` really executes on Windows (Git Bash is 5.x, so the `coproc` probe passes) rather than skipping.
The Windows binary links the C runtime statically (`.cargo/config.toml`: `+crt-static` for the MSVC target), so it
imports Windows' own DLLs alone - KERNEL32, ntdll, bcryptprimitives and the synchronization API set - and needs no
Visual C++ redistributable; `tools/windows-dependents.ps1` reads the PE import tables itself and fails CI's Windows
job and the release's Windows build on any other DLL. A RUSTFLAGS in the environment replaces the
config's flags, so no workflow sets one.

## Strength matches

**Strength matches** (`.github/workflows/match.yml`, manual only) run on GitHub-hosted `ubuntu-24.04` runners through the
organization's shared match workflow, `reckless-technology/pawnstar`'s `match-core.yml` (that repository's
`docs/match-core.md` is the caller's guide). The workflow builds a candidate and a baseline with cargo, fetches the pinned
opening set, writes the manifest (`tools/write_match_manifest.py`) and uploads one artifact; the shared workflow then
plays the match as disjoint chunks of the opening set and pools them into the run summary (opening-corrected Elo, the
pentanomial, per-chunk CPU and nps). To run one:

```bash
gh workflow run match.yml -R reckless-technology/pawnstar-rs \
  -f candidate_ref=<branch|tag|sha> -f baseline_ref=v2.3.1 -f time_control=8+0.08 -f games=4000 -f chunks=20
# `depth=8` instead of a time control plays a fixed-depth match; `baseline_time_control` gives time odds;
# `candidate_net_url` + `candidate_net_sha256` (and the baseline's) play a net other than the one the ref ships.
gh run watch <id>       # the pooled result is in the run's summary
```

The baseline defaults to the newest `vMAJOR.MINOR.PATCH` tag. Four things to know: the shared workflow is called at one
**full commit SHA** (never a branch, since it checks its own `tools/` out at the commit it was called at); the chunk
count and `games` are capped by the opening set (a match that would replay an opening is refused); a time-control match
is fair within a chunk but its absolute nps varies with the hosted CPU model (read the per-chunk table), whereas a
fixed-depth match is deterministic across machines; and the organization's public repositories share about 60 hosted
jobs, so keep a trial to a handful of chunks. `tools/match_preflight.py` replaces the core's generic probe: it fails a
chunk whose engine refused its net or fell back to the embedded one. **The openings** are Pawnstar's `nnue/openings.epd`
pinned in `tools/openings.pin` (repository, commit, path, SHA-256), fetched and verified by `tools/fetch-openings.sh`;
the file's 21-line `#` header is stripped by the core, so the pinned file is hashed as it is. Move the pin by changing
`COMMIT` and `SHA256` together.

## Coverage

**Coverage** (README, "Coverage"): CI's `coverage` job runs every suite under `cargo llvm-cov --release` and fails
under **90 % of lines**. The figure is the engine library and the `pawnstar` binary - `src/` without `src/bin/`:
`dump_magics`, `stamp_net` and `write_synthetic_net` are developer tools run by hand and are deliberately excluded
(`--ignore-filename-regex 'src/bin/'`). The binary suites (`uci_shell_test`, `uci_robustness_test`,
`uci_binary_test`) count because the binary they spawn is the instrumented one and inherits `LLVM_PROFILE_FILE`; a
spawned engine must therefore end by returning from `main` (end of input or `quit`) or exiting within the suite's
grace period - a killed process writes no profile. New code comes with tests that keep the figure over 90 %.

## Versions and releases

**Versions and releases** (README, "Versions and releases"): the version is `MAJOR.MINOR.BUILD` from git alone -
the nearest annotated `vMAJOR.MINOR` tag and the commits since it, derived in `build.rs`; nothing in the tree is
edited to release (`Cargo.toml`'s version is a `0.0.0` placeholder). Pushing a mark (`v1.1`) runs
`.github/workflows/release.yml`: built, tested and bench-checked on Linux, Windows and Apple silicon, the Windows
binary eSigner-signed (publishing runs only - each signing spends the allowance), the macOS one Developer ID-signed and
notarized in a zip, published as `v1.1.0`. `gh workflow run release.yml --ref <branch> -f dry_run=true` proves a
change to it without publishing or spending a Windows signing.

## Setting up a machine

`tools/setup-dev.ps1` (Windows) and `tools/setup-dev.sh` (Linux, macOS) install what building, testing, debugging and
coverage need - rustup with the stable toolchain, rustfmt, clippy and llvm-tools, cargo-llvm-cov, Visual Studio's C++
build tools on Windows (behind a UAC prompt), a bash >= 4 for the UCI shell suite (Git Bash on Windows, Homebrew's on
macOS) - plus the git hooks and the recommended VS Code extensions, checking each first, so they are safe to run again;
`-Check` / `--check` only reports. In VS Code they are the `setup environment` and `check environment` tasks.
