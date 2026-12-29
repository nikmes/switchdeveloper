---
name: switchdeveloper
description: Nintendo Switch development guide — official NintendoSDK vs homebrew devkitPro/libnx, C/C++ toolchain setup, building/deploying .nro homebrew (including raylib-nx), console state, and devtools for both Switches on this LAN
whenToUse: When working on Nintendo Switch development — setting up or repairing the Switch SDK/toolchain, building or debugging C/C++ Switch homebrew with libnx/devkitA64 or raylib-nx, deploying/launching NROs on the Switches, using sys-autopilot/sys-ftpd/haze/DBI/Goldleaf, updating Atmosphère, or continuing prior Switch setup work on this machine
---

# Switch Developer — agent guide

This skill is the living entry point for Nintendo Switch development on this machine.
Read this file first, then open the reference that matches the task. Keep it updated as we
learn more (see **Maintaining this skill** at the bottom).

## Quick routing

| Task | Read |
|---|---|
| Install/extract/repair toolchain, host workarounds, build verification, raylib build | [`references/setup.md`](references/setup.md) |
| Runtime devtools, sys-autopilot API, FTP/haze/DBI/Goldleaf/Tinfoil, NetLoader | [`references/devtools.md`](references/devtools.md) |
| Chronological log of what we did/learned, incidents and fixes | [`references/learnings.md`](references/learnings.md) |

## Two SDK choices

1. **Official NintendoSDK** — licensed, NDA. Register free at
   <https://developer.nintendo.com/>; tools download after approval; dev hardware bought
   through the portal. Supports C/C++. Switch 2 development access was still closed as of
   Dec 2026. No public install steps.
2. **Homebrew SDK (default here): devkitPro `devkitA64` + `libnx`** — open, maintained,
   full C and C++ (`aarch64-none-elf-g++` + libstdc++). Current versions here: GCC 15.2
   (image built 2026-02), libnx 4.12.0, switch-examples 20260201, switch-cmake 1.5.2;
   upstream devkitPro repo is at GCC 16.2/binutils 2.47 (Dec 2026) but pacman is blocked
   from this host (see setup.md for the extracted-image workaround).

## Host toolchain (quick)

```sh
source $HOME/dkproot/env.sh
```

- Toolchain: `$HOME/dkproot/opt/devkitpro` (devkitA64, devkitARM, libnx,
  switch-tools, portlibs/switch incl. SDL2/EGL/GLESv2/glapi/drm_nouveau, examples,
  cmake).
- **Do not** source `$DEVKITPRO/switchvars.sh` / `devkita64.sh`: they hardcode
  `DEVKITPRO=/opt/devkitpro`. `env.sh` sets `DEVKITPRO`, `DEVKITARM`, `PORTLIBS`,
  `PATH` correctly.
- Homebrew projects live under `$HOME/switch-homebrew/`:
  - `hello-switch/` — C++/libnx console demo, deployed
  - `raylib-demo/` — raylib-nx 1280x720 animated demo, deployed & verified on hardware
  - `raylib-nx/` — built raylib-nx library (`src/libraylib.a`); build with
    `make PLATFORM=PLATFORM_NX` in `src/`
- Staging/deployment tools: `$HOME/switch-deploy/` (sys-autopilot dev NRO,
  sys-ftpd build, fusee/Atmosphere zips, TegraExplorer.bin, backups, DBI/Goldleaf/Tinfoil
  artifacts).

## Console state (updated 2026-12-29)

| | Primary | Second |
|---|---|---|
| IP / MAC | `<switch-ip>` / `<switch-mac>` | `<second-switch-ip>` / `<second-switch-mac>` |
| Serial / model | `<console-serial>`, Erista | `<second-console-serial>`, Erista |
| Firmware | `12.1.0` | `10.1.0` |
| Atmosphère | `1.12.3` (was 0.19.5) | `1.12.3` (was 0.19.4) |
| Hekate | 5.5.8 | 5.5.7 |
| SD | 32 GB | 256 GB (exFAT) |
| Wi-Fi | `<wifi-ssid>` | `<wifi-ssid>` |
| Boot config | `[Atmosphere CFW] payload=bootloader/payloads/fusee.bin` | `CFW (sysMMC)`/`CFW (emuMMC)`/`Fusee` → `payload=bootloader/payloads/fusee.bin`; `Stock` untouched |

- **Boot**: Erista RCM inject **`fusee.bin` (1.12.3)** — not the old `fusee-primary.bin`.
  Hekate route: pick the CFW entry / Payloads → `fusee.bin`. New fusee copies: SD
  `/fusee.bin`, `/bootloader/payloads/fusee.bin`, `/atmosphere/reboot_payload.bin`;
  host `$HOME/switch-deploy/fusee.bin`.
- **hbmenu**: both have `/atmosphere/config/override_config.ini` enabling hold **R** +
  **A** on any game (title override/high-memory). Without it (default in 1.12.3) R+A just
  starts the game. Album also opens hbmenu applet mode.
- **Both consoles run** (verified):
  - `sys-autopilot` 1.6.0 sysmodule — HTTP/MCP on **4150**, no auth (`/status`, files,
    screenshot, input, install/titles/saves, power). **Never call `POST /power/restart`**
    unless you intend a reboot via `reboot_payload.bin` (see incident below).
  - `sys-ftpd` 1.0.5 rebuilt (fixed NPDM) — FTP on **5000**, `<user>/<password>`.
  - `switch/haze.nro` (USB File Transfer), `switch/daybreak.nro`,
    `switch/reboot_to_payload.nro`, `hbmenu.nro` 3.6.1, `hbl.nsp` 2.4.5.
  - `switch/DBI/DBI.nro` + `dbi.config` (DBI 912, Russian UI), `switch/Goldleaf/Goldleaf.nro`
    (Goldleaf 1.2.1), `switch/tinfoil/tinfoil.nro` (Tinfoil 23.0 R6 applet NRO).
  - `switch/hello-switch/hello-switch.nro`, `switch/raylib-demo/raylib-demo.nro`.
  - .165 backups: SD `/atmosphere-0.19.5-backup.tar.gz` + host
    `switch-deploy/backup-0.19.5/`; .171 backup: `switch-deploy/backup-171-0.19.4/`
    (910 files). .171 also has old sys-clk-era sysmodules in `atmosphere/contents`
    (00FF0000636C6BFF, 0100000000001013, 054E4F4558454000, 420000000007E51A) — left
    intact.
- Old leftovers on SD (unused, harmless): `atmosphere/fusee-secondary.bin`,
  `fusee-mtc.bin`, `/sept/`. No sigpatches for unsigned NSPs under 1.12.3 — use NRO
  applets from hbmenu (old Tinfoil home NSP was removed for this reason).
- Vita still at `<vita-ip>:1337/1338` (VitaCompanion).

## Build & deploy a homebrew (verified workflow)

1. Create/copy project from `$DEVKITPRO/examples/switch/templates/application` (C/C++).
   Put sources in `source/`; `make -j$(nproc)` → `<target>.nro` (+ `.nacp`/`.elf`).
   - Template CXXFLAGS uses `-fno-rtti -fno-exceptions` (remove to enable).
   - If the Makefile has `ROMFS := romfs` but no `romfs/` dir, clear `ROMFS :=` (or
     create an empty dir) or the build fails.
   - APP_TITLE/APP_AUTHOR/APP_VERSION can be added under `TARGET` in the Makefile.
2. Deploy over HTTP with sys-autopilot (no SD removal needed):
   ```sh
   curl -s -T app.nro "http://<switch-ip>:4150/files?path=/switch/app/app.nro"
   curl -s "http://<switch-ip>:4150/files/hash?path=/switch/app/app.nro"   # verify sha256
   ```
   (JSON hash field is `hash`; parent dirs are auto-created.) Deploy to both `.165` and
   `.171` when useful.
3. Launch on console: hold **R** + press **A** on any game → hbmenu → open app folder →
   app NRO. Verify with `curl :4150/screenshot -o shot.jpg` (ReadMediaFile/OCR).
4. Alternative push+launch with stdout: in hbmenu press **Y** (NetLoader on TCP 28280),
   then `nxlink -a <ip> [-s] app.nro`. **Never probe/scan 28280** (even `nmap` as
   non-root uses connect scan and consumes NetLoader; one connection aborts the session).
   After a failed/consumed NetLoader the user must press Y again in hbmenu.
5. Remote control/debug: sys-autopilot `/input/tap|hold|stick`, `/screenshot`,
   `/files`, `/titles`, `/install`, `/saves`, MCP `/mcp` (e.g. for agent loops).

### raylib-nx

- Maintained port: <https://github.com/luizpestana/raylib-nx> (v6.2, Oct 2026).
- Build library: `cd raylib-nx/src && make PLATFORM=PLATFORM_NX` (needs
  EGL/GLESv2/glapi/drm_nouveau portlibs, already present).
- Project template: `raylib-nx/projects/switch-nx` (export `RAYLIB_NX=<repo>`;
  LIBS `-lraylib -lEGL -lGLESv2 -lglapi -ldrm_nouveau -lnx -lm`; clear ROMFS if unused).
- Hardware-verified: `raylib-demo.nro` renders at 1280x720 on .165. Controls mapped by
  `rcore_nx.c`; `WindowShouldClose()` ends when applet closes (HOME).

## Updating Atmosphère while CFW runs (critical)

- `atmosphere/stratosphere.romfs` and `atmosphere/fusee-secondary.bin` are **locked** by
  the running CFW (PUT → "failed to open file for writing"; FTP rename/delete → 550).
  New files like `package3` can be created. Do NOT use `POST /power/restart` before the
  staged swap: it reboots via `reboot_payload.bin`, and new fusee + old romfs gives black
  screen + beeps.
- Verified procedure (used on both consoles, fw 12.1.0 and 10.1.0):
  1. Backup old `/atmosphere`, `/bootloader`, `/config`, `/hbmenu.nro` to host.
  2. Upload new `atmosphere/package3`, config templates, hbl_html etc. (keep old
     `hbl.nsp`/`hbmenu.nro` for the old-CFW boot); upload new romfs as
     `atmosphere/stratosphere.romfs.aio`; upload new `fusee.bin` to
     `/bootloader/payloads/fusee.bin` and `/fusee.bin`; update Hekate entries to
     `payload=bootloader/payloads/fusee.bin`.
  3. Upload TegraExplorer payload (built from /tmp/aio fork / `switch-deploy/TegraExplorer.bin`)
     to `/atmosphere/reboot_payload.bin`.
  4. From hbmenu run `switch/reboot_to_payload.nro`, press `-` → TegraExplorer renames
     `.aio` → real then launches `bootloader/update.bin` (Hekate). On .171 this step
     needed a manual power cycle / direct Hekate boot; then pick `Payloads → fusee.bin`
     (or CFW entry).
  5. After new CFW boots: verify `/status` shows atmosphere 1.12.3, restore
     `/atmosphere/reboot_payload.bin` = `fusee.bin`, upload 1.12.3 `hbl.nsp`/`hbmenu.nro`.
- Recovery if boot black: power-cycle + RCM-inject old `fusee-primary.bin` (if old
  fusee-secondary/romfs intact) or boot Hekate and use Tools → USB Mass Storage to fix SD.
- `reboot_to_payload.nro` reads `/atmosphere/reboot_payload.bin` at runtime and calls
  `bpc:ams SetRebootPayload`; works on 0.19.x and 1.12.3.

## Known environment blockers (host)

- No `sudo`; `apt.devkitpro.org`/`devkitpro.org`/`switchbrew.org` Cloudflare 403;
  Docker socket root-only; GitHub works. No USB device write permission on host.
- `haze` over USB from this host is untested (needs USB permissions / a PC host).
- GDB stub (22225), `sys-hidplus`, SysDVR not installed/tested.
- Exact newest devkitPro packages (GCC 16.2, Dec 2026) require working pacman elsewhere.

## Maintaining this skill

After **every** Switch task:
1. Append a dated entry to `references/learnings.md` — what was done, what worked, what
   failed, exact versions/commands, and unresolved questions.
2. Update facts in `SKILL.md`, `references/setup.md`, `references/devtools.md` when the
   environment, versions, or recommended workflow change.
3. Keep verified and unverified claims clearly separated.
