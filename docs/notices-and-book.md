# Third-party notices and the opening book

Moved out of `CLAUDE.md` (issue #47).

**Third-party notices.** `THIRD-PARTY-NOTICES.md` is the one place they live. The shipped net was trained
entirely on the Leela Chess Zero self-play training data (ODbL-1.0, contents DbCL-1.0; runs `test91` 62.83%
and `test60` 37.17%), and a trained net is an ODbL *Produced Work*, so distributing it obliges a notice
naming the source - the obligation is the notice, not a license on the net. The engine prints a condensed
form on the **`license`** UCI command (`handle_license`/`LICENSE_NOTICE` in `src/input_handling.rs`, printing
only, no engine state, checked by `uci_binary_test`), because a release binary travels without the tree. The
file, `README.md`, `nnue/README.md` and that command must agree. The crate has **no** third-party code
dependencies, and nothing here is adapted from bullet - that is the C++ repo's notice, not this one's.
**The opening book `pawnstar.book` was built from the Lichess open database (CC0 1.0)** - the bytes are
the C++ repo's, the screened book copied in on 2026-10-31 (3,328 lines, 84 of them ending in a move this
engine chose where `filter_book` had marked every database move at that position), and are not
reproducible by regenerating them (the file's `#`
header carries a generation timestamp), so a change arrives as bytes from `../pawnstar` and never from a
generator here. CC0 waives attribution, so every place that credits Lichess says plainly that nothing
requires it. It replaced a 385-line book derived from TSCP's `book.txt` which this repo asserted was
public domain: TSCP is Copyright 1997 Tom Kerrigan under an informal non-commercial permission, so the
claim was false and no wording could have fixed it. `tests/opening_book_test.rs` pins the shipped file's
provenance header, its width, that it carries `?` marks at all, that it says which moves are the engine's
own, and that every position a line continues from has a selectable move; and `tests/uci_binary_test.rs` pins the printed notice - including that
"TSCP" and "Kerrigan" appear nowhere in it.
Releases publish **no source archive** (Jonny, 2026-10-30: clone or fork for the source).
