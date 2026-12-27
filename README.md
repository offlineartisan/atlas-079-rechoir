# atlas-079-rechoir

Pitch-shifting delay that harmonizes repeats against input

## Background

Built from [igorski/rechoir](https://github.com/igorski/rechoir) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-079-rechoir/releases) page:

- **Linux (`x86_64`)**: `atlas-079-rechoir-linux-x86_64.clap.tar.gz` — extract `atlas-079-rechoir.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-079-rechoir-macos-arm64.clap.tar.gz` — extract `atlas-079-rechoir.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=79 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_079_rechoir.so` to `atlas-079-rechoir.clap`.
On macOS, package `target/release/libatlas_079_rechoir.dylib` into `atlas-079-rechoir.clap/Contents/MacOS/atlas-079-rechoir`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
