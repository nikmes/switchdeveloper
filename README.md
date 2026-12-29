# switchdeveloper

A [Kimi Code](https://github.com/MoonshotAI/kimi-code) skill documenting practical
Nintendo Switch homebrew development: devkitPro/devkitA64 + libnx setup, building and
deploying C/C++ `.nro` homebrew (including raylib-nx), runtime devtools, Atmosphère
updates, and lessons learned from real console bring-up.

## Contents

- `SKILL.md` — entry point: toolchain facts, build/deploy workflow, console/devtools
  state, raylib-nx notes, Atmosphère update procedure, blockers.
- `references/setup.md` — devkitPro toolchain setup/extraction, build caveats, raylib-nx
  build instructions.
- `references/devtools.md` — sys-autopilot, sys-ftpd, haze, DBI, Goldleaf, Tinfoil,
  NetLoader/nxlink, override config.
- `references/learnings.md` — chronological engineering log (version numbers, commands,
  pitfalls, recovery procedures).

Environment-specific identifiers (IPs, MACs, serials, Wi-Fi SSID, credentials) are
replaced with placeholders such as `<switch-ip>` and `<console-serial>`.

## Install for Kimi Code

```sh
git clone https://github.com/nikmes/switchdeveloper.git \
  ~/.kimi-code/skills/switchdeveloper
```

Restart Kimi Code or start a new session; the `switchdeveloper` skill will appear in the
skill catalog and can be invoked by name.

## Scope / disclaimer

This is an unofficial community knowledge base for homebrew development on Atmosphère
CFW. It is not affiliated with Nintendo. Only use it with software and hardware you are
legally entitled to modify. Official Nintendo Switch development requires a license
through the Nintendo Developer Portal.
