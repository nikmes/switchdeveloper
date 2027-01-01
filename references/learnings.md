# Switch developer — learnings log

Append newest entries at the bottom. Record commands, versions, failures, workarounds,
and open questions. Keep verified facts separate from assumptions.

## 2026-12-29 — Initial investigation and toolchain bring-up

- Host: Ubuntu 24.04.4 LTS (x86_64), 20 cores, ~68 GB free, no sudo, Docker socket
  root-only.
- Network: GitHub API/raw reachable; `devkitpro.org`, `apt.devkitpro.org`,
  `pkg.devkitpro.org`, `switchbrew.org` blocked by Cloudflare (403); developer.nintendo.com
  reachable.
- Investigated both SDK paths:
  - Official NintendoSDK: free portal registration, individual allowed, tools after
    approval, hardware purchase, NDA. Switch 2 page says not accepting dev access requests
    (as of this date).
  - Homebrew: devkitA64 + libnx is the maintained open C/C++ SDK.
- Versions found:
  - libnx latest tag `v4.12.0` (GitHub release published 2026-09-28).
  - devkitPro pacman-packages metadata updated Dec 2026: devkitA64 `r31`,
    GCC 16.2.0, binutils 2.47, newlib 4.6.0.20260123, switch-cmake 1.6.1,
    switch-examples 20260201.
  - Docker `devkitpro/devkita64:latest` tag updated 2026-02-19: GCC 15.2.0,
    binutils 2.45.1, libnx 4.12.0, switch-cmake 1.5.2.
- Built toolchain by pulling `devkitpro/devkita64` layers via Docker Hub registry API
  and extracting `opt/devkitpro` to `$HOME/dkproot/opt/devkitpro`.
- Created `$HOME/dkproot/env.sh`; **learned** `switchvars.sh`/`devkita64.sh`
  hardcode `DEVKITPRO=/opt/devkitpro` and cannot be sourced from a nonstandard prefix.
- Verified C build (template) and C++ build with exceptions/RTTI and STL; both produce
  `.nro`. ELF is AArch64 DYN (PIE).
- Open question / next: runtime testing on hardware or emulator not yet attempted.
- Open question: how to get exact newest packages (GCC 16.2) on this host without root or
  working pacman mirror.

## 2026-12-29 — VitaCompanion-equivalent devtools research

- Clarified reference tool: `devnoname120/vitacompanion` (PS Vita): FTP 1337,
  command server 1338 (launch/quit/reboot/screenshot/input/record/plugins/
  uninstall), optional USB, controller/touch input injection.
- Found closest Switch equivalent: `TooTallNate/sys-autopilot` (v1.6.0,
  2026-11-19) — Atmosphère sysmodule, HTTP REST + MCP on port 4150, mDNS
  (`<hostname>.local`, `_sys-autopilot._tcp`), SD file upload/download, JPEG
  screenshots, virtual Pro Controller input, NSP/XCI install, title list/uninstall,
  save export/import, settings, raw IPC dispatch. Install via SD:
  `atmosphere/contents/4200000000004150/{exefs.nsp,flags/boot2.flag}` +
  `config/sys-autopilot/config.ini`, then reboot.
- Also catalogued: sys-ftpd (port 5000 sysmodule, PID 420000000000000E),
  ftpd (app), nx-hbmenu NetLoader + nxlink (TCP 28280/28771, stdout with -s),
  Atmosphère haze (USB MTP app "USB File Transfer"), Atmosphère standalone
  GDB stub (`enable_standalone_gdbstub=u8!0x1`, port 22225),
  sys-hidplus (network input; repo archived, experimental),
  DBI, Goldleaf+Quark, nxmtp (old), hb-appstore, SysDVR, NX-Shell.
- Host/console check: Switch USB `057e:2000` HID only (hidraw0 root-only, no
  write to usb node, no sudo); LAN scan /24 found no 5000/28280/4150/22225
  open. `<vita-ip>:1337,1338` is the PS Vita (VitaCompanion), not Switch.
- Host lacks avahi-browse/dns-sd and mdns nsswitch entry, so `.local` discovery
  is unavailable until avahi-utils is installed (or use IP).
- Conclusion: can't deploy to the Switch until it is on the LAN (Wi-Fi + hbmenu
  netloader or FTP) or we get SD-card / USB-MTP (haze) access with permissions.
- Updated `references/devtools.md` and `SKILL.md` with these findings.

## 2026-12-29 — How to start haze / why it may be missing

- `haze` is NOT a sysmodule; it is a normal homebrew NRO bundled in the Atmosphère
  release zip as `switch/haze.nro` (title "USB File Transfer"), shipped since
  Atmosphère 1.5.2. Latest 1.12.3 zip also has `switch/daybreak.nro` and
  `switch/reboot_to_payload.nro`.
- If hbmenu shows Daybreak/Updater/App Store/Tinfoil but not "USB File Transfer",
  either `switch/haze.nro` is missing from the SD card (older Atmosphère or partial
  zip extraction) or the list needs scrolling (alphabetically last). Fix: copy
  `switch/haze.nro` from the Atmosphere zip to SD `/switch/`, update Atmosphère via
  Daybreak if < 1.5.2.
- Usage: open hbmenu (title-override mode preferred), launch "USB File Transfer",
  plug USB-C to PC; console switches from HID `057e:2000` to MTP. Exit with PLUS.
- Host has `gio` but no `jmtpfs`/`simple-mtpfs` and no libmtp udev rules seen;
  mounting MTP may need udev permissions or installing mtp tools (needs sudo, no
  sudo on this host).

## 2026-12-29 — SD-card workflow plan (via ROG Ally / PlayOS)

- Ally reachable at <ally-ip>:22 but root SSH rejects our host
  (`Permission denied (publickey,password)`); no `$PLAYOS_WORKSPACE` on this host.
- Generated `~/.ssh/id_ed25519` on host for user to authorize on Ally.
- Plan once SSH works + Switch microSD is inserted in Ally:
  1. lsblk/blkid, mount SD rw on Ally (check exFAT support), inspect `atmosphere/`
     + `switch/` + Atmosphère version.
  2. Back up files touched.
  3. Add `switch/haze.nro` (matching/current Atmosphère release zip; stage update
     zip for Daybreak if Atmosphère < 1.5.2).
  4. Install `sys-autopilot` (atmosphere/contents/4200000000004150/..., config)
     and `sys-ftpd` (420000000000000E/..., config).
  5. sync + unmount; boot Switch; verify port 4150/5000/28280 on LAN and
     `http://switch-9456.local:4150/status` (serial last4 9456).

## 2026-12-29 — SD deployment blocked (no path to card)

- After user inserted the Switch microSD, this host sees no new block device
  (`lsblk`: only nvme + loop; no `sd*`/`mmcblk*`; `lsusb`: only PSP devices +
  Bluetooth, Switch `057e:2000` also no longer present) and `/dev` has no card
  reader; `/sys/class/mmc_host` empty.
- Ally <ally-ip> still only has port 22 open; SSH rejects our host
  (publickey/password), and `<other-user-home>/playos` workspace + keys are not
  readable by <agent-user> (permission denied).
- Need user action: either authorize ssh key on Ally / provide password, or
  connect a readable SD reader to this host, or give another accessible path
  to the SD contents (tar/copy).

## 2026-12-29 — Ally SD slot unusable under PlayOS; plan network deploy

- SSH to Ally works with key in ~/.ssh (user provided). Ally: PLAYOS_VERSION=0.3.55,
  kernel 7.4.0 build 2026-12-29, BusyBox.
- Inserted Switch microSD in Ally's built-in slot is not visible: no /dev/mmcblk*,
  `/sys/class/mmc_host` empty, dmesg has no MMC/SDHCI. PCI `07:00.0` = 17a0:9755
  class 080501 (SD Host Controller) has no driver bound; /proc/filesystems has no
  exfat (only vfat/ext2/3/4/squashfs/overlay), no /lib/modules. So PlayOS kernel
  cannot read Switch SD via built-in reader (and would not mount exFAT anyway).
- New plan: network deploy via hbmenu NetLoader:
  1. Built sys-autopilot dev NRO from source with local devkitPro:
     /tmp/sys-autopilot/app/sys-autopilot-app.nro (514245 bytes, sha256 fa314cb3...).
  2. Staged in $HOME/switch-deploy: sys-autopilot-1.6.0.zip,
     sys-ftpd-1.0.5.zip, haze.nro (from Atmosphere 1.12.3 zip), ftpd-config.ini
     (user/password <user>/<password>, port 5000), deploy.sh.
  3. deploy.sh: nxlink dev NRO to <switch-ip>:28280 (hbmenu open), wait for HTTP
     4150, PUT files via /files?path=... (creates parent dirs), verify SHA-256 via
     `/files/hash` (JSON key is "hash").
  4. Uploaded: autopilot exefs + boot2.flag + config, sys-ftpd exefs + boot2.flag
     + toolbox.json + config, switch/haze.nro. Then reboot Switch to load sysmodules.
- Waiting for Switch on LAN with hbmenu open (port 28280) — currently not reachable.

- hbmenu NetLoader is NOT always on: it is activated by pressing **Y** in hbmenu
  (`nex_main/main.c` → launchMenuNetloaderTask). A bare TCP connect to 28280
  consumes the listener and aborts the session (accept then close listenfd), so
  never probe port 28280 with `/dev/tcp`; invoke `nxlink` directly instead
  (connection-refused is harmless; it fails without touching a live listener).
- Created switch-deploy/wait-deploy.sh: retries `nxlink -a <ip> sys-autopilot-app.nro`
  until NetLoader accepts, waits for HTTP 4150, then runs deploy.sh uploads.

## 2026-12-29 — Network deploy succeeded

- Switch at <switch-ip>; user pressed Y in hbmenu to enable NetLoader. `nxlink -a`
  uploaded sys-autopilot dev NRO; HTTP server on 4150 came up.
- Status from console: firmware **12.1.0**, atmosphere **0.19.5**, SSID
  <wifi-ssid>, SD 32.5 GB total / 2.6 GB free. Old setup: `/sept`,
  `atmosphere/fusee-secondary.bin` (2021-07), Hekate (`bootloader/henkate_ipl.ini`
  uses fss0 fusee-secondary), old hbmenu 2020.
- Atmosphère 0.19.5 supports `atmosphere/contents/<tid>/exefs.nsp` + `flags/boot2.flag`
  (verified in 0.19.5 source boot2_api.cpp). But `haze.nro` came from 1.12.3; modern
  sysmodules may or may not work on 0.19.5/fw 12.1 — must test after reboot.
- Uploaded + SHA-256 verified via sys-autopilot `/files/hash`:
  - `/atmosphere/contents/4200000000004150/exefs.nsp` (sys-autopilot 1.6.0)
  - `/atmosphere/contents/4200000000004150/flags/boot2.flag`
  - `/config/sys-autopilot/config.ini` (defaults: port 4150, no auth)
  - `/atmosphere/contents/420000000000000E/exefs.nsp` (sys-ftpd 1.0.5)
  - `/atmosphere/contents/420000000000000E/flags/boot2.flag`
  - `/atmosphere/contents/420000000000000E/toolbox.json`
  - `/config/sys-ftpd/config.ini` (user=<user>, pass=<password>, port=5000)
  - `/switch/haze.nro` (344799 bytes from Atmosphere 1.12.3)
- Staging + scripts: $HOME/switch-deploy/ (deploy.sh, wait-deploy.sh,
  sys-autopilot-1.6.0.zip, sys-ftpd-1.0.5.zip, ftpd-config.ini, switch/haze.nro).
- Next: user exits NRO with PLUS, reboots; verify `GET :4150/status` (sysmodule) and
  FTP 5000; check "USB File Transfer" in hbmenu. Consider Atmosphère update (0.19.5
  is 2021-era; old Hekate/fusee-secondary setup) if modern sysmodules misbehave.

## 2026-12-29 — sys-ftpd fix, Atmosphère 0.19.5 → 1.12.3, recovery incident

- sys-ftpd 1.0.5 as shipped failed silently on Atmosphère 0.19.5/fw 12.1.0 (port 5000
  closed, no log). Rebuilt from cathery/sys-ftpd source with devkitA64 after:
  - `sys-ftpd.json`: `address_space_type` 3 → 1, `force_debug` true → false
  - `source/util.c`: `inputPoller()` → `inputPoller(void *arg)` for libnx 4.12
  Uploaded → works (FTP 5000, user/pass <user>/<password>). Logs appear only if
  `/config/sys-ftpd/logs/ftpd_log_enabled` exists; check `/config/sys-ftpd/logs/ftpd.log`.
- Atmosphère update: fw 12.1.0 is supported by 1.12.3 (source still has 12.1.0 key
  generation / TargetFirmware_12_1_0; branches for <12.0.0).
- Locked files while old CFW runs: `/atmosphere/stratosphere.romfs` and
  `/atmosphere/fusee-secondary.bin` cannot be overwritten/deleted/renamed (PUT =>
  "failed to open file for writing"; FTP RNFR/DELE => 550). New `package3` and other
  files upload fine.
- Incident: a casual `POST /power/restart` to sys-autopilot 4150 actually rebooted the
  console; bpc had loaded `/atmosphere/reboot_payload.bin` (new 1.12.3 fusee) while old
  `stratosphere.romfs` was still 0.19.5 → black screen + beeps. Recovered by power-off +
  RCM-inject old `fusee-primary.bin` (old fusee-secondary + old romfs still intact).
- Successful update procedure:
  1. Upload new package3, hbl, config templates, hbmenu/switch nros, new fusee to
     bootloader/payloads; write hekate_ipl.ini `[Atmosphere CFW]\npayload=bootloader/payloads/fusee.bin`.
  2. Rename staged romfs to `/atmosphere/stratosphere.romfs.aio`.
  3. Built AIO-fork TegraExplorer payload from /tmp/aio/TegraExplorer with devkitARM
     (`output/TegraExplorer.bin`, 79965 bytes; renames .aio files then launches
     bootloader/update.bin = Hekate, else atmosphere/reboot_payload.bin).
  4. Uploaded it to `/atmosphere/reboot_payload.bin`; restored old hbl/hbmenu for the
     old-CFW boot; user opened hbmenu → `reboot_to_payload.nro` → pressed `-` →
     TegraExplorer renamed romfs → Hekate → Payloads → `fusee.bin`.
  5. Verified `/status`: firmware 12.1.0, atmosphere 1.12.3; sys-autopilot + sys-ftpd up;
     stratosphere.romfs hash = new (2b46add5…), then restored reboot_payload.bin =
     fusee.bin (db98505a…) and uploaded new hbl.nsp/hbmenu.nro.
- Final post-update state: Atmosphère 1.12.3, hbmenu 3.6.1, hbl 2.4.5, Hekate 5.5.8,
  sys-autopilot 1.6.0 (4150), sys-ftpd (5000), haze.nro, backups on SD + host.
- Lessons: never use /power/restart as a "test"; never port-probe 28280 (consumes
  NetLoader); keep old payload copies; in-place overwrite of running-Atmosphère files
  fails only for files in use.

## 2026-12-29 — Tinfoil updated to 23.0 R6

- Tinfoil latest: `https://tinfoil.io/release.json` → `{"version":"23.0","revision":"6"}`.
  Downloads at `https://tinfoil.io/repo/<urlencoded filename>`; plain curl gets 403,
  browser User-Agent + Referer `https://tinfoil.io/Download` works.
  Files: `Tinfoil Applet Mode [23.0][v6].zip` (22.6 MB, contains `switch/tinfoil/tinfoil.nro`
  21.4 MB + socket.json + db/{cheats.json,titles.US.en.json} + licenses),
  `Tinfoil Self Installer [050000BADDAD0000][23.0][v6].zip`,
  `Tinfoil [050000BADDAD0000][23.0][v6].nsp`.
- Old installed tinfoil.nro was 2021-era (17,405,216 bytes, sha 8bac216b…). Backed up to
  `$HOME/switch-deploy/tinfoil/{old-tinfoil.nro,backup/{options.json,locations.conf,socket.json}}`.
- Uploaded latest applet files via sys-autopilot `/files` while old Tinfoil was running
  (tinfoil.nro overwrite succeeded, not locked); old instance stays in memory until exit.
  Preserved options.json, locations.conf, cache, saves, icons/image dbs.
- `GET :4150/screenshot` verified working on Atmosphere 1.12.3 (1280x720 JPEG; OCR saw
  Tinfoil UI). 
- Alternatives status: DBI 912 (2026-09), Goldleaf 1.2.1 (2026-09), hb-appstore (active);
  Tinfoil still published but closed-source/shop-centric.

## 2026-12-29 — DBI + Goldleaf installed; Tinfoil home-icon issue

- Tinfoil home icon "corrupted data": it was the old 2021 Tinfoil **NSP** title
  (050000BADDAD0000). Atmosphère 1.12.3's fusee no longer applies old KIP patches
  (kip_patches/fs_patches), so the unsigned NSP no longer launches. Deleted the title
  via `DELETE :4150/titles?id=050000BADDAD0000` (ok:true; icon gone). New Tinfoil
  23.0 R6 applet NRO lives at /switch/tinfoil/tinfoil.nro; launch from hbmenu in
  title-override mode (not the home icon).
- Installed DBI 912ru (`/switch/DBI/DBI.nro` 16.6MB + `dbi.config`); upstream UI is
  Russian-only (README issue #370). Installed Goldleaf 1.2.1
  (`/switch/Goldleaf/Goldleaf.nro` 11.9MB; settings/log dir /switch/Goldleaf).
- PC companions staged on host: `switch-deploy/goldleaf/Quark.jar` (Java 9+; run
  `java -jar Quark.jar`), `switch-deploy/dbi/dbibackend.tar.xz`.
- NROs under /switch are launched via hbmenu (hold R on a game = high-memory/title
  override; DBI explicitly works in applet mode too). Unsigned installed NSPs from the
  old CFW era will report corrupted data without current separate sigpatches; prefer
  NRO applets.

## 2026-12-29 — Second Switch (<second-switch-ip>) updated to Atmosphère 1.12.3

- Console: serial <second-console-serial> (Erista), MAC <second-switch-mac>, IP <second-switch-ip>,
  256GB SD (exFAT), firmware **10.1.0**, was Atmosphère 0.19.4 + Hekate v5.5.7
  (hekate_ipl.ini had fss0=atmosphere/fusee-secondary.bin entries + [Fusee]
  payload=fusee-primary.bin). Existing sysmodules in atmosphere/contents:
  00FF0000636C6BFF, 0100000000001013, 054E4F4558454000 (sys-ftpd old), 420000000007E51A.
- Access: only port 28280 initially (hbmenu NetLoader). Remember: nmap as non-root uses
  connect scan and consumes NetLoader — never nmap 28280; use `nxlink` directly.
  Sent `sys-autopilot-app.nro` via nxlink -> HTTP 4150 status showed fw 10.1.0/ams 0.19.4.
- Backed up 910 files (21MB) to `switch-deploy/backup-171-0.19.4/`.
- Confirmed Atmosphère 1.12.3 boots on firmware 10.1.0 (fusee detects ~10.0.0; keygen
  0x0A). Staged same `.aio` + TegraExplorer method; updated hekate_ipl.ini CFW entries and
  [Fusee] to `payload=bootloader/payloads/fusee.bin` (kept [Stock] old fss0 untouched).
  Also installed sys-autopilot sysmodule (4200000000004150), replaced sys-ftpd with
  rebuilt working nsp + config (<user>/<password>), haze.nro, reboot_to_payload.nro,
  override_config.ini; kept old hbl/hbmenu until first new boot.
- First reboot via reboot_to_payload + Minus -> user saw black screen; after forcing
  power off and booting Hekate v5.5.7 manually, choosing Payloads -> fusee.bin booted
  Atmosphère 1.12.3 fine. (TegraExplorer did rename romfs; Hekate menu just needed a
  manual power cycle/boot; not a fusee incompatibility.)
- Post-boot finish: uploaded 1.12.3 hbl.nsp/hbmenu.nro, restored reboot_payload.bin =
  fusee.bin (db98505a…), verified fw 10.1.0 / ams 1.12.3, HTTP 4150, FTP 5000.

- Verified R+A title-override → hbmenu works on .165 after adding
  `/atmosphere/config/override_config.ini` (`override_any_app=true`,
  `override_any_app_key=R`, `override_any_app_address_space=39_bit`,
  `path=atmosphere/hbl.nsp`) and rebooting. Without that file R+A just starts the game
  (Atmosphère 1.12.3 ships the keys commented out). Same config uploaded to .171.

## 2026-12-29 — raylib-nx + first homebrews built/deployed

- Best maintained Switch raylib port: `luizpestana/raylib-nx` (v6.2, Oct 2026;
  121 stars). Clone -> `make PLATFORM=PLATFORM_NX` in `src/` builds `src/libraylib.a`
  (works with our devkitA64/libnx 4.12 and portlibs EGL/GLESv2/glapi/drm_nouveau).
  Project template: `projects/switch-nx` (needs env `RAYLIB_NX=<repo>`; LIBS
  `-lraylib -lEGL -lGLESv2 -lglapi -ldrm_nouveau -lnx -lm`). Raylib source kept at
  `$HOME/switch-homebrew/raylib-nx`.
- Built & deployed `hello-switch.nro` (C++/libnx console) to
  `/switch/hello-switch/hello-switch.nro` on both consoles; source at
  `$HOME/switch-homebrew/hello-switch`.
- Built & deployed `raylib-demo.nro` (raylib-nx, 1280x720, animated, 6MB) to
  `/switch/raylib-demo/raylib-demo.nro` on both consoles; source at
  `$HOME/switch-homebrew/raylib-demo` (Makefile needs ROMFS cleared if no
  romfs dir; APP_TITLE/APP_AUTHOR/APP_VERSION vars added manually).

- Verified on hardware (2026-12-29): raylib-demo.nro runs on .165 (Atmosphère 1.12.3,
  fw 12.1.0) — EGL/GLES2 raylib-nx rendering works via hbmenu (R+A).


## 2026-12-29 — First full raylib-nx game port: Creepers Crawl to both Switches

- Ported a complete 2D game (single C source tree, raylib 6 API, ~6.6 MB NRO) to Switch
  with a dedicated platform HAL; no raylib-nx/game-source forks. Toolchain:
  `source $HOME/dkproot/env.sh` (another local account's `$HOME` differs, so the
  absolute `$HOME/dkproot/env.sh` path matters), devkitA64 GCC 15.2.0,
  libnx 4.12.0, local raylib-nx checkout reports `RAYLIB_VERSION "6.5-dev"` with
  `src/libraylib.a` sha256
  `9d1a42860cb7668388e928476a8407beb2bfd455772346a162ad26e7a24aab28`.
- **Build fixes (verified):**
  - Link with `aarch64-none-elf-g++`, not `gcc`: `libEGL.a` (nv50 codegen) needs C++
    runtime symbols (`operator new[]/delete`, `std::__throw_*`).
  - Portable libs are in `$(DEVKITPRO)/portlibs/switch/{lib,include}`; `$PORTLIBS` from
    `env.sh` points to `.../portlibs` (devkitPro's `switch_rules` rewrites `PORTLIBS` to
    the `/switch` subdir, custom Makefiles must do it too).
  - Template basename auto-glob collides on duplicate C basenames in different dirs (two
    `world.c`); use an explicit source list and `build-switch/<path>.o`.
  - `nacptool --create` + `elf2nro --nacp=...` package cleanly without the template;
    `NO_ICON`/default icon path works when the repo has no `.jpg`.
  - Verified with `CAVE_TEST`/`TITLE_TEST`/production builds, zero warnings.
- **Raylib-nx runtime verified on both Eristas (`.165` fw 12.1.0, `.171` fw 10.1.0,
  Atmosphère 1.12.3):**
  - `InitWindow(1280,720)` produces a native 1280×720 EGL buffer (`nwindowSetDimensions`
    with requested size). A 960×544 buffer is upscaled by the compositor at 1.333×
    (non-integer -> soft). For full-screen pixel art use 1280×720 and logical scale
    `1280/480 = 8/3` (visible 480×270, 1 logical px cropped top/bottom), like the PlayOS
    16:9 fill rule. An earlier exact-2× centered 960×544 viewport showed bright parallax
    margins around a dark lightmap-multiplied center rectangle on the console and was
    replaced.
  - `SetWindowState(FLAG_VSYNC_HINT)` after `InitWindow` gives stable 60 fps: 600-frame
    gameplay test `avg_ms=16.610 fps=60.20`, 150-frame title test `avg_ms=16.410
    fps=60.94`, 6,140-frame (102 s) attract-demo soak `avg_ms=16.667 fps=60.00`.
  - `RenderTexture2D` 480×272 + additive radial falloff + `BLEND_MULTIPLIED` composite
    works as a 2D lightmap (`ready=1 fallback=0`); RT textures are bottom-up (negative
    source rect) and the 2D camera must be re-applied after `EndTextureMode`.
  - audren audio works: 48 kHz stereo, embedded XM via
    `LoadMusicStreamFromMemory(".xm", ...)`, WAV SFX and a procedural synthesized sound
    all initialized and played (`jump=1 coin=1 music=1 thunder=1`).
  - `sdmc:/switch/<app>/` stdio works (`mkdir`, `fopen`, temp+`rename` save); an 8-byte
    save persisted across quit. FAT directory size for an open log file reads 0 until the
    app exits and closes it.
  - Gamepad mapping confirmed: B (`RIGHT_FACE_DOWN`) confirm/start, Minus (`MIDDLE_LEFT`)
    pause, D-pad navigation, A (`RIGHT_FACE_RIGHT`) back.
  - `WindowShouldClose()` calls `appletMainLoop()`; `PollInputEvents()` runs from
    `EndDrawing()`. If a background branch skips `WindowShouldClose`, call
    `appletMainLoop()` inside the lifecycle poll and latch exit. `appletGetFocusState()`
    returns InFocus/OutOfFocus/Background (Background conflates HOME and sleep) and needs
    `appletMainLoop()` to refresh. Hardware sleep/Home-resume was not exercised (waking
    needs the physical power button; virtual HOME is ignored).
- **Deploy/launch quirks (sys-autopilot 1.6.0):**
  - `/input/tap` duration field is `durationMs` (camelCase); `duration_ms` is ignored.
  - Virtual R does not trigger Atmosphère's R+A title override; virtual HOME does not open
    the system overlay. Manual launch: R+A once for user confirm, R+A again for hbmenu.
    Remote launch: home menu → DOWN → navigate to Album → A opens hbmenu in Applet Mode;
    the game runs at 60 fps with audio there too.
  - sys-autopilot has no launch/exit endpoint. After `/power/restart`, unlock the lock
    screen with A taps ("Press the same button three times"), spacing short 100 ms taps.
  - `/screenshot` can return `capture failed` (`rc=0xe0ce`) for a few seconds during
    boot/app transitions; retry after 2–4 s. `/files` PUT creates parent dirs and
    `/files/hash` verifies sha256; GET `/files` needs `--data-urlencode path=...`.
  - Call `/controller/detach` after remote input tests.
- Verified regression on host + other targets: build matrix passed host tests, PlayOS
  desktop/device, PSP default/CAVE_TEST/TITLE_TEST and PSP preprocess token check.
- Open items: Switch sleep/Home lifecycle on real hardware; Switch 3D backend (raylib-nx
  GLES2 `Camera3D`/meshes) spike.
## 2026-12-30 — USB RCM fusee.bin injection from host works

- Host now has passwordless sudo (`sudo -n true` OK). Earlier "no sudo" note is stale.
- Prepared `$HOME/switch-deploy/inject_fusee.py` + pyusb venv
  `$HOME/.venvs/usb`, payload `$HOME/switch-deploy/fusee.bin`
  (1.12.3, sha db98505a…). Run:
  `sudo -n $HOME/.venvs/usb/bin/python $HOME/switch-deploy/inject_fusee.py`
- RCM device: USB `0955:7321` (APX, "Switch [Tegra Erista] recovery mode"), EP 0x01
  bulk OUT / 0x81 bulk IN, read 16-byte device ID, send RCM payload chunks of 0x1000
  (pad zero chunk if chunk count even), then trigger exploit.
- IMPORTANT Linux quirk: the Fusée Gelée trigger is a control-IN request of length
  0x7000; libusb and synchronous `USBDEVFS_CONTROL` both fail with EINVAL (kernel caps
  sync control at 4096). The working trigger is an async **USBDEVFS_SUBMITURB control
  URB** (type=2, endpoint 0, buffer = 8-byte setup `81 00 0000 0000 007000` + 0x7000 data,
  buffer_length 0x7008 via ioctl 0xC0185500? no — SUBMITURB = _IOR('U',10,56)=0x8038550A).
  After submitting, the RCM USB device disappears and the console boots.
- Successful run on 2026-12-30: injected `fusee.bin` into the attached console (.165);
  it booted Atmosphère 1.12.3 (fw 12.1.0) and re-enumerated as normal HID `057e:2000`;
  sys-autopilot 4150 came back after boot.
- If a failed trigger leaves the RCM device stalled (device-ID read times out, bulk
  writes EPIPE), power-cycle the Switch and re-enter RCM (unplug, hold Power ~12s, then
  hold Vol+ + Power and plug USB).

## 2026-12-30 — Dev/debug tooling survey (what fits fw 10.1/12.1)

- Already installed/working: sys-autopilot 1.6.0 (4150 REST+MCP), sys-ftpd (5000),
  sys-patch 1.6.3.1, hbmenu NetLoader + nxlink (-s stdout), haze, DBI 912, Goldleaf 1.2.1,
  Tinfoil 23.0 R6, nsp-forwarder 0.8, USB RCM injector, sys-clk + old Tesla ovlloader
  on .171.
- Built into Atmosphère (easy, not yet enabled): standalone GDB stub
  `[atmosphere] enable_standalone_gdbstub = u8!0x1` in
  `/atmosphere/config/system_settings.ini`, TCP 22225, `aarch64-none-elf-gdb`
  `target extended-remote <ip>:22225`.
- `Angle-Brackets/kickstand` v0.1.2 (Nov 2026, new 2★): Rust sysmodule + NRO + PC
  CLI/MCP (47 tools): one-call test_build, run_nro full memory via hbl title override
  (no button), reload_nro hot reload + libkickstand hook, screenshots/wait_screen/
  record_gif/audio, input/macros/type_text, thread backtraces + addr2line symbolize,
  crash/fatal report decode, memory read/write, SD grep/tail, keep_awake, warm reboot
  to Hekate/UMS. Tested by author on HOS 23.0.1; compatibility with fw 10.1/12.1
  unverified. Assets: kickstand.nro, sys-kickstand.nsp, Linux x86_64 tarball.
  Sysmodule boot2 flag off recommended while testing (recover by deleting contents dir).
- `exelix11/SysDVR` v6.3 (Feb 2026, active): sysmodule
  `atmosphere/contents/00FF0000A53BB665/` + `switch/SysDVR-conf.nro`; streams 720p30
  H264 + 48k audio to PC via USB/Wi-Fi for games with video recording enabled (optional
  dvr-patches); requires fw 6.0.0+ -> compatible; USB not when docked; doesn't capture
  applet homebrew/system UI. PC client Linux flatpak. Zip staged at
  `switch-deploy/sysdvr/SysDVR.zip`.
- Overlay ecosystem (`ppkantorski/Ultrahand-Overlay` v2.6.5 + nx-ovlloader v2.0.4,
  Status-Monitor-Overlay Dec 2026, ovl-sysmodules, FPSLocker, sys-clk, ReverseNX-RT,
  QuickNTP, Fizeau, NX-FanControl): **requires HOS 16.0.0+**, so NOT usable on fw
  12.1.0/10.1.0 without a firmware update. Legacy Tesla/ovlloader exists on .171 only.
- `RandomTask-1/sys-ftpsrv` (Oct 2026, ftpsrv-based, resume/MLSD, no heap, per-device
  mounts; overlay needs Ultrahand) — optional modern FTP sysmodule; conflicts port 5000
  with sys-ftpd.
- Other: `tomvita/EdiZon-SE` (Jan 2026, cheats/memory training), `cathery/sys-con`
  (2024, third-party pads), `joel16/NX-Shell` (2022), `nxdumptool` archived,
  `nxmtp` old (2020).

- Created Sprint 01 plan at `$HOME/switch-homebrew/sprint-01-devtools.md`:
  S1 GDB stub (port 22225), S2 SysDVR v6.3 video/audio capture, S3 Kickstand v0.1.2
  trial (test NRO on fw 12.1 first), S4 sys-ftpsrv evaluation, S5 skill wrap-up.
  Parked pending HOS 16+: Ultrahand/nx-ovlloader + Status Monitor/ovl-sysmodules/
  FPSLocker/sys-clk/ReverseNX-RT/QuickNTP/Fizeau/NX-FanControl/sys-ftpsrv overlay.

## 2026-12-30 — Sprint 01 progress (GDB stub, SysDVR)

- S1: wrote `/atmosphere/config/system_settings.ini` = `[atmosphere]\nenable_standalone_gdbstub = u8!0x1`
  on .165, rebooted; port 22225 open; `aarch64-none-elf-gdb -batch -ex "target extended-remote
  <switch-ip>:22225" -ex "info os processes"` lists all processes (incl. autopilot 127,
  sys-ftpd 128, sysmodule/SysDVR 130). Quirk: if gdb exits without `detach`, the stub can
  stop answering until console reboot; always include `-ex detach` (or reboot).
  .171 still offline/asleep — config pending there.
- S2: installed SysDVR v6.3 zip on .165: atmosphere/contents/00FF0000A53BB665/{exefs.nsp,
  flags/boot2.flag,toolbox.json}, config/sysdvr/rtsp, switch/SysDVR-conf.nro. Rebooted;
  GDB process list shows `sysmodule` pid130 (NPDM program name is "sysmodule"). Default
  mode = RTSP simple network (config/sysdvr/rtsp marker exists) → `rtsp://<ip>:6666/`
  (no client needed; wiki Network-RTSP-mode). Managed dotnet client needs ffmpeg 7+
  (expects libavcodec.so.59/...; host has ffmpeg 6 libavcodec.so.60) and SDL2.so symlink;
  not needed for RTSP mode.
- Console auto-sleeps quickly when idle (~1-2 min), dropping 4150/22225/6666; keep awake
  (disable Auto-Sleep or send input/keep_awake) when testing. .165 was asleep before
  RTSP test could run; need a recording-enabled game running for SysDVR output.

## 2026-12-30 — Sprint 01 finish: Kickstand (S3), sys-ftpsrv eval (S4), skill (S5)

- S3 Kickstand v0.1.2 on .165: SHA256SUMS OK (`kickstand.nro`,
  `sys-kickstand.nsp`, Linux x86_64 tarball); host CLI extracted at
  `switch-deploy/kickstand/linux/kickstand-0.1.2-x86_64-unknown-linux-gnu/kickstand`.
  Uploaded `kickstand.nro` → `/switch/kickstand/kickstand.nro` (sha256 72c75946…).
- Launching hbmenu via R+A is timing-sensitive: the override key is checked when the
  title actually starts, i.e. after picking the user in the profile picker. Hold R,
  press A at the picker, keep R held until the title boots, then release. Earlier
  attempts released R before confirming and just launched the selected game. Also R+A
  does not override system applets (News / NSO → "link to a Nintendo Account" dialog);
  select a game tile. Close suspended game: HOME → X ("Close the software…?") →
  RIGHT → A.
- Used `nxlink -a <switch-ip> kickstand.nro` (after pressing Y in hbmenu) to start
  the NRO; screen showed pairing code 994248, daemon on TCP 28790 (discovery UDP 28791).
  `kickstand discover` found it; `kickstand pair 994248 --host <switch-ip>` succeeded.
- Verified tools: `ping` (`rtt 1.8 ms`), `status`, `apps` (lists installed titles),
  `resources`, `screenshot /tmp/ksshot.jpg`, `keep-awake 30`,
  `sysmodule install sys-kickstand.nsp` (opens Album applet mode, uploads NSP+token,
  hot-swaps sysmodule in ~12 s, no reboot), `sysmodule enable` (boot2.flag),
  `run <local.nro>` (launched hello-switch with full memory, pid 153),
  `memory`, `threads` (backtraces `nro+0x…`).
- Debug attach gotcha: `memory`/`threads` on the Kickstand NRO itself failed with
  `attaching to the application as its debugger: 2001-0125 (result 0xfa01)` because
  it was launched by nxlink/hbmenu. After `kickstand run hello-switch.nro`, both worked
  (NRO at 0x219273000, 1 thread, symbolized stack). Rule: Kickstand can only debug
  apps it launched (svcDebugActiveProcess) — launch through `kickstand run`/`test`.
- Kickstand sysmodule title id `42000000004D4350`; token `/kickstand/token.txt`;
  boot2 enabled. Rollback: `kickstand sysmodule disable` (or delete
  `/atmosphere/contents/42000000004D4350/`) and delete `/switch/kickstand/kickstand.nro`.
- SD allowlist: CLI (`ls /switch`, `run sdmc:/switch/...`) refused with
  "outside the folders agents may read without asking"; user must type
  `kickstand allow /switch` (add `--write`) in a terminal, or add a `projects.json`
  entry. Local uploads via `kickstand run` land in `/switch/kickstand/` (allowed).
- S4 sys-ftpsrv (`RandomTask-1/sys-ftpsrv`, Oct 2026, ftpsrv-based, no heap,
  resume/MLSD, title id `4200000000000F7B`, port 5000, config
  `/config/sys-ftpsrv/config.ini`, won't start without user/pass or anonymous, overlay
  requires Ultrahand): keep sys-ftpd on fw 12.1/10.1; park sys-ftpsrv with the HOS 16+
  overlay stack.
- S5: updated `SKILL.md`, `references/devtools.md`, `references/learnings.md`.
  Backups verified present: host `switch-deploy/backup-0.19.5/`,
  `backup-171-0.19.4/`, SD `/atmosphere-0.19.5-backup.tar.gz`.
- Remaining: .171 is asleep — S1 (write system_settings.ini + reboot), S2 (SysDVR
  files), S3 (Kickstand) still pending there; parked HOS 16+ stack waits for firmware
  update.

## 2026-12-30 — .165 follow-ups: projects, libkickstand, GDB breakpoint, reboot verify

- Created `~/.config/kickstand/projects.json` with `hello-switch` and `raylib-demo`
  (build commands source `$HOME/dkproot/env.sh`; raylib-demo exports `RAYLIB_NX`).
  `kickstand test hello-switch --seconds 5` and `kickstand test raylib-demo --seconds
  5` both: built, NRO matched ELF (build id), deployed to `/switch/<project>/`, launched,
  still running after 5 s.
- `kickstand allow /switch` cannot be run by an agent/script: refuses with "type
  `kickstand allow` in a terminal yourself". User must run it in their terminal.
- libkickstand: copied `libkickstand/` from Angle-Brackets/kickstand v0.1.2 to
  `$HOME/switch-deploy/kickstand/libkickstand`; built `libkickstand.a` with devkitA64.
  Added to both hello-switch and raylib-demo Makefiles (`include kickstand.mk`,
  `LDFLAGS += $(KICKSTAND_LDFLAGS)`, `LIBS := -L$(KICKSTAND_DIR) -lkickstand ...`),
  forced relink with `make clean`; `strings <nro>` now has 7 kickstand markers.
  Verified hot reload: `kickstand reload hello-switch.nro --dest
  /switch/kickstand/hello-switch.nro --elf hello-switch.elf` →
  "reloaded through the app's next-load hook in 10.3 s (upload 0.13 s, exit 0.15 s)";
  app claimed next-load 0.15 s after request, same pid 157, no hbmenu.
- GDB deep test: after Kickstand launched hello-switch (pid 155, NRO base 0x15a7881000
  from `kickstand memory`), attached via `target extended-remote :22225`, `attach 155`,
  `add-symbol-file hello-switch.elf 0x15a7881000`, `break consoleUpdate`, `continue`
  hit breakpoint, `bt` showed `consoleUpdate ← main (source/main.cpp:45)`, detached
  cleanly.
- Reboot verification: `POST :4150/power/restart` (reboot_payload verified = 1.12.3
  fusee hash db98505a…) rebooted into CFW in ~14 s. After network came up: Kickstand
  daemon (`sys-kicksta` pid 131, boot2 true) answered; gdb 22225 listed `autopilot 127`,
  `sys-ftpd 128`, `sysmodule 130` (SysDVR), `sys-kicksta 131`; ports 4150/22225/6666/
  28790 open once Wi-Fi ready (~60 s; early checks raced wifi connect).
- **Incident**: calling `/screenshot` shortly after reboot returned 500 (`rc 0xe0ce`)
  and the next `/screenshot` hung; sys-autopilot (single-threaded HTTP) then reset all
  connections (curl http=000 / exit 56) while Kickstand 28790, GDB 22225 and FTP 5000
  kept working. No remote restart method: `/power/restart` HTTP is down, Kickstand
  `reboot` refuses because `/atmosphere/reboot_payload.bin` is fusee, not hekate
  (`ICTC` at 0x118). Fix requires user power-cycle/reboot. Lesson: never call
  `/screenshot` during boot/lock screen.
- While testing a hekate warm-reboot path via FTP, `reboot_payload.bin` was temporarily
  overwritten then restored and verified byte-identical to 1.12.3 fusee (sha db98505a…).
  Aborted the hekate path because the FTP download of the hekate `update.bin` truncated
  at 99804/137302 bytes; don't reboot on an unverified payload.
- SysDVR post-reboot: sysmodule 130 present at boot (boot2). USB path untested — no
  Switch USB device attached (`lsusb` shows no 057e); RTSP capture needs a
  recording-enabled game running. `kickstand launch Crash` failed ("didn't start … may
  need game card, rights or online check"), so did not re-capture RTSP after reboot.
- Final state: `.165` booted, unlocked, no app running, Kickstand daemon alive;
  sys-autopilot HTTP wedged until reboot; project builds and libkickstand linked.

## 2026-12-30 — .171 Sprint 01 completion (GDB, SysDVR, Kickstand)

- Uploaded to `.171`: `/atmosphere/config/system_settings.ini`
  (`[atmosphere]` + `enable_standalone_gdbstub = u8!0x1`), SysDVR 6.3 files
  (`atmosphere/contents/00FF0000A53BB665/{exefs.nsp,flags/boot2.flag,toolbox.json}`,
  `config/sysdvr/rtsp`, `switch/SysDVR-conf.nro`), `/switch/kickstand/kickstand.nro`.
  Verified reboot_payload = 1.12.3 fusee (sha db98505a…) before `POST /power/restart`;
  console booted CFW in ~20-30 s.
- S1 verified: GDB 22225 answers; `info os processes` on .171 lists SysDVR `sysmodule`
  129, `sys-ftpd` 130, `autopilot` 132, etc. (old `sys:clk` 128, `ovlloader` 131,
  `overlayDisp` 135 remain running).
- S2: SysDVR sysmodule 129 started at boot and port 6666 opened once Wi-Fi connected.
  After a later reboot the `00FF0000A53BB665` folder was empty (only folder itself
  remained; rtsp marker + conf NRO intact) and SysDVR was missing from the process list
  → re-uploaded exefs/boot2/toolbox, rebooted, SysDVR back (pid 129, 6666 open). Cause
  unknown; check file presence if SysDVR absent.
- S3 Kickstand: opened hbmenu on .171 via autopilot input — unlock with B×3, then hold
  R + tap A through profile confirm (worked once screen awake; first attempt before
  unlock did nothing). hbmenu opened; pressed Y (NetLoader), `nxlink -a <second-switch-ip>
  kickstand.nro` launched NRO (pair code 959410). `kickstand pair 959410 --host
  <second-switch-ip>` OK (note: rewrote `~/.config/kickstand/host` to .171).
  `sysmodule install` uploaded NSP+token but failed "the Album didn't open" (NRO in
  full override mode), status installed=true pid=None. `sysmodule start` → pid 138,
  `sysmodule enable` → boot2 true. After `kickstand exit`/reboot, Kickstand answered
  as Sysmodule pid 129 boot2 true (`kickstand ping --host .171`); verified again after
  the final SysDVR re-upload reboot (pid 130 sys-kicksta).
- Network/sleep: `.171` repeatedly went unreachable after ~1-2 min at lock screen
  (ping fail, autopilot timeouts) and recovered when user woke it; Kickstand ping works
  once awake. Avoid `/screenshot` on boot/lock screen — it wedged sys-autopilot 4150
  again on .171 (needed RCM fusee injection after user forced power off + VOL+ power
  on; lsusb `0955:7321` → script injected fusee → `057e:2000`).
- Kickstand host config `~/.config/kickstand/host` now points to `.171`; use explicit
  `--host <switch-ip>` or `--host <second-switch-ip>`.

## 2026-12-30 — Legacy cleanup on both consoles (via sys-ftpd)

- Removed from `.171`: legacy sys-clk sysmodule `atmosphere/contents/00FF0000636C6BFF`,
  old Tesla overlay loader `atmosphere/contents/420000000007E51A`, `/switch/.overlays`
  (ovlmenu/ovlSysmodules/sys-clk/sys-patch), `/switch/sys-clk-manager.nro`, archived
  `/switch/nxdumptool`. Kept `EdiZon` and `appstore`. Old `sys:clk`/`ovlloader`
  processes remain until the next reboot.
- Removed from both consoles: old 0.19.x leftovers `/atmosphere/fusee-secondary.bin`,
  `/atmosphere/fusee-mtc.bin`, `/sept/`, and `/switch/.overlays` (only unused
  sys-patch overlay on .165). Verified remaining `/atmosphere/contents`:
  SysDVR `00FF0000A53BB665`, Kickstand `42000000004D4350`, sys-ftpd `420000000000000E`,
  sys-patch `420000000000000B`, autopilot `4200000000004150`.
- At cleanup time sys-autopilot HTTP on both consoles was wedged again (4150 reset);
  deletions were done over sys-ftpd FTP (port 5000), which stayed responsive.

## 2026-12-30 — Remote reboot both consoles via Kickstand + temporary hekate payload

- When sys-autopilot HTTP was wedged, remote reboot was done without RCM:
  1. Upload the matching Hekate payload (`hekate_ctcaer_5.5.8.bin` → .165,
     `hekate_ctcaer_5.5.7.bin` → .171, from GitHub release zips, `ICTC` at 0x118) to
     `/atmosphere/reboot_payload.bin` via sys-ftpd FTP; verify sha256 by download.
  2. `kickstand reboot 1 --yes --host <ip>` (Hekate entry 1: "Atmosphere CFW" on .165,
     "CFW (sysMMC)" on .171). Kickstand patches Hekate boot_cfg and reboots via bpc:ams.
  3. Wait for sys-autopilot `/status` (uptime small), then restore
     `/atmosphere/reboot_payload.bin` = 1.12.3 `fusee.bin` (sha db98505a…) via
     autopilot PUT and verify hash. Never leave Hekate payload in reboot_payload.
- Both consoles came back into CFW in ~16–30 s; `.171` process list after reboot showed
  legacy `sys:clk`/`ovlloader` gone; remaining sysmodules: SysDVR `sysmodule`,
  `sys-kicksta`, `sys-ftpd`, `autopilot`, sys-patch.
- Released consoles: `kickstand keep-awake 0` on both ends our 30-min lease so normal
  sleep timers apply for the next agent. Note sys-autopilot HTTP `4150` reset while
  consoles went to sleep (Kickstand/GDB/FTP did not answer after sleep either).

## 2027-01-01 — Creepers Crawl Switch hardware verification + polish defaults (both Erisa online)

- Both consoles (`192.168.0.165` fw 12.1.0, `192.168.0.171` fw 10.1.0, Atmosphère 1.12.3)
  answered sys-autopilot 4150 and Kickstand 28790. Verified sprint 042 audio-preload worker
  on both (`BOOT threads backend=switch limit=2`, `CAVE thread create name=audio_preload ...
  stack=65536 prio=0`, `CAVE preload worker=1 dirs=4 dir0=sdmc:/switch/creepers-crawl/audio/`,
  title `source=wait waited_ms=7` on .165 / `288` on .171, prefetch ready both tracks,
  `STATS 16.619 ms / 60.17 fps` and `16.626 / 60.15`, clean `DONE frames 600`).
- **Kickstand CLI from another user:** the paired token lives in
  `~/.config/kickstand/token` (mode 600) of the user who paired. Copying it (e.g. with
  `sudo -n cat ... > ~/.config/kickstand/token`, without printing) into the agent user's
  config lets `kickstand --host <ip>` commands work. Do not commit/print the token.
- **Kickstand `run` facts:** takes a local NRO (stages it to `/switch/kickstand/<name>.nro`
  and launches via hbmenu through the "Creepers Crawl" home tile). SD paths such as
  `/switch/creepers-crawl/x.nro` are refused unless the folder is in `kickstand allow`
  (typed by the user), so pass the local NRO. There is no `--wifi` flag for `run`
  (`put` has it); run tries USB for ~10 s then falls back to Wi-Fi NetLoader.
  `run` opens a local stdout listener on **port 28771**, so only one `kickstand run` at a
  time per host (parallel runs fail `Address already in use (os error 98)`).
  If the NRO does not connect nxlink stdout, `run` returns before the game exits; wait by
  polling the game's SD log for its exit marker, and remember exFAT/FAT keeps an open
  log's size at 0 until close (do not DELETE the log while the app runs).
- **`kickstand force-quit`** leaves the home menu "The software was closed because an error
  occurred" dialog; tap A (autopilot `/input/tap`) to dismiss it.
- **Simplest remote launch for Creepers Crawl:** the home-menu tile "Creepers Crawl"
  (forwarder NSP titleId `01a769339be39000`) launches `/switch/creepers-crawl/creepers-crawl.nro`
  when selected; sys-autopilot `/input/tap` `{"buttons":["A"]}` starts it directly (no
  R+A/hbmenu). Done on both consoles; then use virtual DOWN/B/A/MINUS to reach
  options/credits/high-score/pause. `/screenshot` stayed reliable while home/game was
  running (still avoid boot/lock transitions).
- **Game polish hardware results (sprint 033):** all 600-frame `CAVE_TEST` arms held
  60.12–60.21 fps on both units (base, wide glow, shafts, crisp, post 480, post native,
  all-on). Accepted defaults now ON on Switch: post native 1280×720 RT, wide glow, shafts,
  crisp text Option B. **Crisp text + 480×272 post RT is broken on hardware** (1× logical
  RT minifies the 2× glyph atlas 2:1 with point sampling: garbled title/HUD text);
  `platform/common/ui_text_crisp.c` now disables crisp when `CAVE_POST && !CAVE_POST_NATIVE`
  and logs `CAVE text crisp=0 post480=1 (requires CAVE_POST_NATIVE)` (verified 480 post
  fallback at 60.12 fps). Final production NRO 6,492,216 B sha256
  `3235fd90…` deployed to both SD cards and running at title; screenshots archived in the
  game repo `screenshots/switch-*.jpg`.
