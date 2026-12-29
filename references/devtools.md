# Switch homebrew devtools (installed + reference)

Last updated: 2026-12-29. Both consoles (.165 fw 12.1.0 / .171 fw 10.1.0) run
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
  the first R+A opens the user-confirm screen and a **second R+A** confirms the user and
  opens hbmenu. Navigate to the NRO and press A. If `override_config.ini` is missing or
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

## Installed tools / applets (SD `/switch/`)

| Tool | Path | Version / notes |
|---|---|---|
| sys-ftpd | sysmodule `420000000000000E` | 1.0.5 **rebuilt** from source (address_space_type 1, force_debug false, `inputPoller(void*)` for libnx 4.12). Port 5000, user/pass `<user>/<password>`, config `/config/sys-ftpd/config.ini`; log only if `/config/sys-ftpd/logs/ftpd_log_enabled` exists. Verified on both consoles. |
| haze ("USB File Transfer") | `/switch/haze.nro` | Atmosphère bundled applet; MTP over USB; exits with PLUS. USB path not exercised from this host (no USB write perms/root). |
| DBI 912 | `/switch/DBI/DBI.nro` + `dbi.config` | `rashevskyv/dbi` latest (`912ru`, Sep 2026). Russian-only UI upstream (issue #370). MTP responder (X), FTP 5000/6000, USB/network installs, file manager. PC backend staged `switch-deploy/dbi/dbibackend.tar.xz`. |
| Goldleaf 1.2.1 | `/switch/Goldleaf/Goldleaf.nro` | `XorTroll/Goldleaf`, Sep 2026; logs/settings in `/switch/Goldleaf/`; Quark.jar staged `switch-deploy/goldleaf/Quark.jar` (java 9+). |
| Tinfoil 23.0 R6 | `/switch/tinfoil/tinfoil.nro` (+ db/licenses/socket.json) | Latest (`tinfoil.io/release.json` 23.0 R6); tinfoil.io downloads need browser UA+Referer. Applet NRO; needs title override/high memory. Old 2021 NSP home icon (`050000BADDAD0000`) removed because no sigpatches under 1.12.3 → "corrupted data". Backups `$HOME/switch-deploy/tinfoil/`. |
| aio-switch-updater | `/switch/aio-switch-updater/` | present on .165 (2021 build) and .171; not updated. |
| daybreak / reboot_to_payload | `/switch/*.nro` | 1.12.3 versions on both consoles. |
| sys-clk-era sysmodules | `.171` contents only | 00FF0000636C6BFF, 0100000000001013, 054E4F4558454000, 420000000007E51A left intact after update. |

Alternatives (not installed): `mtheall/ftpd` (standalone FTP app), `nxmtp` (old MTP
sysmodule), `sys-hidplus` (network input; archived), `hb-appstore` (homebrew store),
`SysDVR` (USB/network video), `NX-Shell` (file manager), Atmosphère standalone GDB stub
(enable `enable_standalone_gdbstub` in `system_settings.ini`, TCP 22225).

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
