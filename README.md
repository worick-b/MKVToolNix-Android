### `~Baby Don’t Hurt Me`

## Features
- **Static, Offline & Ready-to-Package:**
  * Compiled with static dependencies (`libc++_static`, `libogg`, `libvorbis`, `fmt`, `pugixml`, `pcre2`) and no Qt/GUI overhead (`--disable-qt`)
  * Packaged as a standalone PIE executable (`libmkvmerge.so`) for `arm64-v8a` and `armeabi-v7a` (API 28+)
  * Runs directly via CLI / `ProcessBuilder` on Android without requiring root access
- **Fast Matroska (MKV) Muxing & Track Management:**
  * Remux video, audio, subtitles, chapters, and attachments into `.mkv` containers
  * Split, append, and inspect media tracks without re-encoding
- **No Quality Loss:**
  * Simply repackages the original streams without converting or re-rendering, making the process instantaneous
- **It's:** `A personal project, don't expect a dev master blaster (12" Version)`.
---

## License
- **MKVMerge Binary (`libmkvmerge.so`):** Licensed under the **GNU General Public License v2.0 (GPLv2)**, following the upstream [MKVToolNix](https://mkvtoolnix.download) license.
- **Bundled Static Libraries:** Includes open-source components under permissive licenses (`BSD-3-Clause` for `libogg`, `libvorbis`, and `pcre2`; `MIT` for `fmt`, `pugixml`, and `nlohmann-json`; `Boost Software License 1.0`).
