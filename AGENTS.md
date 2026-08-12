# AGENTS.md

Guidance for AI coding agents (and humans who like precise instructions) working
in this repository. This is the machine-readable companion to
[CONTRIBUTING.md](CONTRIBUTING.md); when they overlap, the commands here are
canonical.

## Current state

**There is no code in this repository yet.** It holds only the initial
documentation (`docs/`) for a planned native, low-memory Subsonic/OpenSubsonic
desktop client. Read [docs/README.md](docs/README.md) before doing anything
else — it links the architecture and roadmap that any implementation work
must follow.

## Planned project layout

Not created yet — this is the intended shape once Phase 0 (see
[docs/roadmap.md](docs/roadmap.md)) starts:

```
crates/
  lark-core       Domain model, ports (traits), use-cases. No I/O.
  lark-subsonic   Subsonic/OpenSubsonic API client (reqwest/serde), incl. API-key auth.
  lark-audio      Decode (Symphonia) + playback (rodio/cpal).
apps/desktop/
  ui/             Slint UI: library browser, queue, transport, theme tokens.
  src/            Rust shell wiring core + adapters + Slint together.
docs/             Architecture, roadmap — keep in sync with actual decisions.
```

## Build / run / test

Not applicable yet — no `Cargo.toml` exists. Once Phase 0 lands, this section
should be updated with real `cargo build`/`cargo test`/`cargo clippy`
commands, following the same pattern as
[Wren's AGENTS.md](https://github.com/rafaelvieiras/wren/blob/master/AGENTS.md).

## Language & i18n rules

- **All code, comments, commit messages, and documentation are in English.**
  No Portuguese in source once implementation starts (same rule as every
  other FOSS project in this catalog — Wren, Drey, M3m0s).
- If a UI ships, user-facing strings should go through an i18n layer from the
  start (don't hardcode display text) — decide the concrete library when
  Phase 1 (library MVP UI) starts.

## Conventions

- **Commits:** Conventional Commits, in English — `feat(ui): ...`,
  `fix(subsonic): ...`, `refactor(core): ...`, `chore: ...`, `docs: ...`.
- **Rust (once code exists):** `//!` for module/crate docs, `///` for items;
  keep `cargo clippy` and `cargo fmt` clean.
- Treat the memory budget as a testable requirement, not an aspiration — see
  [docs/architecture.md](docs/architecture.md#the-measurement-that-started-this)
  for the number this project exists to beat.
- Keep `docs/roadmap.md` and `docs/architecture.md` in sync with reality as
  work lands — a stale plan is worse than no plan.
