# larpinghard

Standalone AMD-focused Windows D3D12 Xbox Series compatibility layer (GPL-3.0-or-later).

**This repository contains no title files, binaries, saves, or assets.** You must supply your own files.

## Key Features
- Native Windows D3D12 translation layer tuned for AMD RDNA 2 / 3 / 4 GPUs.
- DirectStorage parallel archive reading and realtime priority queue support.
- `mimalloc` per-thread global allocator, lock-free descriptor/pipeline fast paths, and multi-threaded texture detiling.
- AMD root-signature optimization (hoisted user-data root constants + denied unused stages) and DXIL shader optimizations (CFG simplification, float bitcast folding, ray-query `TMin` clamping).
- Title-thread `FTZ/DAZ` denormal flushing and task-graph worker wakeup (`LARP_JOIN_WAKE=1`).
- Native 1080p swap-chain scaling (`LARP_DISPLAY_SIZE`) and custom upscaler scale (`LARP_UPSCALER_SCALE`).
- Audio dry pass-through (`LARP_DSP_CONVOLVE=0`), APU heap working-set lock (`LARP_AUDIO_LOCK=1`), and XMA thread priority (`LARP_XMA_PRIORITY=2`).

## Building from Source
Requires Rust (1.88+) and Visual Studio 2022 C++ Build Tools (`x64`):

```cmd
cargo build --release -p larp
```

The compiled binary is written to `target\release\larp.exe`.
