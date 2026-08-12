<p align="center">
  <strong>A native, low-memory music client for Subsonic / OpenSubsonic servers.</strong><br>
  Symfonium-level features, a fraction of the RAM, and a live theme-token system.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Built with Slint" src="https://img.shields.io/badge/ui-Slint-6c5ce7.svg">
  <img alt="Rust" src="https://img.shields.io/badge/core-Rust-orange.svg">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--code%20(docs%20only)-lightgrey.svg">
</p>

---

> **Status: documentation only.** Lark has no code yet — this repository exists to
> hold the vision, architecture, and roadmap so implementation can start from a
> clear plan. See [docs/](docs/README.md).

## What is Lark?

Lark is a **desktop** music client for **Subsonic / OpenSubsonic** servers
(Navidrome, Airsonic, Gonic, and — the server that motivated this project —
[LMS](https://github.com/epoupon/lms)). It aims to match the feature depth of
apps like [Symfonium](https://symfonium.app/) — rich library browsing,
playlists, queue management, gapless playback, lyrics — while staying **native
and light**: no Electron, no bundled Chromium, no JS runtime.

## Why?

Self-hosted music servers exist specifically to be lightweight (that's why we
run [LMS](https://github.com/epoupon/lms) instead of Navidrome — see the
[origin story](docs/README.md#origin)). Pairing that with an Electron client
defeats the purpose: measured live on **12/Aug/2026**, [Feishin](https://github.com/jeffvli/feishin)
(a good, feature-rich OpenSubsonic client) sat at **~579 MB PSS** just browsing
a library and idling — a real number, not a guess (see
[docs/architecture.md#the-measurement-that-started-this](docs/architecture.md#the-measurement-that-started-this)).

Lark's answer: a **native Rust core** with a **native GUI toolkit** (no
embedded browser), targeting roughly **an order of magnitude less memory**
than the Electron alternative, without giving up the rich, opinionated UI that
makes Symfonium worth using over a server's stock web player.

## Planned features

- 🎚️ **Live theme-token system** — a global set of design tokens (color,
  radius, spacing, typography) that every component binds to; switching or
  authoring a theme is a data change, not a rebuild. Enables a Spotify-style
  look out of the box, and user-authored themes later. (Pixel-perfect Winamp
  skins with shaped/non-rectangular windows are explicitly **out of scope** —
  see [docs/roadmap.md](docs/roadmap.md#non-goals).)
- 📚 **Deep library browsing** — artists, albums, tracks, playlists, genres,
  favorites, search — on par with Symfonium, not a stripped-down client.
- ▶️ **Gapless, low-latency playback** with a queue, replay gain, and standard
  transport controls.
- 🔌 **Subsonic / OpenSubsonic API**, including **API-key auth** (not just
  username/password — see [docs/architecture.md](docs/architecture.md) for
  why that matters against a proxied server).
- 🪶 **Low, measured memory footprint** as a first-class, tested requirement —
  not an afterthought.
- 🖥️ **Cross-platform desktop** — Linux, Windows, macOS — from one codebase.

## Planned stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI toolkit | [Slint](https://slint.dev/) | Native rendering, no embedded browser, designed for a small memory footprint; supports runtime-swappable global state (the basis for the theme-token system). |
| Core language | Rust | No GC pauses, no VM/runtime overhead, compiles to a single native binary per platform. |
| Audio decode | [Symphonia](https://github.com/pdeljanov/Symphonia) | Pure-Rust decoder, no native codec dependency. |
| Audio playback | `rodio` / `cpal` | Cross-platform native audio output. |
| Server API | `reqwest` + `serde`, Subsonic/OpenSubsonic REST | Same protocol family already used by [`lms-cli`](../../../ai-workspace/scripts/lms-cli) in the wider homelab. |

See [docs/architecture.md](docs/architecture.md) for the full reasoning,
including the memory measurements that justify each choice.

## Build from source

Not yet possible — there is no code in this repository yet. This will be
filled in once Phase 0 (see [docs/roadmap.md](docs/roadmap.md)) lands.

## Documentation

Start at [docs/README.md](docs/README.md) — it indexes the vision,
architecture, and phased roadmap.

## Contributing

This project isn't taking code contributions yet (there's no code to
contribute to). Once Phase 0 lands, see [CONTRIBUTING.md](CONTRIBUTING.md)
and, for AI coding agents, [AGENTS.md](AGENTS.md).

By participating, you agree to abide by our
[Code of Conduct](CODE_OF_CONDUCT.md). To report a security issue, see
[SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
