# Render Engine Overhaul (REO)

A native SKSE64 plugin for *The Elder Scrolls V: Skyrim* that modernizes rendering presentation, reduces input latency, trims redundant GPU work, and improves CPU scheduling on modern processors.

## Features

- **Modern Swapchain & Lower Latency** — Upgrades Skyrim to the DXGI flip presentation model with optional tearing support and frame pacing via NVIDIA Reflex, AMD Anti-Lag 2, or a waitable swapchain. Automatically caps framerate slightly below your monitor's refresh rate when using Reflex for smooth G-Sync performance.
- **Smoother Frame Presentation** — Reduces V-Sync stutter on late frames and lets you force unlocked presentation if preferred.
- **Reduced Redundant GPU Work** — Skips unchanged constant buffer uploads, caches sampler bindings, cuts unnecessary micro-draws during shadow passes, and throttles precipitation occlusion map updates.
- **Sharper Texture Filtering** — Enables 16x anisotropic filtering with a configurable MIP LOD bias.
- **Better CPU Utilization** — Reduces spin-wait overhead on GPU queries and automatically pins Skyrim to performance cores on hybrid Intel CPUs or the V-Cache CCD on AMD X3D CPUs (with an option to set a custom mask).
- **Startup Diagnostics & Logging** — Records hardware info and periodic performance counters to `RenderEngineOverhaul.log` in your SKSE logs folder.

## Requirements

- *The Elder Scrolls V: Skyrim* (SE, AE, GOG, or VR)
- [SKSE64](https://skse.silverlock.org/)
- [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
- Windows with a DirectX 11 GPU

## Installation

1. Download the release archive.
2. Install with Mod Organizer 2 or Vortex, or extract into your Skyrim `Data` folder:
   ```text
   Data/SKSE/Plugins/RenderEngineOverhaul.dll
   Data/SKSE/Plugins/RenderEngineOverhaul.ini
   ```
3. Launch Skyrim through SKSE64.

## Configuration

Settings live in `Data\SKSE\Plugins\RenderEngineOverhaul.ini` under `[Settings]`:

| Setting | Default | Description |
| --- | --- | --- |
| `ForceSyncIntervalZero` | `0` | Set to `1` to force unlocked presentation (`SyncInterval = 0`). |
| `EnableTearing` | `0` | Set to `1` to allow tearing in windowed/borderless mode when supported. |
| `FramerateLimit` | `0` | FPS cap for NVIDIA Reflex only (`0` auto-detects refresh rate for G-Sync headroom). Ignored by Anti-Lag 2 and Waitable Swapchain. |
| `CustomAffinityMask` | `Auto` | `Auto` detects Intel P-cores / AMD X3D CCDs, or set a custom hex/decimal mask. |
| `MipLODBias` | `-0.5` | Texture sharpness bias (clamped between `-1.0` and `0.5`). |
| `PrecipitationOcclusionMapSize` | `1024` | Resolution used to match the precipitation occlusion map. |
| `PrecipitationOcclusionMapFormat` | `0` | Optional format filter for the precipitation occlusion map (`0` = any). |
| `PrecipitationOcclusionThrottleFrames` | `4` | Update the precipitation occlusion map every `N` frames. |
| `LatencyPacingMode` | `0` | `0` = Auto, `1` = Reflex, `2` = Anti-Lag 2, `3` = Waitable Swapchain, `4` = Off. |

## License

Copyright © 2026 Andreas Salomonsson. All rights reserved.  
This project is closed-source and not open for redistribution or modification. See [LICENSE.md](LICENSE.md) for full terms.

## Acknowledgments

Built with [SKSE64](https://skse.silverlock.org/), [Address Library](https://www.nexusmods.com/skyrimspecialedition/mods/32444), [CommonLibSSE-NG](https://github.com/CharmedBaryon/CommonLibSSE-NG), [MinHook](https://github.com/TsudaKageyu/minhook), [xxHash](https://github.com/Cyan4973/xxHash), [spdlog](https://github.com/gabime/spdlog), [{fmt}](https://github.com/fmtlib/fmt), NVIDIA NVAPI, and AMD Anti-Lag 2.
