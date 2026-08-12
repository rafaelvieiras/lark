---
title: "Architecture"
description: "The planned stack for Lark, why each piece was chosen, and the memory measurement that motivated the project."
---

# Architecture

Nothing here is implemented yet — this is the plan Phase 0 (see
[roadmap.md](./roadmap.md)) will build against.

## The measurement that started this

On **12/Aug/2026**, while debugging why [Feishin](https://github.com/jeffvli/feishin)
(an Electron-based OpenSubsonic client) couldn't log into a self-hosted
[LMS](https://github.com/epoupon/lms) server, its live memory usage was
measured on the machine it was actually running on:

```
$ ps aux | grep feishin        # 9 processes: main + zygotes + network/audio services
RSS summed (raw, double-counts shared pages):  ~1019 MB
PSS summed (real, /proc/<pid>/smaps_rollup):    ~579 MB
```

That's ~579 MB of real physical memory for a client sitting mostly idle,
browsing a library, against a server (LMS) that was *specifically chosen*
over Navidrome because Navidrome could spike to 10–16 GB on a full scan while
LMS stays under 100 MB even while transcoding on a Raspberry Pi 3B+. Pairing a
deliberately lightweight server with an Electron client undoes the point of
that choice.

Ballpark comparison drawn up at the same time (approximate, varies with
library size and art-cache settings):

| Stack | Idle | Browsing with art cached |
| --- | --- | --- |
| Rust native (Slint/egui) | ~20–50 MB | ~80–150 MB |
| Qt/QML (C++) | ~60–120 MB | ~150–300 MB |
| Go + Fyne ([Supersonic](https://github.com/dweymouth/supersonic), reference point) | ~50–80 MB | ~120–200 MB |
| Electron (Feishin, measured above) | ~250–350 MB | ~400–800 MB |

Lark targets the first row.

## Planned stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI toolkit | [Slint](https://slint.dev/) | Declarative `.slint` markup, GPU-accelerated native rendering (no embedded browser/JS engine), and a runtime data-binding model that maps directly onto a live theme system (see below). Designed for resource-constrained targets, so desktop is comfortably within its sweet spot. |
| Core language | Rust | No GC pauses, no VM overhead, single compiled binary per platform, memory behavior that's actually predictable enough to hold to a budget. |
| Audio decode | [Symphonia](https://github.com/pdeljanov/Symphonia) | Pure-Rust decoder (MP3, FLAC, AAC, OGG, etc.) — no system codec dependency to package or version-skew across platforms. |
| Audio playback | `rodio` / `cpal` | Cross-platform native audio output, small dependency footprint. |
| Server communication | `reqwest` + `serde`, Subsonic/OpenSubsonic REST | Same protocol family the homelab's `lms-cli` already speaks. Must support **API-key auth** (`?apiKey=`), not just username/password — LMS accessed through a reverse proxy rejected password auth from outside the LAN and only worked with an API key, a real gotcha hit while testing Feishin against the same server. |

## Theme-token system

The feature that made Slint the pick over egui: a `global` singleton holding
design tokens (colors, corner radius, spacing, typography), with every
component's styling bound to it via Slint's reactive data binding. Swapping a
theme means reassigning the global's properties at runtime — the whole UI
re-renders itself, no rebuild, no restart. This is what makes a Spotify-style
look (or any other palette-and-shape-level skin) a data problem, not a
rendering-engine problem.

**Explicitly not covered by this system:** Winamp-style pixel skins with
custom sprite atlases and non-rectangular/shaped windows. That's a
structurally different problem (it changes widget geometry and window shape,
not just tokens) and is deliberately deferred — see
[roadmap.md#non-goals](./roadmap.md#non-goals).

## Open questions

- Offline/local caching strategy for tracks and art (not designed yet).
- Whether to vendor a small embedded lyrics source or rely purely on what the
  Subsonic server exposes.
- Packaging/distribution format per platform (deb/AppImage on Linux is the
  precedent from [Wren](https://github.com/rafaelvieiras/wren); Windows/macOS
  not yet decided).
