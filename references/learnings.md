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
  `source /home/switchdev/dkproot/env.sh` (for `cavedev`, `$HOME` is `/home/cavedev`, so
  the absolute `/home/switchdev/dkproot/env.sh` path matters), devkitA64 GCC 15.2.0,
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
