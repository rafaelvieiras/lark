---
title: "Lark Documentation"
description: "Index of Lark's project documentation: origin, architecture, and roadmap."
---

# Lark Documentation

Lark is a native, low-memory desktop client for Subsonic/OpenSubsonic music
servers, aiming for Symfonium-level features with a fraction of the memory
footprint of an Electron app. This directory holds the plan before any code
exists.

## Start here

- **[Architecture](./architecture.md)** — the planned stack, why each piece
  was chosen, and the memory measurement that motivated the project.
- **[Roadmap](./roadmap.md)** — phased build order, and explicit non-goals.

## Origin

Lark started as a side conversation while debugging a Feishin login failure
against a self-hosted [LMS](https://github.com/epoupon/lms) (Lyrion Music
Server) instance — the low-memory Subsonic/OpenSubsonic server that already
replaced Navidrome in this homelab specifically to avoid a documented
multi-gigabyte RAM spike on full library scans. Once the login was fixed, the
natural follow-up question was: *if the server is chosen for being light, why
is the client the heaviest part of the stack?* Lark is the answer — a
purpose-built client instead of accepting Electron's overhead.

## Conventions

- All documentation is in English (code and commits will follow the same rule
  once implementation starts — see [AGENTS.md](../AGENTS.md)).
- Each file starts with YAML frontmatter (`title`, `description`).
- This is a living plan: update `roadmap.md` as phases complete, and
  `architecture.md` if a stack decision changes — don't let docs drift from
  reality once code exists.
