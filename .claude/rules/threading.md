---
paths: ["src/game.rs","src/search_state.rs","src/input_handling.rs","src/transposition_table.rs","src/eval_cache.rs","src/chess_clock.rs"]
---

# Threading model (the one structural deviation)

C++ shares `Game&` mutably across threads by convention; here the convention is type-encoded:
everything a search thread writes is an atomic (TT cells, eval cache, stop/ponder flags,
`ponder_move`, `last_search_node_count`, clock instants as nanos-since-base); the game history is
`Mutex<Vec<Position>>` (never on the per-node hot path — each `SearchState` owns its own stack);
all other `Game` fields are written only via `Engine::game_mut()`, which joins the worker first.
`ponderhit` must never join (it retargets the running search through atomics). Lazy SMP helpers
are scoped threads in `Game::search_root_node`.

The two stop flags, as in the C++ and Go engines: `is_stop_requested` ("the GUI said stop") is
written only by the UCI thread and releases the ponder-wait; `is_cancel_pending` (abort; also set
by the main thread at the end of every search to wind the helpers up) is cleared only by the code
that starts a search, before it starts it - `start_thinking` before the spawn, `set_position` for
the direct callers of `search_root_node` - and never by a search thread. When `search_root_node`
cleared it as it began, a `stop` or `quit` that reached `stop_thinking` before the worker got that
far was lost and `go infinite` + `stop` hung for ever.
