# Switch homebrew devtools (installed + reference)

Last updated: 2026-12-30. Both consoles (.165 fw 12.1.0 / .171 fw 10.1.0) run
Atmosphère 1.12.3 with the tools below installed and verified.

## sys-autopilot — closest VitaCompanion equivalent (installed on both)

- Repo: <https://github.com/TooTallNate/sys-autopilot> (v1.6.0 sysmodule).
- Always-on Atmosphère boot2 sysmodule; HTTP REST + MCP on port **4150**, no auth.
- Layout: `atmosphere/contents/4200000000004150/exefs.nsp`,
  `flags/boot2.flag`, optional `/config/sys-autopilot/config.ini` (port, mDNS
  `switch-<last4serial>.local`, bearer/Basic/OAuth auth, log).
- Endpoints verified on hardware:
  - `GET /status` → version, firmware, atmosphere, battery, ssid, sd free/total, uptime
  - Files: `GET/PUT/DELETE /files?path=/...`, `GET /files/hash?path=...` (JSON key
    `hash`), directory listing JSON; PUT creates parent dirs; large uploads work
    (8 MB package3 tested); files open by running CFW are locked ("failed to open file
    for writing").
  - `GET /screenshot` → JPEG 1280x720 (works on 1.12.3; use ReadMediaFile/OCR). Around
    app/boot transitions it may return `{"error":"capture failed","rc":"0xe0ce"}`; wait
    2–4 s and retry.
  - File download: `curl -G "http://<ip>:4150/files" --data-urlencode "path=/switch/..." -o file`
    (the GET `/files` handler returns listings for dirs and raw bytes for files; encode the
    path query). Uploading uses `PUT /files?path=...`, and `GET /files/hash?path=...`
    returns `{"hash":"<sha256>","size":...}`.
  - Note: files being written by a running app (e.g. an SD log via stdio) can list with
    `size: 0` until they are closed because FAT directory metadata is committed on close.
  - Input: `POST /input/tap|hold|release|stick|clear`, `/controller/attach|detach`.
    Body for tap/hold/release is `{"buttons":["A","R"],"durationMs":150}` — the duration
    key is `durationMs` (camelCase); `duration_ms` is ignored and defaults to 100 ms.
    Call `/controller/detach` when done injecting so the virtual Pro Controller is removed.
    The virtual controller does **not** trigger Atmosphère's R+A title-override, and its
    HOME button does not open the system HOME overlay. It does drive normal system/app
    input (home menu navigation, hbmenu, in-game controls).
  - `GET /titles`, `DELETE /titles?id=<16hex>` (verified deleting old Tinfoil NSP
    `050000BADDAD0000`), `PUT /install[?storage=sd|nand]`, `/saves*`.
  - `POST /power/restart` **reboots the console via `reboot_payload.bin`** — do not use
    as a probe unless a reboot is intended (caused a black-screen mismatch during the
    Atmosphère update).
- Dev NRO flavor (`sys-autopilot-app.nro` built from source, lives
  `$HOME/switch-deploy` + `/tmp/sys-autopilot/app`) is what we push via
  `nxlink` when sysmodule isn't installed.
- Limitations: single-threaded HTTP; no TLS; `/ipc`/`service_dispatch` not in 1.6.0
  binary (master only); no direct launch of installed titles; no app launch or exit
  endpoint (quit via the app's own menu or reboot).

Typical loop:
```sh
curl -s -T app.nro "http://<switch-ip>:4150/files?path=/switch/app/app.nro"
curl -s "http://<switch-ip>:4150/files/hash?path=/switch/app/app.nro"
curl -s -o shot.jpg http://<switch-ip>:4150/screenshot
curl -s -X POST http://<switch-ip>:4150/input/tap -H 'Content-Type: application/json' -d '{"buttons":["A"]}'
```

### Launching an NRO by hand vs remote automation

- **Title override (full app mode):** on the home menu hold **R** + press **A** on a game;
  the first R+A opens the user-confirm screen; hold **R** and press **A** on the user
  (keep R held until the title starts) to confirm and open hbmenu. Releasing R before
  confirming starts the game. Navigate to the NRO and press A. If `override_config.ini` is missing or
  `override_any_app_key` is not set, R+A just starts the game.
- **Album applet (applet mode, remote-friendly):** from the home menu press DOWN to the
  circular icons, navigate to the Album icon, press A. Atmosphère opens hbmenu in Applet
  Mode. This is the reliable path when only sys-autopilot input is available, because its
  virtual R does not trigger the R+A override. Applet mode runs raylib-nx homebrew fine
  (full game at 60 fps + audio), but it is a library applet with less memory and an
  "Applet Mode" banner; use title override for normal play.
- **Lock screen after reboot:** `POST /power/restart` (deliberate only) reboots to the
  lock/start screen. A single A press brings up "Press the same button three times.";
  send a few short A taps (default 100 ms `durationMs` omitted works well; long presses or
  bad spacing can fail to register) to reach the home menu.
- **hbmenu folder with a single NRO:** pressing A on the folder launches straight into the
  app. Back out with the app's QUIT GAME / pause menu where available.
- **NetLoader/nxlink** remains the way to get stdout (`nxlink -a <ip> -s app.nro`) after
  pressing Y in hbmenu on TCP 28280; never scan/probe 28280.
- **Home-menu forwarder tiles** (e.g. "Creepers Crawl", titleId `01a769339be39000`) launch
  their NRO directly when selected and virtual **A** is tapped via sys-autopilot — the
  simplest remote start for a game, with no hbmenu/R+A needed. `kickstand run <local.nro>`
  stages the NRO under `/switch/kickstand/` and launches via hbmenu; it binds local port
  **28771** for NRO stdout (run one at a time per host) and returns before exit when the NRO
  does not connect nxlink stdout (poll the game's SD log for its exit marker; exFAT shows
  size 0 until the log closes). `kickstand force-quit` leaves a home-menu "software closed
  because an error occurred" dialog — tap A to dismiss. The Kickstand CLI needs
  `~/.config/kickstand/token` (copy from the paired user's config without printing).

## Installed tools / applets (SD `/switch/`)

| Tool | Path | Version / notes |
|---|---|---|
| sys-ftpd | sysmodule `420000000000000E` | 1.0.5 **rebuilt** from source (address_space_type 1, force_debug false, `inputPoller(void*)` for libnx 4.12). Port 5000, user/pass `<user>`/`<password>`, config `/config/sys-ftpd/config.ini`; log only if `/config/sys-ftpd/logs/ftpd_log_enabled` exists. Verified on both consoles. |
| haze ("USB File Transfer") | `/switch/haze.nro` | Atmosphère bundled applet; MTP over USB; exits with PLUS. USB path not exercised from this host (no USB write perms/root). |
| DBI 912 | `/switch/DBI/DBI.nro` + `dbi.config` | `rashevskyv/dbi` latest (`912ru`, Sep 2026). Russian-only UI upstream (issue #370). MTP responder (X), FTP 5000/6000, USB/network installs, file manager. PC backend staged `switch-deploy/dbi/dbibackend.tar.xz`. |
| Goldleaf 1.2.1 | `/switch/Goldleaf/Goldleaf.nro` | `XorTroll/Goldleaf`, Sep 2026; logs/settings in `/switch/Goldleaf/`; Quark.jar staged `switch-deploy/goldleaf/Quark.jar` (java 9+). |
| Tinfoil 23.0 R6 | `/switch/tinfoil/tinfoil.nro` (+ db/licenses/socket.json) | Latest (`tinfoil.io/release.json` 23.0 R6); tinfoil.io downloads need browser UA+Referer. Applet NRO; needs title override/high memory. Old 2021 NSP home icon (`050000BADDAD0000`) removed because no sigpatches under 1.12.3 → "corrupted data". Backups `$HOME/switch-deploy/tinfoil/`. |
| aio-switch-updater | `/switch/aio-switch-updater/` | present on .165 (2021 build) and .171; not updated. |
| daybreak / reboot_to_payload | `/switch/*.nro` | 1.12.3 versions on both consoles. |
| Atmosphère GDB stub | `/atmosphere/config/system_settings.ini` | `[atmosphere]\nenable_standalone_gdbstub = u8!0x1`; TCP **22225** (dmnt.gen2 replaces dmnt at boot). Verified both consoles. See below. |
| SysDVR 6.3 | sysmodule `00FF0000A53BB665` | `/atmosphere/contents/00FF0000A53BB665/{exefs.nsp,flags/boot2.flag,toolbox.json}`, `/config/sysdvr/rtsp` (RTSP mode), `/switch/SysDVR-conf.nro`. Verified both consoles. See below. |
| Kickstand 0.1.2 | sysmodule `42000000004D4350` + `/switch/kickstand/kickstand.nro` | `Angle-Brackets/kickstand`; sysmodule installed with boot2 **enabled**, PC CLI paired (host `.config/kickstand`). Verified on both consoles. See below. |

Alternatives (not installed): `mtheall/ftpd` (standalone FTP app), `nxmtp` (old MTP
sysmodule), `sys-hidplus` (network input; archived), `hb-appstore` (homebrew store),
`NX-Shell` (file manager), `RandomTask-1/sys-ftpsrv` (modern ftpsrv-based FTP; keep
sys-ftpd for now — see S4 note).

## Atmosphère standalone GDB stub (S1)

- Enable in `/atmosphere/config/system_settings.ini`:
  `[atmosphere]` + `enable_standalone_gdbstub = u8!0x1`; reboot.
- At boot dmnt.gen2 is launched instead of dmnt and listens on **22225**.
- Attach with `$DEVKITPRO/devkitA64/bin/aarch64-none-elf-gdb`:
  ```sh
  aarch64-none-elf-gdb -batch -ex "set pagination off" \
    -ex "target extended-remote <switch-ip>:22225" \
    -ex "info os processes" -ex "detach"
  ```
- **Always `detach`** before gdb exits; a hard exit can leave the stub unresponsive
  until reboot. `monitor wait application` suspends the next launch for attach.
- Works alongside Kickstand: NROs launched by `kickstand run` remained debuggable
  with the stub enabled (Kickstand attaches via svcDebugActiveProcess to apps it
  launched; it cannot attach to an NRO launched from hbmenu/nxlink — see below).
- Breakpoint/symbol test: get NRO base from `kickstand memory`, then
  `add-symbol-file app.elf <base>`, `break consoleUpdate`, `continue`; hit and
  symbolized `bt` to source line work. Always `detach`.

## SysDVR 6.3 (S2)

- `exelix11/SysDVR`; layout above. Default config `/config/sysdvr/rtsp` = RTSP simple
  network mode, no PC client needed:
  ```sh
  ffmpeg -hide_banner -loglevel warning -rtsp_transport tcp \
    -i "rtsp://<switch-ip>:6666/" -t 4 -c copy -y /tmp/sysdvr-rtsp.mp4
  ffprobe /tmp/sysdvr-rtsp.mp4   # h264 1280x720 + pcm_s16be 48 kHz stereo
  ```
  Needs a game with video recording enabled (CTR works); does not capture applets or
  system UI. Non-monotonic DTS warnings are benign.
- Managed dotnet SysDVR client needs ffmpeg 7+ (libavcodec.so.59) and SDL2; host has
  ffmpeg 6, so use RTSP mode. Zip staged `switch-deploy/sysdvr/SysDVR.zip`.
- Post-reboot (both consoles): sysmodule `sysmodule` is present in gdb process list
  (boot2) and port 6666 opens once network is up. USB mode untested (no Switch USB
  device attached to host: `lsusb` shows no `057e:xxxx`); RTSP capture requires a
  recording-enabled game running.
- `.171` anomaly (2026-12-30): after Kickstand install + reboot, folder
  `atmosphere/contents/00FF0000A53BB665/` was empty and SysDVR was absent from the
  process list (config `/config/sysdvr/rtsp` and `SysDVR-conf.nro` were still present).
  Re-uploading exefs/boot2.flag/toolbox.json and rebooting brought SysDVR back
  (`sysmodule 129`, port 6666 open). Verify files if SysDVR stops appearing.

## Kickstand 0.1.2 (S3)

- `Angle-Brackets/kickstand`, Rust sysmodule + NRO + PC CLI/MCP (47 MCP tools).
  Staging: `$HOME/switch-deploy/kickstand/` (nro, nsp, Linux tarball,
  `SHA256SUMS` verified).
- Install/verify done on .165 and .171 (pairing codes 994248 / 959410):
  1. Copy `kickstand.nro` → `/switch/kickstand/kickstand.nro`; open from hbmenu.
     Screen shows 6-digit pairing code; daemon TCP **28790**, discovery UDP 28791.
  2. PC: `kickstand discover`, `kickstand pair <CODE> --host <switch-ip>`.
  3. `kickstand sysmodule install sys-kickstand.nsp --host ...` opens Album applet
     mode, uploads NSP + token, hot-swaps sysmodule (no reboot). Title id
     `42000000004D4350`; token in `/kickstand/token.txt`.
  4. `kickstand sysmodule enable` creates `boot2.flag`; disable with
     `kickstand sysmodule disable`; rollback = delete
     `/atmosphere/contents/42000000004D4350/` (+ `kickstand.nro`).
- Verified commands: `ping`, `status`, `apps`, `resources`, `screenshot OUT.jpg`,
  `keep-awake [MIN]`, `run <local.nro>` (launches with full memory), `memory`,
  `threads`, `sysmodule status/install/enable`.
- `.171` install quirks (2026-12-30): while Kickstand NRO runs in full title-override
  mode, `sysmodule install` uploaded NSP/token but reported "the Album didn't open" and
  left `pid: None`; `sysmodule start` brought it up (pid 138), `sysmodule enable` set
  boot2, and after reboot `kickstand ping --host <second-switch-ip>` answered as
  Sysmodule (pid 129) with boot2 true. `pair --host <second-switch-ip>` rewrote
  `~/.config/kickstand/host` to `.171` — always pass `--host` when switching consoles.
  `.171` auto-sleeps / loses Wi-Fi quickly at the lock screen; keep it awake or set
  Auto-Sleep Never before long operations.
- **Debug attach rule**: `memory`/`threads` fail with
  `attaching to the application as its debugger: 2001-0125 (result 0xfa01)` when the
  current app was not launched by Kickstand (e.g. hbmenu NRO via nxlink/override).
  Launch homebrew through `kickstand run` (or `kickstand test` config) and the same
  commands work and symbolize `nro+0x...`.
- **SD allowlist**: scripted/agent CLI runs refuse paths outside Kickstand's dirs
  (`/switch` etc.) with "outside the folders agents may read without asking". The
  user must type `kickstand allow /switch` (add `--write`) in a terminal themselves —
  an agent/script gets "type `kickstand allow` in a terminal yourself". Alternative:
  configure `~/.config/kickstand/projects.json` (each project's dest folder is
  auto-allowed). Local files uploaded via `kickstand run` go to
  `/switch/kickstand/` (allowed).
- **projects.json** (configured 2026-12-30) at `~/.config/kickstand/projects.json`:
  - `hello-switch`: dir `$HOME/switch-homebrew/hello-switch`, build
    `bash -c 'source $HOME/dkproot/env.sh && make -j4'`, dest
    `/switch/hello-switch/hello-switch.nro`.
  - `raylib-demo`: dir `$HOME/switch-homebrew/raylib-demo`, build sources env +
    `export RAYLIB_NX=$HOME/switch-homebrew/raylib-nx`, dest
    `/switch/raylib-demo/raylib-demo.nro`.
  - Verified: `kickstand test hello-switch --seconds 5` and `kickstand test
    raylib-demo --seconds 5` build, verify NRO/ELF build id, deploy, launch and
    supervise.
- **libkickstand hot reload** (verified 2026-12-30): source copied to
  `$HOME/switch-deploy/kickstand/libkickstand`, built `libkickstand.a` with devkitA64
  (`make -C ...`). Both `hello-switch` and `raylib-demo` Makefiles include
  `$(KICKSTAND_DIR)/kickstand.mk`, add `$(KICKSTAND_LDFLAGS)`, and link
  `-L$(KICKSTAND_DIR) -lkickstand` before other libs (force relink with `make clean`).
  `kickstand reload <nro> --dest /switch/kickstand/hello-switch.nro --elf <elf>` took
  the `next-load` hook path: "reloaded through the app's next-load hook in 10.3 s
  (upload 0.13 s, exit 0.15 s)" — same hbloader pid, no hbmenu. NRO contains
  `kickstand-lib/1`/`kickstand/next-load` markers (`strings` shows them).
- **GDB breakpoint test** (2026-12-30): after `kickstand test hello-switch`, NRO base
  from `kickstand memory`; `aarch64-none-elf-gdb` → `target extended-remote
  <ip>:22225` → `attach <pid>` → `add-symbol-file hello-switch.elf <NRO base>` →
  `break consoleUpdate` → `continue` hit the breakpoint, `bt` showed
  `consoleUpdate ← main source/main.cpp:45`, `detach` clean.
- **Reboot/boot2 verification** (2026-12-30): `POST :4150/power/restart` returned in
  ~14 s; console booted CFW automatically. Kickstand sysmodule (pid 131, `sys-kicksta`)
  starts at boot with boot2, daemon answers after ~45 s; gdb 22225 works; gdb process
  list shows `autopilot 127`, `sys-ftpd 128`, `sysmodule 130` (SysDVR), `sys-kicksta
  131`.
- **sys-autopilot hang risk**: right after boot, `GET /screenshot` returned 500
  (`rc 0xe0ce`) and the next `/screenshot` hung; sys-autopilot is single-threaded and
  then reset all HTTP connections (`curl` exit 56/000) until a reboot, while Kickstand
  (28790), gdb (22225) and FTP (5000) kept working. Avoid `/screenshot` during
  boot/lock-screen transitions; prefer Kickstand `screenshot` or wait for a running
  app. Recovery needs a console reboot (user power cycle / RCM).
- Kickstand `reboot` requires `/atmosphere/reboot_payload.bin` to be a hekate payload
  (`ICTC` magic at 0x118); the default 1.12.3 fusee.bin fails with "isn't hekate (no
  ICTC magic), refusing to reboot into it". Leave reboot_payload = fusee.bin.
- `run sdmc:/switch/hello-switch/hello-switch.nro` worked on hardware (screen showed
  Hello homebrew); stdout stream printed nothing for that build (libnx printf may need
  `-s`/console output path; not blocking).
- **Hbmenu R+A gotcha**: the override key is checked when the title *actually
  launches*, i.e. at the profile picker confirmation. Hold **R**, press **A**, keep R
  held while selecting the user with A, then release. Releasing R before confirming
  starts the game. Also: R+A override doesn't apply to system applets (News/NSO) —
  those show "link to a Nintendo Account" / applet screens; use a real game tile.
  Closing a suspended game: HOME → **X** ("Close the software...?") → RIGHT + A.

## S4 — sys-ftpsrv vs sys-ftpd

- `RandomTask-1/sys-ftpsrv` (Oct 2026): ftpsrv-based (sphaira's server), no heap,
  resume/MLSD, per-device mounts, listens 5000; NSP layout
  `atmosphere/contents/4200000000000F7B/`, config `/config/sys-ftpsrv/config.ini`.
  Overlay requires Ultrahand + nx-ovlloader (HOS 16+), and it will not start without
  a configured user/pass or anonymous login; conflicts with sys-ftpd on port 5000.
- Decision (fw 12.1/10.1): keep verified **sys-ftpd** on both consoles. Park
  sys-ftpsrv with the HOS 16+ overlay stack (switch when firmware is updated).

## Deploy / launch plumbing

- **NetLoader + nxlink**: hbmenu activated with **Y**; TCP 28280 (client 28771).
  `nxlink -a <ip> app.nro` uploads & launches; `-s` streams stdout. Never probe/scan
  28280 (a bare connect consumes the listener; nmap as non-root connect-scans too).
  On .171 this was the only way in before sysmodules were installed.
- **Override (R+A → hbmenu)**: requires `/atmosphere/config/override_config.ini` with
  `[hbl_config] override_any_app=true`, `override_any_app_key=R`,
  `override_any_app_address_space=39_bit`, `path=atmosphere/hbl.nsp`; parsed at boot.
  Atmosphère 1.12.3 ships those keys commented out, so without the file R+A just starts
  the game. Album opens hbmenu applet mode.
- **Files on SD via USB**: haze (MTP), DBI MTP (X), Goldleaf/Quark, or sys-ftpd/FTP.
- **Host note**: no avahi/dns-sd and `/etc/nsswitch.conf` has no mdns resolver, so
  `*.local` names won't resolve here; use the IPs.

## Further dev/debug tools (surveyed 2026-12-30)

- **Kickstand** (`Angle-Brackets/kickstand` v0.1.2): **installed & verified on .165
  (S3)** — sysmodule boot2 + NRO + PC CLI paired; works on fw 12.1.0. Rust
  sysmodule/NRO + PC CLI/MCP (~47 tools): one-call build/test, full-memory run_nro via
  hbl title override, hot-reload + libkickstand, screenshots/wait_screen/GIF/audio,
  input/macros, backtrace symbolization/crash decode, memory read/write, SD
  grep/tail, keep_awake, reboot to Hekate/UMS.
- **Atmosphère GDB stub** (built-in): **enabled & verified on .165 (S1)** —
  `enable_standalone_gdbstub = u8!0x1` in `[atmosphere]` of
  `/atmosphere/config/system_settings.ini`, TCP 22225, `aarch64-none-elf-gdb` →
  `target extended-remote <ip>:22225`.
- **SysDVR** v6.3 (`exelix11/SysDVR`): **installed & verified on .165 (S2)** —
  sysmodule `00FF0000A53BB665` + SysDVR-conf.nro; RTSP `rtsp://<ip>:6666/` streams
  720p30 H264 + 48 kHz stereo for games with video recording enabled (fw 6.0.0+;
  optional dvr-patches). PC Linux flatpak not needed in RTSP mode.
- **Ultrahand overlays** (`ppkantorski/Ultrahand-Overlay` v2.6.5 + nx-ovlloader;
  Status-Monitor-Overlay, ovl-sysmodules, FPSLocker, sys-clk, ReverseNX-RT, QuickNTP):
  require **HOS 16.0.0+** — unavailable on fw 12.1/10.1 without firmware update.
- **sys-ftpsrv** (`RandomTask-1/sys-ftpsrv`): modern ftpsrv-based FTP sysmodule
  (resume/MLSD, no heap, per-device mounts); conflicts port 5000 with sys-ftpd; overlay
  needs Ultrahand.
- Others: EdiZon-SE (cheats/memory), sys-con (third-party pads), NX-Shell (old),
  nxmtp (old), nxdumptool (archived).
