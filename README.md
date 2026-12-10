#### `~Baby Don’t Hurt Me`

## Features

| Feature | Details |
| :--- | :--- |
| **Offline & Ready** | Static lib (`libmkvmerge.so`) and no Qt/GUI overhead (`--disable-qt`)<br>Runs directly via CLI / `ProcessBuilder` on Android without root |
| **Fast Matroska (MKV)** | Remux file into `.mkv` container without re-encoding |
| **No Quality Loss** | Simply repackages the original streams without converting or re-rendering, making the process instantaneous |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## License

| Component | License Details |
| :--- | :--- |
| **MKVMerge Binary (`libmkvmerge.so`)** | Licensed under the **GNU General Public License v2.0 (GPLv2)**, following the upstream [MKVToolNix](https://mkvtoolnix.download) license. |
| **Bundled Static Libraries** | Includes open-source components under permissive licenses (`BSD-3-Clause` for `libogg`, `libvorbis`, and `pcre2`; `MIT` for `fmt`, `pugixml`, and `nlohmann-json`; `Boost Software License 1.0`). |
