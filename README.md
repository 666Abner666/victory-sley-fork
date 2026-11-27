# victory-sley-fork

A fork of [DoubleGhosty/cool_fox](https://github.com/DoubleGhosty/cool_fox) (itself a continuation of
codec-d/cool_fox, avatarmanz/VIctory-7900XTX, fxceless/victory-fork and
[Marvisak/VIctory](https://github.com/Marvisak/VIctory)), tuned and tested on one PC: Windows 11,
Intel i7-13700KF, 32 GB RAM, NVIDIA RTX 4070 Ti 12 GB, Series S profile.

**No game files, code, assets, saves or caches are in this repository.** You need your own copy of
the title. Not affiliated with or endorsed by its developer or publisher. GPL-3.0-or-later, as VIctory.

## What this fork adds

- **AMD's PC FidelityFX upscaler in place of the console's.** The title's FSR calls are served by the
  signed `amd_fidelityfx_upscaler_dx12.dll` from AMD's FidelityFX SDK (FSR 3.1), not by the emulated
  console library (about 140 ms a frame here). Point `VICTORY_FIDELITYFX_DIR` at the folder that holds
  the DLL (it is not in this repository; take it from AMD's SDK release). `VICTORY_FFX_SHARPNESS=0..1`
  sets RCAS sharpening (the title asks for none).
- **Full screen** by F11 or Alt+Enter (frameless, the swap chain stretched; from TaynanGT/Vice-Tay),
  and `VICTORY_FULLSCREEN=1`. DXGI's own Alt+Enter, which froze the picture, is off.
- **`VICTORY_AMBIENT_FILE=<file>`**: the indirect light stand-in's setting (`constant:1.2`, `1`, `off`...)
  is read from the file's first line twice a second, to tune it in a running game (Belobug's idea).
- `VICTORY_DYNAMIC_SLOTS` is honoured on host heaps capped at 1,000,000 views (NVIDIA).
- Card copies of title buffers are asked by a list of the touched ones (`VICTORY_CARD_TOUCHED_LIST=0`:
  as before). No frame-rate change was measured from it.

## Settings that mattered on the RTX 4070 Ti

Measured in the same cutscene of 5,000-6,000 draws a frame, Series S, 1280x720 upscaled to 1920x1080:

| Setting | Effect here |
|---|---|
| `VICTORY_CARD_BUFFERS_MIN_KB=64` with `VICTORY_CARD_BUFFERS_MB=2048` | 13.7-14.5 fps to 20.1-20.4 fps in alternating runs: the default cap of 512 MB on a 12 GB card left about 180 MB a frame to be snapshotted and compared on the CPU |
| `VICTORY_TEXTURE_NO_WAIT=0` | no more pixelated, noisy skin |
| `VICTORY_AMBIENT=constant:1.2` | shaded sides less black (ray tracing does not run) |
| `VICTORY_SKIP_PIPELINES=5dc3b25986622949,6f225b641c5b0708` | the water's two tiled volumetrics run by half tiles in the approximate wave32 form and drew flickering squares on the water; left out |
| `VICTORY_WAVE_LOCAL=idiom` | do not: it refuses 47 programs (cascade shadows, the irradiance cache) |
| NVIDIA Smooth Motion (driver frame generation; needs hardware-accelerated GPU scheduling) | 19 rendered fps shown as 38 |

Known here: about 17-24 fps in the open world, 30 in light scenes; 29-31 GB of RAM in heavy scenes
(tight on a 32 GB PC); `CS_DefragHeap_ComputeRelocations` (02384a60fda6f2d0) panics the translator
(`bitcode.rs`, "use of a void value") and is dropped; ten seconds of 1-7 fps on entering a new area.

Everything below is DoubleGhosty/cool_fox's own README.

---
# cool_fox

[![CI](https://github.com/DoubleGhosty/cool_fox/actions/workflows/ci.yml/badge.svg)](https://github.com/DoubleGhosty/cool_fox/actions/workflows/ci.yml)

Experimental compatibility layer and shader translation runtime for running Xbox Series (Scarlett / GDK) x64 executables natively on Windows D3D12 (AMD Radeon and NVIDIA GeForce).

> **Legal notice:** This repository contains no copyrighted game code, keys, assets, or executables. It does not provide or link to any third-party software, and does not instruct or encourage bypassing console protections. Use only with software you are legally entitled to run. All original code here is licensed under **GPL-3.0-or-later** (see [LICENSE](LICENSE) and [docs/asset-policy.md](docs/asset-policy.md)).

---

## Key Features & Recent Improvements

- **Pareto Memory Residency & 32 GB RAM Support:** Adaptive GPU memory residency limits, preventing WDDM paging exhaustion (`0x8007000E`) on 16–32 GB systems.
- **Pipeline & Descriptor Stability:**
  - `VICTORY_PIPELINE_WAIT_MS=0` & `VICTORY_LIBRARY_STORE_LATER=1` in launchers to eliminate 500 ms frame stalls and 200 ms+ pipeline-library save hitches.
  - Panic-safe pipeline worker queue (`Pending::make_with`) so a failed translation never hangs waiting threads.
  - `submit_split` dynamic descriptor slot release (`list::tables_done`) and `alias_of` reference pinning (`Held` guard) to prevent slot exhaustion and use-after-free during async texture aliasing.
  - DirectStorage staging buffer cleanup and idle list/upload trimming (`VICTORY_LIST_IDLE_TRIM_S`).
- **Shader & Ray Tracing Fixes:**
  - Shader LOD slot fix (leaves unused LOD slots undefined in array texture coordinate queries to pass DXIL validation).
  - Wave32 cascade lowering, scoped submerged shader lowering, and dynamic view address buffer indexing (`SLOT_VIEW_ADDRESSES`) for ray-tracing BVH descriptors.
  - Voxel visibility wave64 mask provenance recovery and blendshape pre-dispatch initialization.
- **NVIDIA & Video Synchronization:** Synchronous flush for decoded video frame copies (`VICTORY_THIN=0`, `VICTORY_JOIN_PARTS=0` by default in launchers for NVIDIA compatibility) and constant ambient lighting (`VICTORY_AMBIENT=constant:0.8`).
- **Wine / Proton & DXIL Robustness:** Code-generated root signatures for `vkd3d-shader`, single-latch DXIL loop CFG normalization, and 256 MiB pipeline worker stack.
- **Custom Resolution, Scaling & Framerate:**
  - `VICTORY_OUTPUT=1920x1080` (or `2560x1440`) and `VICTORY_RENDER_SCALE=0.667..1.0`.
  - `VICTORY_FRAME_INTERVAL_MS=16.667` (60 FPS) or `8.333` (120 FPS) while keeping simulation timing at 1.00x.
- **Optional Renderer Ports (Opt-in):** `VICTORY_PORT_CONSTANTS=1` and `VICTORY_PORT_CBV=1` (off by default in launchers for stability on 8 GB NVIDIA GPUs).

---

## How to Run

### Requirements
- Windows 10/11 x64
- CPU with AVX2 support
- Direct3D 12 GPU with Shader Model 6.6 and Mesh Shaders
- Rust toolchain (see `rust-toolchain.toml`) and MSVC C++ Build Tools (with Windows SDK)

### Build from Source

```powershell
git clone https://github.com/DoubleGhosty/cool_fox.git
cd cool_fox
cargo build --release --locked -p victory
```

### Launch

```powershell
$env:VICTORY_GAME_DIR = 'D:\path\to\your\title'
.\Play-VIctory.cmd
```

For 4 GB VRAM GPUs or low-memory systems:

```powershell
.\Play-VIctory-4GB.cmd
```

*(Note: `Play-VIctory-4GB.cmd` caps card buffers to `VICTORY_CARD_BUFFERS_MB=256` and targets `--console series-s`; on 8 GB+ GPUs, use `Play-VIctory.cmd` instead. On 16 GB RAM machines, ensure an adequate Windows pagefile is configured to avoid commit exhaustion.)*

### Diagnostics & Pre-warming

```powershell
copy victory.example.toml victory.toml      # set your local paths outside this repo
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path_to_executable>
```

`scripts\play.ps1 -Safe` disables newer experimental paths; `-RayTracing` enables ray-traced indirect lighting.

To pre-translate shaders or pre-warm cached pipelines ahead of time:

```powershell
target\diag\victory.exe shaders <archive_paths>
target\diag\victory.exe warm --used
```

Commands, debugging switches, and technical notes are documented in [docs/README-fxceless.md](docs/README-fxceless.md) and [docs/findings.md](docs/findings.md). Every `VICTORY_...` environment variable is also documented where it is read in the source.

---

## Architecture Highlights

- **Recorded Command Lists (`VICTORY_THIN`):** List calls are recorded on the title's threads and translated across worker threads.
- **Parallel Submission Prep (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`):** Frame preparation, AVX2 comparisons, descriptor records, and landings are parallelized and joined in submission order.
- **Write-Guard Relay (`VICTORY_RELAY`, `VICTORY_LAND`):** GPU-written buffers are read back by changed dwords on a dedicated relay thread.
- **On-Card Buffer Fills (`VICTORY_CARD_STEPS`):** Buffer fills depending on card-resident bytes execute on the GPU instead of stalling the CPU.
- **Dedicated Texture Copy Queue & Read-Back:** Textures upload on a dedicated copy queue; GPU-written textures read by the CPU are copied back cleanly.
- **Frame Record & Replay:** Per-pass timing and shader variant comparison via `VICTORY_RECORD` ([docs/replay.md](docs/replay.md)).

---

## Credits & Upstream

This repository builds on the work of many contributors across the VIctory ecosystem, preserving commit history and attribution:

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors: loader, HLE services, D3D12 backend, and shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: base fork and upstream pull requests.
- **codec-d / CGBJ**: `cool_fox` runtime and pareto residency architecture.
- **[avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX)**: multi-threaded command list recording, framerate unlocking, and renderer ports.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes, cube gradients, sparse textures, and Wave64/DXIL passes.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**: ambient lighting, pipeline workers, and integer target blend protections.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**, **[myokex/victory-amd](https://github.com/myokex/victory-amd)**, **Geckomacabre**, and **cxy0072019-sketch**.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was studied as reference; no XCL code is included.

---

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) and [docs/asset-policy.md](docs/asset-policy.md).
