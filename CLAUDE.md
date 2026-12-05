# CLAUDE.md

This repository is a **mechanical Rust port** of the C++ Pawnstar UCI chess engine at `../pawnstar`, **bit-exact** with
it: at fixed depth, single-threaded, both engines produce identical node counts, best moves, PVs and DEBUGX diagnostic
counters. The architecture, algorithms and their documentation live in the C++ repository (`../pawnstar/CLAUDE.md` is
the authoritative deep-dive); each `src/*.rs` module here ports the same-named C++ header 1:1 (snake_case functions,
SCREAMING_CASE constants, fields drop the C++ trailing underscore; `move.h` becomes `moves.rs` because `move` is a
keyword). README.md lists every deliberate deviation. `pawnstar-go` is the third port.

**Working practice** (naming, formatting, identity, push policy, evidence) is in
`~/.claude/skills/reckless-working-practice/SKILL.md`; testing, SPRT and bench rules for the engines in
`~/.claude/skills/reckless-chess-engines/SKILL.md`; the net and its container in
`~/.claude/skills/reckless-nnue/SKILL.md`;
releases in `~/.claude/skills/reckless-releases/SKILL.md`. This file holds only what is specific to this repository.

## Build and test

`tools/setup-dev.ps1` (Windows) and `tools/setup-dev.sh` (Linux, macOS) install the toolchain, the git hooks and the
extensions, and are safe to run again; `-Check` / `--check` only reports (VS Code tasks `setup environment` and
`check environment`).

```bash
cargo build --release                            # engine -> target/release/pawnstar
cargo test --release                             # all suites, incl. the uci shell test and the
                                                 #   bench golden (the parity regression lock)
bash test/uci_test.sh target/release/pawnstar    # UCI suite standalone (bash >= 4 for coproc)
cargo llvm-cov --release --ignore-filename-regex 'src/bin/' --summary-only   # line coverage (CI gate: 90 %)
cargo fmt --check && cargo clippy --release      # style gates (fmt is enforced; clippy advisory)
cargo run --release --bin stamp_net -- <in> <out>    # stamp a net into RNNUE1 (see nnue/README.md)
cargo run --release --bin dump_magics
cargo run --release --bin write_synthetic_net -- <out>   # the shared shape's parity net (nnue/README.md)

# The RETIRED v12 NNUE shape (mirroring off, one output head), in a target directory of its own
CARGO_TARGET_DIR=target-v12shape cargo test --release --no-default-features --features debugx
```

Profiles: `dev` is opt-level 3 **with overflow checks** (intentional wraps use `wrapping_*`; a panic here means a
porting
bug); `release` matches C++ semantics. Tests inherit dev; run heavy suites with `--release`. Env knobs (same as C++):
`PAWNSTAR_THREADS` (thread-count default; `1` = deterministic), `PAWNSTAR_EVALFILE` (net path override),
`PAWNSTAR_BENCH_DEBUG=1` (bench dumps per-position best move / node count / DEBUGX counters). Test-only:
`PAWNSTAR_PERFT_DEPTH`, `PAWNSTAR_BK_DEPTH`.

## The parity contract (the one hard rule)

The whole value of this port is bit-exactness with `../pawnstar` and `../pawnstar-go`. `tests/bench_golden_test.rs`
locks the signature: bench depth 13, single-threaded = **5,617,906 nodes** with fixed per-position node counts and best
moves (net v20, release 2.0.0; `GOLDEN_TOTAL` is the number's one home, so never write a second copy of it into a
workflow).

- **A search or evaluation change is owed to all three ports.** Port it to (or from) the C++ first, then re-verify
  (2026-07):
  ```bash
  for e in ../pawnstar/build/pawnstar target/release/pawnstar; do
    PAWNSTAR_THREADS=1 PAWNSTAR_BENCH_DEBUG=1 $e <<< $'bench\nquit'
  done   # strip time/nps fields, diff - must be byte-identical; then re-bless the golden test.
  ```
- **Never replace `sort_moves` with `sort`/`sort_unstable`**: the stable descending insertion sort is load-bearing for
  cross-engine determinism (equal-score moves keep generation order).
- **Keep integer semantics exact**: wrapping i16 NNUE accumulator, arithmetic-shift sign extension of the 23-bit `Move`
  score field, truncating division, the Zobrist xorshift* draw order in `generated_data.rs` (compile-time `const`,
  golden-tested).
- **Performance changes are welcome but parity-locked**: re-run the golden test after each one. Scalar NNUE kernels
  only,
  bit-identical to the C++ SIMD kernels by design; any x86 AVX2/VNNI kernel (`std::arch` plus the cpuid gate in
  `platform.rs`) must reproduce the golden signature.
- **The NNUE shape is a compile-time knob** (Cargo features `nnue-king-mirroring` and `nnue-output-buckets-8`, together
  `nnue-shared-shape`), both in `default` since 2.0.0: the shipped net `nnue/pawnstar-v20.bin` is the shared shape, so
  only a default build can load it. `--no-default-features` drops the shape *and* DEBUGX, so the DEBUGX-free build of
  the
  shipped shape is `--no-default-features --features nnue-shared-shape`. A shape change is an evaluation change: it
  moves the bench signature and lands in all three ports together or not at all. The retired v12 shape is gated by a
  node-count signature over a synthetic net, not `bench` (`nnue/README.md`, "The two network shapes").
- **Threads: `is_stop_requested` and `is_cancel_pending` have owners.** The scoped rule file
  `.claude/rules/threading.md` loads when a search or UCI file is touched.

## Rules of this repository

- **The opening book `pawnstar.book` changes only as bytes from `../pawnstar`**, never by a generator here (its header
  carries a generation timestamp, so regenerating does not reproduce it) (2026-10-31).
- **`THIRD-PARTY-NOTICES.md`, `README.md`, `nnue/README.md` and the `license` UCI command must agree**; the crate has no
  third-party code dependencies. Detail: `docs/notices-and-book.md`.
- **Releases publish no source archive** (Jonny, 2026-10-30): clone or fork for the source.
- **CI actions are limited by the organization's policy**: GitHub's own, verified creators' and
  `dtolnay/rust-toolchain`;
  any other action fails the run. Public-repository CI runs on GitHub-hosted images named by version.
- **New code comes with tests that keep line coverage over 90 %.**
- **Version comes from git alone** (`build.rs`; `Cargo.toml`'s `0.0.0` is a placeholder): nothing in the tree is edited
  to release.

## Before you...

| Before you... | Read |
|---|---|
| change search, ordering, evaluation or a table | the parity contract above, `~/.claude/skills/reckless-chess-engines/SKILL.md`, `../pawnstar/CLAUDE.md` |
| touch the net, its container, the shape features or `stamp_net` | `~/.claude/skills/reckless-nnue/SKILL.md`, `nnue/README.md`, `docs/tests.md` ("Shipping a new net") |
| touch threads, stop flags, TT or eval-cache atomics | `.claude/rules/threading.md` |
| change a workflow, run a strength match, or touch coverage | `docs/ci-and-releases.md` |
| cut a release or change `release.yml` or signing | `docs/ci-and-releases.md` ("Versions and releases"), `~/.claude/skills/reckless-releases/SKILL.md` |
| touch the opening book, the net's licensing or the `license` command | `docs/notices-and-book.md` |
| add or re-bless a test | `docs/tests.md` |
| learn why a design choice was made | `.claude/memory/MEMORY.md` |
