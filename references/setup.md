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
- Toolchain path: `/home/switchdev/dkproot/opt/devkitpro` (~1.2 GB); `cavedev` has ACL
  access. (`$HOME` for `cavedev` is `/home/cavedev`, so use the absolute path below.)
- Activate:
  ```sh
  source /home/switchdev/dkproot/env.sh
  ```
  Sets `DEVKITPRO`, `DEVKITARM`, `PORTLIBS`, `PATH`. Do **not** source
  `$DEVKITPRO/switchvars.sh`/`devkita64.sh` (they hardcode `/opt/devkitpro`).
  Note `PORTLIBS` is exported as `.../opt/devkitpro/portlibs`, not `.../portlibs/switch`;
  the Switch portlibs live under `$(DEVKITPRO)/portlibs/switch/{include,lib}` and devkitPro's
  `switch_rules` rewrites `PORTLIBS` to that subdir. A self-contained Makefile that does not
  include `switch_rules` must use the `/switch` paths explicitly.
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
- The template's directory auto-glob uses **basenames** (`CFILES := $(notdir $(wildcard
  ...))` + shared `VPATH`): two `foo.c` files in different source dirs collide. For
  multi-directory projects use an explicit source list and path-preserving object paths
  (`build/%.o: %.c`, `mkdir -p $(dir $@)`), or include `switch_rules` only for the
  `%.nacp`/`%.nro` rules while keeping explicit objects.
- Link with the C++ driver (`aarch64-none-elf-g++`) when pulling EGL/GLESv2/glapi/
  drm_nouveau: those portlib archives reference C++ runtime symbols (`operator new/delete`,
  `std::__throw_*`) and fail to link with `aarch64-none-elf-gcc`.
- Packaging without the template's `switch_rules`:
  `nacptool --create "Title" "Author" "1.0.0" app.nacp` then
  `elf2nro app.elf app.nro --nacp=app.nacp`. No `.jpg` icon in the tree → use the
  default/no-icon path. A full C game NRO is ~6.6 MB; `make` warnings and ELF sizes can be
  checked with `aarch64-none-elf-size`.
- Deploy: `curl -T app.nro "http://<switch-ip>:4150/files?path=/switch/<dir>/<app>.nro"`
  then launch from hbmenu (hold R + A on a game). Verify with `/screenshot`.
- Alternative: `nxlink -a <ip> [-s] app.nro` with hbmenu NetLoader on (press Y in
  hbmenu). Never scan port 28280.

### raylib-nx (Switch raylib port)

- Repo: <https://github.com/luizpestana/raylib-nx> (upstream v6.2, Oct 2026; 121★). Not
  part of devkitPro packages; build from source.
- Local checkout: `/home/switchdev/switch-homebrew/raylib-nx`, header reports
  `RAYLIB_VERSION "6.5-dev"`; prebuilt `src/libraylib.a` sha256
  `9d1a42860cb7668388e928476a8407beb2bfd455772346a162ad26e7a24aab28`.
- Build library:
  ```sh
  source /home/switchdev/dkproot/env.sh
  cd /home/switchdev/switch-homebrew/raylib-nx/src
  make PLATFORM=PLATFORM_NX -j8        # -> src/libraylib.a
  ```
- Project template: `raylib-nx/projects/switch-nx` (copy Makefile/icon; source in
  `source/`; needs `export RAYLIB_NX=/home/switchdev/switch-homebrew/raylib-nx`).
  Link libs in Makefile: `-lraylib -lEGL -lGLESv2 -lglapi -ldrm_nouveau -lnx -lm`;
  include paths `-I$(RAYLIB_NX)/src -I$(RAYLIB_NX)/src/switch-nx`;
  lib dirs `-L$(RAYLIB_NX)/src` plus `-L$(DEVKITPRO)/portlibs/switch/lib` and
  `-L$(DEVKITPRO)/libnx/lib` (and matching `/include` dirs). Link with
  `aarch64-none-elf-g++`.
- Demo source: `/home/switchdev/switch-homebrew/raylib-demo/`; built and verified on
  hardware (renders 1280x720 on fw 12.1.0 / Atmosphère 1.12.3).
- Verified feature set (full 2D game port, 2026-12-29): 2D batch/shapes/text,
  RenderTexture2D + `BLEND_ADDITIVE`/`BLEND_MULTIPLIED` (2D lightmap), XM music via
  `LoadMusicStreamFromMemory` and WAV/synth sounds on audren at 48 kHz stereo, vsync via
  `SetWindowState(FLAG_VSYNC_HINT)` (60.0 fps), gamepad positional mapping, `sdmc:` stdio.
- **Presentation:** `InitWindow(w,h)` sets the nwindow/EGL buffer to `w×h`; the Switch
  compositor scales that buffer to 1280×720. Requesting 1280×720 avoids the non-integer
  1.333× upscale of a 960×544 buffer. For full-screen crisp pixel art use logical scale
  8/3 (visible 480×270, 1 logical px cropped top/bottom); if you render a smaller centered
  viewport, apply the lightmap/vignette across the whole screen or the margins show as a
  bright border around a dark box.
- Notes: raylib-nx platform source is `src/platforms/rcore_nx.c` (OpenGL ES 2 via EGL,
  Switch controller mapping, `WindowShouldClose` ends with `appletMainLoop`,
  `PollInputEvents` runs in `EndDrawing`). Template's `romfs/` assets are loaded with
  `romfs:/...`; if no assets, clear `ROMFS :=`. Render-target textures are bottom-up;
  composite with a negative-height source rect and re-apply your 2D camera after
  `EndTextureMode()`.
- Logging: hbmenu-launched apps have no stdout capture. Use `nxlink -s` or install
  `SetTraceLogCallback` writing an SD file (`sdmc:/...`) behind a compile-time flag;
  raylib log levels are `LOG_ALL=0, TRACE=1, DEBUG=2, INFO=3, WARNING=4, ERROR=5,
  FATAL=6`. FAT file size metadata updates on close, so logs may read as 0 while the app
  is still running.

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
