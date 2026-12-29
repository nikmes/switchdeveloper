# Switch SDK setup reference

Last updated: 2026-12-29

## Decision

- Official **NintendoSDK**: portal-gated, NDA, C/C++, Switch 2 access closed as of Dec
  2026; register at <https://developer.nintendo.com/>.
- Local/homebrew C/C++: **devkitPro devkitA64 + libnx** (open, maintained).

## Standard install on a normal Linux host (not this box)

Requires root and unblocked access to `apt.devkitpro.org` / `pkg.devkitpro.org`:

```sh
curl -O https://apt.devkitpro.org/install-devkitpro-pacman
chmod +x install-devkitpro-pacman
sudo ./install-devkitpro-pacman
sudo dkp-pacman -Syu switch-dev
```

Docker alternative: `docker run --rm -it -v "$PWD":/work -w /work devkitpro/devkita64`.

## This host: what works

- No sudo; devkitPro/switchbrew domains Cloudflare 403; docker socket root-only;
  GitHub reachable. Workaround: pulled `devkitpro/devkita64:latest` layers via Docker
  Hub registry API and extracted `opt/devkitpro` to `$HOME/dkproot`.
- Toolchain path: `$HOME/dkproot/opt/devkitpro` (~1.2 GB).
- Activate:
  ```sh
  source $HOME/dkproot/env.sh
  ```
  Sets `DEVKITPRO`, `DEVKITARM`, `PORTLIBS`, `PATH`. Do **not** source
  `$DEVKITPRO/switchvars.sh`/`devkita64.sh` (they hardcode `/opt/devkitpro`).
- Image contents (dated 2026-02-19): devkitA64 GCC 15.2.0, binutils 2.45.1, newlib
  4.6.0.20260123, libnx 4.12.0, switch-cmake 1.5.2, switch-examples 20260201; tools
  `elf2nro`, `elf2nso`, `elf2kip`, `nacptool`, `npdmtool`, `nxlink`, `uam`,
  `build_pfs0`, `build_romfs`, `hactool`; portlibs include SDL2, ffmpeg, curl, glm,
  deko3d, freetype, libEGL/libGLESv2/libglapi/libdrm_nouveau.
- Host Docker layers were deleted after extraction.

## Building and running projects

- Templates: `$DEVKITPRO/examples/switch/templates/application` (C/C++).
  `make -j$(nproc)` → `.nro`. C++ template uses `-fno-rtti -fno-exceptions`.
- If a Makefile declares `ROMFS := romfs` with no `romfs/` directory, clear it
  (`ROMFS :=`) or create the directory, else the NRO link step fails.
- Optional APP_TITLE/APP_AUTHOR/APP_VERSION lines can be added under `TARGET` in the
  Makefile (used for NACP).
- Deploy: `curl -T app.nro "http://<switch-ip>:4150/files?path=/switch/<dir>/<app>.nro"`
  then launch from hbmenu (hold R + A on a game). Verify with `/screenshot`.
- Alternative: `nxlink -a <ip> [-s] app.nro` with hbmenu NetLoader on (press Y in
  hbmenu). Never scan port 28280.

### raylib-nx (Switch raylib port)

- Repo: <https://github.com/luizpestana/raylib-nx> (v6.2, Oct 2026; 121★). Not part of
  devkitPro packages; build from source.
- Local checkout: `$HOME/switch-homebrew/raylib-nx`.
- Build library:
  ```sh
  source $HOME/dkproot/env.sh
  cd $HOME/switch-homebrew/raylib-nx/src
  make PLATFORM=PLATFORM_NX -j8        # -> src/libraylib.a
  ```
- Project template: `raylib-nx/projects/switch-nx` (copy Makefile/icon; source in
  `source/`; needs `export RAYLIB_NX=$HOME/switch-homebrew/raylib-nx`).
  Link libs in Makefile: `-lraylib -lEGL -lGLESv2 -lglapi -ldrm_nouveau -lnx -lm`;
  include paths `-I$(RAYLIB_NX)/src -I$(RAYLIB_NX)/src/switch-nx`; lib dirs
  `-L$(RAYLIB_NX)/src`.
- Demo source: `$HOME/switch-homebrew/raylib-demo/`; built and verified on
  hardware (renders 1280x720 on fw 12.1.0 / Atmosphère 1.12.3).
- Notes: raylib-nx platform source is `src/platforms/rcore_nx.c` (OpenGL ES 2 via EGL,
  Switch controller mapping, `WindowShouldClose` ends with applet loop). Template's
  `romfs/` assets are loaded with `romfs:/...`; if no assets, clear `ROMFS :=`.

## Verified builds on this host

- Template C and a C++ STL/exceptions test → valid `.nro` (AArch64 PIE).
- `hello-switch` C++ console app → deployed on both consoles.
- `raylib-demo` raylib-nx app → deployed on both consoles, confirmed running on .165.

## Repos / references

- libnx: <https://github.com/switchbrew/libnx> (v4.12.0)
- switch-examples: <https://github.com/switchbrew/switch-examples> (v20260201)
- switch-tools: <https://github.com/switchbrew/switch-tools>
- raylib-nx: <https://github.com/luizpestana/raylib-nx> (wiki: Working on Switch)
- devkitPro package metadata: <https://github.com/devkitPro/pacman-packages>
- Official portal: <https://developer.nintendo.com/>
