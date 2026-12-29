# atlas-004-neuralampmodelerplugin

**Valve capture** · Load a NAM model and shape the cabinet response.

![Atlas 004 Valve capture CLAP editor with Preamp, Sag, Presence and Cabinet controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sdatkinson/NeuralAmpModelerPlugin](https://github.com/sdatkinson/NeuralAmpModelerPlugin) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Official Neural Amp Modeler (NAM) guitar amp & pedal loader

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-004-neuralampmodelerplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-004-neuralampmodelerplugin-linux-x86_64.clap.tar.gz` — extract `atlas-004-neuralampmodelerplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-004-neuralampmodelerplugin-macos-arm64.clap.tar.gz` — extract `atlas-004-neuralampmodelerplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=4 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_004_neuralampmodelerplugin.so` to `atlas-004-neuralampmodelerplugin.clap`.
On macOS, package `target/release/libatlas_004_neuralampmodelerplugin.dylib` into `atlas-004-neuralampmodelerplugin.clap/Contents/MacOS/atlas-004-neuralampmodelerplugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
