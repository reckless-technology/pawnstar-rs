# Tests

Moved out of `CLAUDE.md` (issue #47). What `cargo test` covers, and what shipping a net re-blesses.

`cargo test` covers everything the C++ `make check` runs: perft (full 131-record EPD to depth 6),
SEE (24 cases + fast==reference cross-check), NNUE (bullet reference ±2cp, int8 bound), NNUE
incremental (bit-identity vs refresh over the shipped net's random walks, plus chosen
boundary-crossing lines and a generated capture walk through every output head on a synthetic net
built at this build's shape — the half that runs with no net file and at a shape nothing has been
trained for), Bratko-Kopec (hard 24/24 gate at depth 8, single-threaded),
opening book, chess clock, the uci_test.sh shell suite, plus Rust-only gates: table goldens
(`generated_data_test.rs`, and a unit test running the `const` table generators at run time), the bench golden,
every UCI command in process (`uci_commands_test.rs`), the fifty-move clock (`fifty_move_clock_test.rs`: castling
advances it, as FIDE 9.3 and FEN have it, and a mate on the hundredth ply is mate, not the draw, as FIDE 5.1.1 has it -
`search` tests for the mate before it draws, at the point the C++ and Go do), the binary's start-up, fallbacks and the
refused `setoption name EvalFile` that keeps the net already loaded and names it on both streams (`uci_binary_test.rs`),
the shared NNUE container (`nnue_container_test.rs`: CRC-64/XZ against its published check value **first**, the
`RNNUE1` header's layout offset by offset, and every refusal the loader's two checks make - each announced on
stdout and stderr both, each leaving the net already loaded playing, and a refused net never replaced by the embedded
one)
and the library helpers the search does not call (`library_api_test.rs`). NNUE-dependent suites skip (pass) when
`nnue/pawnstar-v20.bin` is absent **or is not this build's NNUE shape**, preserving the C++ exit-0 contract.
Shipping a new net follows the C++ checklist (../pawnstar/nnue/README.md §7) plus, here, re-blessing the golden
test, regenerating `tests/nnue_reference.txt`, re-recording the Bratko-Kopec accepted moves over depths 8–11 and
re-measuring the int8 bound in `tests/nnue_test.rs` — all four are net-specific (`nnue/README.md`, "Shipping a
new net to this repo").

## Parity evidence

A 900-game round-robin at 10+0.1 (2026-07-03, v12 net) put the C++, Rust and Go engines within error bars (C++ against
Rust: an exact 150-150 tie). The bench was 6,601,454 nodes on the v12 net and is 5,617,906 on v20 (`GOLDEN_TOTAL` in
`tests/bench_golden_test.rs`).

## The retired v12 shape

A v12-shape build (`--no-default-features`) **refuses** `nnue/pawnstar-v20.bin`, naming `format_version`: that is the
container working, not a fault. The suites that need a trained net skip there and say so, since no net of that shape is
in the tree any more.
