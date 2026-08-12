---
title: "Roadmap"
description: "Phased build order for Lark, and what's explicitly out of scope."
---

# Roadmap

No calendar estimates — only order and completion criteria. Nothing below is
started; this is the plan Phase 0 will begin executing.

## Phase overview

```
Phase 0  Foundation      →  Subsonic/OpenSubsonic client crate + minimal Slint shell playing one track
Phase 1  Library MVP     →  browse artists/albums/tracks, queue, transport controls, gapless playback
Phase 2  Theme tokens    →  global design-token system + a Spotify-style default theme + user themes
Phase 3  Polish          →  offline cache, lyrics, replaygain, scrobbling, multi-server
```

The unifying principle: **memory budget is a requirement checked at every
phase, not a cleanup pass at the end.**

---

## Phase 0 — Foundation

**Goal:** prove the stack end-to-end with a thin slice.

- Subsonic/OpenSubsonic API client (Rust, `reqwest`/`serde`): auth (including
  API-key auth, not just username/password), `getArtists`/`getAlbum`/`stream`.
- Minimal Slint window: a hardcoded server connection, a track list, a play
  button, `rodio` output.
- First real memory measurement of the actual (not estimated) baseline,
  recorded in [architecture.md](./architecture.md) next to the Feishin
  comparison it's meant to beat.

**Status:** Not started.

## Phase 1 — Library MVP

**Goal:** something usable for daily listening.

- Full library browsing: artists, albums, tracks, playlists, genres,
  favorites, search.
- Queue management, gapless playback, replay gain, standard transport
  controls (shuffle, repeat, seek).
- Persisted settings (server, credentials, last session state).
- Linux packaging (deb/AppImage, same precedent as
  [Wren](https://github.com/rafaelvieiras/wren)).

**Status:** Not started.

## Phase 2 — Theme-token system

**Goal:** the feature that motivated picking Slint in the first place.

- Global token set (color, radius, spacing, typography) bound throughout the
  UI.
- A Spotify-style default theme built entirely from tokens, as the proof this
  approach reaches that level of polish.
- A themeing file format simple enough for a user to author their own theme
  without touching Rust code.

**Status:** Not started.

## Phase 3 — Polish

**Goal:** close the feature gap with Symfonium.

- Offline caching of tracks/art.
- Lyrics.
- Scrobbling.
- Multi-server support.
- Windows/macOS packaging.

**Status:** Not started.

---

## Non-goals

- ❌ **Winamp-style pixel skins** — custom sprite atlases, non-rectangular /
  shaped windows. This is a structurally different problem from the
  theme-token system (it changes widget geometry and window shape, not just
  visual tokens) and would need its own "skin engine" module plus
  platform-specific shaped-window support that isn't first-class across
  Linux/Windows/macOS today. If ever pursued, it's a separate, optional
  module bolted onto a stable Phase 1+ core — not a Phase 0/1 requirement.
- ❌ **Mobile.** Symfonium already covers Android well; Lark's reason to exist
  is the desktop gap Electron clients leave.
- ❌ **A bundled/local media server.** Lark is a client only — it talks to a
  Subsonic/OpenSubsonic server the user already runs (LMS, Navidrome, etc.),
  it doesn't replace one.

## What NOT to do early (pitfalls)

- ❌ Chase visual polish before the theme-token system exists — anything
  hardcoded now becomes rework later.
- ❌ Add offline caching before the online path is solid — it's a Phase 3
  feature for a reason.
- ❌ Let the memory budget go unmeasured for more than one phase — the entire
  premise of this project is a number (see
  [architecture.md](./architecture.md#the-measurement-that-started-this)), so
  treat it like a test that can fail.
