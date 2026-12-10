# larpinghard

Standalone AMD-focused Windows D3D12 compatibility layer written in Rust (`GPL-3.0-or-later`).

> **Disclaimer:** This repository contains source code only — **no proprietary binaries, title files, saves, or assets** are included. Users must supply their own files.

---

## Architecture Overview

The workspace is split into modular crates:

- **`apps/larp`** — CLI runner, runtime hook installation, subrender worker scaling, mod loader integration, and dynamic environment hooks.
- **`crates/larp-gpu`** — Direct3D 12 host backend: command-list recording & recycling, bindless descriptor heap mirroring, memory residency/streaming pager, mip upload pipeline, upscaler & frame-generation integration (FSR / XeSS), and DX12 root-signature / PSO management.
- **`crates/larp-shader`** — Shader IR translator and DXIL bitcode optimizer (wave-level lowering, CFG simplification, bitcast/phi folding, ray-query guards, and source-keyed shader cache).
- **`crates/larp-hle`** — Windows host-level emulation for threading, DirectStorage archive I/O, virtual memory pools, audio decoding (XMA / Opus / DSP), and input handling.
- **`crates/larp-formats`** — Binary decoders for compressed archives (`BCPack`), tiled textures (multi-threaded row-band detiling), and XMA audio streams.
- **`crates/larp-loader` / `crates/larp-pe`** — PE image mapping, import resolution, and safe detour installation.

---

## Key Features & Optimizations

### AMD GPU & D3D12 Pipeline
- **AMD Root Signatures:** Hoists per-stage user-data root constants ahead of root views (keeping hot constants in user-data SGPRs) and denies root access to unused graphics stages (`LARP_ROOT_CONSTANTS_FIRST`, `LARP_ROOT_DENY_UNUSED`).
- **Cached Bindless Spans & Lock-Free Refresh:** Caches published `heap_buffers` spans (`Arc<[(Arc<Shadow>, u64, u64)]>`), skips unchanged descriptor slots, and replaces the global `WHOLE` mutex with per-copy monotonic atomic stamps.
- **State Deduplication & Batched Barriers:** Skips redundant fixed-function/pipeline/input bindings (`LARP_OPT_STATE_DEDUP`), batches resource barriers, and uses an expanded lock-free TLS shadow cache (`LARP_OPT_SHADOW_CACHE`).
- **Mip Upload Deduplication:** Deduplicates upload buffer retirement by COM pointer and batches `slots_showing` lookups under a single registry lock.
- **Kept-Texture Auto Cap:** Automatically caps kept textures relative to adapter VRAM budget (`target / 24`, toggleable via `LARP_KEPT_AUTO_CAP=0`).
- **RDNA 2 Stability Fixes:** Avoids legacy raw-texture `COPY_SOURCE` tagging when XeSS frame generation presents, preventing 40-second `0x887A0006` GPU hangs on RX 6000 series cards.

### CPU, Threading & Memory
- **`mimalloc` Global Allocator:** Uses per-thread heaps for Rust allocations to eliminate system heap lock contention across recording and streaming threads.
- **Task-Graph Worker Wakeup (`LARP_JOIN_WAKE`):** Wakes sleeping job-pool workers when the main thread enters `TaskGraph_WaitAndReset` with queued work, eliminating 20–40 ms main-thread join stalls.
- **Parallel DirectStorage I/O:** Per-worker file handles (`ReOpenFile`) and 4-class console priority preservation (including realtime requests).
- **Pager Refusal Backoff:** Prevents the streaming thread from busy-spinning a CPU core when the stream pool budget saturates.
- **Multi-Threaded Texture Detiling:** Row-band parallel detiling for faster streamed texture uploads.
- **Optional Title-Thread `FTZ/DAZ` Mode:** Opt-in denormal float flushing (`LARP_DENORMALS=flush`).

### Shader Translator & DXIL Optimizer
- **CFG Simplification:** Dead branch pruning, block coalescing, and trampoline threading.
- **Float Bitcast Optimization:** Retypes bitcast-only float phis and folds float bitcast selects.
- **RayQuery Safety:** Clamps negative `TMin` before ordering checks and `TraceRayInline`.
- **Precision & Stability Fixes:** Proper `f16` interpolation destination/modifier handling, SSR reciprocal rounding fix, and VALU scalar destination bounds checks.

### Display, Upscaling & Audio
- **Native Swap-Chain Override (`LARP_DISPLAY_SIZE`):** Prevents oversized 4K frame-generation swap chains on 1080p/1440p displays.
- **Custom Internal Render Scale (`LARP_UPSCALER_SCALE`):** Accepts any decimal from `0.33` to `1.0` (e.g., `0.80` → `1536×864` on `1920×1080`, `0.77` → `1472×832`).
- **Clean Audio Path:** Dry pass-through when CPU FFT reverb is disabled (`LARP_DSP_CONVOLVE=0`), APU heap working-set lock (`LARP_AUDIO_LOCK=1`), and elevated XMA decoder thread priority (`LARP_XMA_PRIORITY=2`).

---

## Environment Variables

| Variable | Values | Description |
|---|---|---|
| `LARP_DISPLAY_SIZE` | `WxH` (e.g. `1920x1080`) | Caps swap-chain and frame-generation output size to monitor resolution. |
| `LARP_UPSCALER_SCALE` | `0.33`–`1.0` | Overrides internal upscaler render scale (rounded to 16-pixel grid). |
| `LARP_SUBRENDER_WORKERS` | `1`–`16` | Number of parallel command-list recording threads (e.g. `6` on 6C/12T CPUs). |
| `LARP_JOIN_WAKE` | `0` / `1` / `all` / `report` | Wakes sleeping task-graph workers during main-thread joins (`1` recommended). |
| `LARP_OPT_FENCE_WAIT` | `0` / `1` | Toggle `WaitOnAddress` fence wait detour (`0` disables if timer timeouts add stutter). |
| `LARP_DENORMALS` | `flush` (opt-in) | Enables `FTZ/DAZ` denormal flushing on title threads (off by default). |
| `LARP_AUDIO_LOCK` | `0` / `1` | Locks the APU/XMA audio heap in physical RAM to prevent paging crackles. |
| `LARP_XMA_PRIORITY` | `0`–`2` | Raises XMA audio decoder thread priority (`2` prevents starvation). |
| `LARP_DSP_CONVOLVE` | `0` / `1` | `0` switches DSP reverb to dry pass-through (eliminates CPU FFT crackle while keeping voices audible). |
| `LARP_ROOT_CONSTANTS_FIRST` | `0` / `1` | AMD root-signature optimization: hoist user-data constants first (default `1` on AMD). |
| `LARP_ROOT_DENY_UNUSED` | `0` / `1` | AMD root-signature optimization: deny unused graphics stages (default `1` on AMD). |
| `LARP_KEPT_AUTO_CAP` | `0` / `1` | Caps kept-texture memory to `target / 24` of VRAM budget (default `1`). |

---

## Building from Source

### Prerequisites
- **Windows 10/11 (x64)**
- **Rust** `1.88+` (`x86_64-pc-windows-msvc`)
- **Visual Studio 2022 C++ Build Tools** (`vcvars64.bat`)

### Compile Release Binary
From a Visual Studio `x64` Developer Command Prompt:

```cmd
cargo build --release -p larp
```

The output binary is written to `target\release\larp.exe`.

---

## AMD RDNA 2 (12 GB) Baseline Notes
- Keep AMD Adrenalin at **Default** clocks/voltages (avoid undervolting or VRAM Fast Timing; Power Limit `+15%` is safe).
- Keep **AFMF 2 OFF** in Adrenalin when using in-app XeSS 2x frame generation.
- For crisp visuals without shadow grain when using FSR at `0.80` (`1536×864`), keep `upscaler_sharpening` low (`0.1` or `off`).

---

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) for details.
