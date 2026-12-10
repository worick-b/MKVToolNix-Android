#### `~Baby Don’t Hurt Me`

| Worick B. — MKVToolNix 57.0.0 Android |
| :--- |
| Precompiled, standalone `libmkvmerge.so` binary for Android. Built for instant, lossless Matroska (`.mkv`) remuxing via CLI without root or GUI overhead. |

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| **Offline & Standalone** | Static `libmkvmerge.so` with no Qt/GUI overhead (`--disable-qt`); runs via CLI or `ProcessBuilder` without root. |
| **Lossless & Instant** | Remuxes streams into `.mkv` containers without re-encoding, preserving 100% of the original quality. |
| **Disclaimer** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License |
| :--- | :--- |
| **`libmkvmerge.so`** | **GNU GPLv2**, following upstream [MKVToolNix](https://mkvtoolnix.download). |
| **Static Libraries** | **BSD-3-Clause** (`libogg`, `libvorbis`, `pcre2`), **MIT** (`fmt`, `pugixml`, `nlohmann-json`), and **Boost 1.0**. |
