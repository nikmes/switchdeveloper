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
| Runtime devtools, sys-autopilot API, GDB stub, SysDVR, Kickstand, FTP/haze/DBI/Goldleaf/Tinfoil, NetLoader | [`references/devtools.md`](references/devtools.md) |
| Chronological log of what we did/learned, incidents and fixes | [`references/learnings.md`](references/learnings.md) |
| Active devtools sprint (GDB stub, SysDVR, Kickstand, sys-ftpsrv; HOS16+ parked) | `$HOME/switch-homebrew/sprint-01-devtools.md` |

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
  cmake). The toolchain tree is readable by other local accounts via ACL. Do **not**
  assume `$HOME/dkproot/env.sh` exists for every user (another account's `$HOME` may
  differ); use the absolute path shown above.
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
  starts the game. Album also opens hbmenu applet mode. **Timing**: the override is
  checked when the title actually launches — hold R through the profile picker and press
  A on the user, then release; releasing R before confirming launches the game. R+A does
  not override system applets (News/NSO) — pick a real game tile. Close a suspended game:
  HOME → **X** → RIGHT → A.
- **Both consoles run** (verified):
  - `sys-autopilot` 1.6.0 sysmodule — HTTP/MCP on **4150**, no auth (`/status`, files,
    screenshot, input, install/titles/saves, power). **Never call `POST /power/restart`**
    unless you intend a reboot via `reboot_payload.bin` (see incident below).
  - `sys-ftpd` 1.0.5 rebuilt (fixed NPDM) — FTP on **5000**, `<user>`/`<password>`.
  - `switch/haze.nro` (USB File Transfer), `switch/daybreak.nro`,
    `switch/reboot_to_payload.nro`, `hbmenu.nro` 3.6.1, `hbl.nsp` 2.4.5.
  - **Both consoles (Sprint 01, completed 2026-12-30)**:
    - Atmosphère standalone GDB stub: `/atmosphere/config/system_settings.ini`
      `enable_standalone_gdbstub = u8!0x1`, TCP **22225** (always `detach` in gdb).
    - SysDVR 6.3 sysmodule `00FF0000A53BB665` (boot2), `/config/sysdvr/rtsp`,
      `/switch/SysDVR-conf.nro`; RTSP `rtsp://<ip>:6666/`.
    - Kickstand 0.1.2 sysmodule `42000000004D4350` (boot2 verified across reboot) +
      `/switch/kickstand/kickstand.nro`, daemon TCP 28790; host PC paired with both
      (`~/.config/kickstand/`; `pair --host` updates `host` to the last console paired,
      so pass `--host` explicitly when switching), CLI at
      `switch-deploy/kickstand/linux/kickstand-0.1.2-x86_64-unknown-linux-gnu/kickstand`.
      `memory`/`threads` only work on NROs launched via `kickstand run`; SD paths need
      `kickstand allow /switch` typed by the user (agent/script calls are refused).
      `projects.json` entries for `hello-switch` + `raylib-demo`; `kickstand test
      <project>` builds/deploys/launches/supervises. `libkickstand.a` built at
      `switch-deploy/kickstand/libkickstand` and linked into both projects (verified
      `kickstand reload` via next-load hook, same pid, no hbmenu).
  - `.171` notes: legacy sys-clk/Tesla overlay sysmodule, `/switch/.overlays`,
    `sys-clk-manager.nro` and archived `nxdumptool` were removed 2026-12-30 (`EdiZon`
    and `appstore` kept); the old sys-clk/ovlloader processes stop at next reboot.
    `.171` auto-sleeps/drops Wi-Fi quickly at the lock screen, so keep it awake (interact via
    Kickstand or set Auto-Sleep Never). When Kickstand NRO is running, `sysmodule
    install` may fail to open the Album applet — use `sysmodule start`, `enable`, then
    reboot and verify boot2 with `kickstand ping --host <second-switch-ip>`.
    After one `.171` reboot the `atmosphere/contents/00FF0000A53BB665` folder was found
    empty (SysDVR missing) — re-uploaded and reboot verified.
  - `switch/DBI/DBI.nro` + `dbi.config` (DBI 912, Russian UI), `switch/Goldleaf/Goldleaf.nro`
    (Goldleaf 1.2.1), `switch/tinfoil/tinfoil.nro` (Tinfoil 23.0 R6 applet NRO).
  - `switch/hello-switch/hello-switch.nro`, `switch/raylib-demo/raylib-demo.nro`.
  - .165 backups: SD `/atmosphere-0.19.5-backup.tar.gz` + host
    `switch-deploy/backup-0.19.5/`; .171 backup: `switch-deploy/backup-171-0.19.4/`
    (910 files).
- Legacy SD leftovers from the 0.19.x era (`atmosphere/fusee-secondary.bin`,
  `fusee-mtc.bin`, `/sept/`, `.overlays`) were removed from both consoles on
  2026-12-30. No sigpatches for unsigned NSPs under 1.12.3 — use NRO applets from
  hbmenu (old Tinfoil home NSP was removed for this reason).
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
3. Launch on console: hold **R** + press **A** on any game; the first R+A opens the
   user-confirm screen; hold **R** and press **A** on the user (keep R held until the
   title starts) to confirm and open hbmenu (title override). Then open the app folder/NRO. Verify with
   `curl :4150/screenshot -o shot.jpg` (ReadMediaFile/OCR).
   - Album applet → hbmenu (**Applet Mode**) is the remote-automatable fallback: from the
     home menu press DOWN, navigate to the Album icon, press A. It runs NROs fine (a
     raylib-nx game ran 60 fps + audio there) but is a library applet (lower memory, banner).
   - sys-autopilot's virtual controller does **not** trigger the R+A override, and virtual
     HOME does not open the system HOME overlay; use Album for remote tests or physical R+A
     for a title-override launch.
4. Alternative push+launch with stdout: in hbmenu press **Y** (NetLoader on TCP 28280),
   then `nxlink -a <ip> [-s] app.nro`. **Never probe/scan 28280** (even `nmap` as
   non-root uses connect scan and consumes NetLoader; one connection aborts the session).
   After a failed/consumed NetLoader the user must press Y again in hbmenu.
5. Remote control/debug: sys-autopilot `/input/tap|hold|stick`, `/screenshot`,
   `/files`, `/titles`, `/install`, `/saves`, MCP `/mcp` (e.g. for agent loops).
   - `/input/tap` body is `{"buttons":["A"],"durationMs":150}` — the field is
     **`durationMs`** (not `duration_ms`; the latter is ignored and falls back to 100 ms).
   - `/screenshot` may return `{"error":"capture failed","rc":"0xe0ce"}` for a few seconds
     around app/boot transitions; retry after 2–4 s.
   - `POST /power/restart` works for a deliberate reboot, but the console reboots to the
     lock screen ("Press the same button three times"); unlock with A taps before the home
     menu. Still never use restart as a casual probe (see Atmosphère update rules).
   - sys-autopilot 1.6.0 has **no app launch/exit endpoint**; quit an app via its own
     in-game menu or reboot. Call `POST /controller/detach` when finished injecting input.

### raylib-nx

- Maintained port: <https://github.com/luizpestana/raylib-nx> (upstream v6.2, Oct 2026).
  Local checkout `$HOME/switch-homebrew/raylib-nx` reports
  `RAYLIB_VERSION "6.5-dev"`; prebuilt `src/libraylib.a` sha256
  `9d1a42860cb7668388e928476a8407beb2bfd455772346a162ad26e7a24aab28`.
- Build library: `cd raylib-nx/src && make PLATFORM=PLATFORM_NX` (needs
  EGL/GLESv2/glapi/drm_nouveau portlibs, already present).
- Project template: `raylib-nx/projects/switch-nx` (export `RAYLIB_NX=<repo>`;
  LIBS `-lraylib -lEGL -lGLESv2 -lglapi -ldrm_nouveau -lnx -lm`; clear ROMFS if unused).
- Hardware-verified in full game port (Creepers Crawl, 2026-12-29): 2D rendering,
  RenderTexture2D lightmap with `BLEND_ADDITIVE`/`BLEND_MULTIPLIED`, XM
  `LoadMusicStreamFromMemory`, WAV + synthesized sounds via audren, 60 fps vsync.
- **Project build gotchas (verified):**
  - Link with `aarch64-none-elf-g++` (EGL/GLES archives reference C++ runtime symbols such
    as `operator new/delete`, `std::__throw_*`).
  - Use `-L$(DEVKITPRO)/portlibs/switch/lib` and `-I$(DEVKITPRO)/portlibs/switch/include`
    for EGL/GLESv2/glapi/drm_nouveau: `$PORTLIBS` from `env.sh` is
    `.../opt/devkitpro/portlibs`, **not** `.../portlibs/switch` (devkitPro's
    `switch_rules` overrides `PORTLIBS` to the `/switch` subdir; a self-contained Makefile
    must do the same).
  - The devkitPro template auto-globs basenames (`CFILES := $(notdir $(wildcard ...))`
    + shared `VPATH`); **duplicate `.c` basenames in different source dirs collide**
    (e.g. two `world.c`). Use explicit paths and path-preserving objects
    (`build/%.o: %.c`) or rename.
  - `.nro` packaging: `nacptool --create "Title" "Author" "1.0.0" app.nacp` then
    `elf2nro app.elf app.nro --nacp=app.nacp`; without an icon use the default/no-icon
    path. A 6–7 MB NRO (full game) uploads via `/files` fine.
- **Display/pacing (verified):**
  - `InitWindow(w,h)` calls `nwindowSetDimensions(nwindowGetDefault(), w, h)`; the EGL
    buffer is exactly the requested size and the Switch compositor scales it to 1280×720.
    A 960×544 pixel-art buffer gets a non-integer 1.333× upscale (soft). For a crisp
    full-screen pixel game request **1280×720** and fill with scale 8/3 (visible logical
    480×270, 1 logical px cropped top/bottom), or render 960×544 centered with margins —
    margins look wrong if a lightmap darkens only the logical view (bright border,
    dark center box). Full-screen fill matches the PlayOS 16:9 fill rule.
  - `SetWindowState(FLAG_VSYNC_HINT)` (after `InitWindow`) → `eglSwapInterval(1)` and
    stable 60 fps; `ClearWindowState(FLAG_VSYNC_HINT)` disables. `SetWindowSize()` is
    unsupported at runtime.
  - raylib calls `PollInputEvents()` from `EndDrawing()`; `WindowShouldClose()` calls
    `appletMainLoop()` (non-blocking, one message poll). If the main loop can be
    backgrounded without calling `WindowShouldClose()`, call `appletMainLoop()` from the
    lifecycle poll and latch the exit result so you don't miss resume/terminate.
  - `appletGetFocusState()` in libnx 4.12 returns `InFocus/OutOfFocus/Background`
    (Background conflates HOME and sleep) and is refreshed by `appletMainLoop()`.
  - Gamepad mapping in `rcore_nx.c` is positional: `RIGHT_FACE_DOWN`=B,
    `RIGHT_FACE_RIGHT`=A, `RIGHT_FACE_LEFT`=Y, `RIGHT_FACE_UP`=X,
    `MIDDLE_LEFT`=Minus, `MIDDLE_RIGHT`=Plus, `LEFT/RIGHT_TRIGGER_1`=L/R, sticks.
- **Runtime/I/O notes (verified):**
  - `sdmc:/` stdio (`fopen`, `mkdir`, `rename`) works in hbmenu-launched apps; write saves
    via temp + `rename`. FAT directory metadata (file size) updates on close, so a log
    file being written by a running app may show size 0 until the app exits.
  - hbmenu launch has no captured stdout. For logs either use NetLoader `nxlink -s` or a
    compile-time `SetTraceLogCallback` writing an SD file. raylib `TraceLog` levels are
    `LOG_ALL=0, TRACE=1, DEBUG=2, INFO=3, WARNING=4, ERROR=5, FATAL=6` — index custom
    level-prefix tables accordingly.
  - Render-target textures are bottom-up: composite with a negative-height source rect, and
    re-apply your 2D camera after `EndTextureMode()` if you rely on it.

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

## Known console hazards (2026-12-30)

- **sys-autopilot `/screenshot` can wedge the server**: during boot/lock-screen
  transitions `/screenshot` may return 500 `rc=0xe0ce`, hang the next request, and
  leave the single-threaded HTTP server resetting connections until a console reboot
  (Kickstand/gdb/FTP stay up). Avoid calling it while booting or on the lock screen;
  use Kickstand `screenshot` when possible. Recovery = user power-cycle / reboot.
- **GDB**: always `detach` on exit; hard exit can wedge the stub until reboot.
- **Kickstand reboot** refuses unless `/atmosphere/reboot_payload.bin` is a hekate
  payload (ICTC at 0x118); keep it = 1.12.3 `fusee.bin`. Do not overwrite it via FTP
  casually (FTP writes work; verify hash after).
- **hbmenu R+A** needs R held through the profile-picker confirm (see above).

## Known environment blockers (host)

- Passwordless `sudo -n` works on host (as of 2026-12-30). `apt.devkitpro.org`/
  `devkitpro.org`/`switchbrew.org` still Cloudflare 403; Docker socket root-only;
  GitHub works.
- USB RCM injection: `sudo -n $HOME/.venvs/usb/bin/python
  $HOME/switch-deploy/inject_fusee.py` injects `switch-deploy/fusee.bin`
  into an attached Switch in RCM (devices `0955:7321`); trigger uses an async
  `USBDEVFS_SUBMITURB` control URB (sync libusb/USBDEVFS_CONTROL EINVAL at 0x7000).
  After a stalled failed attempt, power-cycle/re-enter RCM. Verified: .165 booted
  1.12.3 and re-enumerated as `057e:2000`.
- `haze` over USB from this host is untested (needs USB permissions / a PC host).
- `sys-hidplus` not installed; HOS 16+ overlay stack (Ultrahand, Status Monitor,
  ovl-sysmodules, FPSLocker, sys-clk, ReverseNX-RT, QuickNTP, Fizeau, NX-FanControl,
  sys-ftpsrv) parked until a firmware update.
- Exact newest devkitPro packages (GCC 16.2, Dec 2026) require working pacman elsewhere.

## Maintaining this skill

After **every** Switch task:
1. Append a dated entry to `references/learnings.md` — what was done, what worked, what
   failed, exact versions/commands, and unresolved questions.
2. Update facts in `SKILL.md`, `references/setup.md`, `references/devtools.md` when the
   environment, versions, or recommended workflow change.
3. Keep verified and unverified claims clearly separated.
