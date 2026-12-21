# Performance

Measured on **packaged Windows x64 Development (DirectX 12)** builds using UE 5.7 `CsvProfile -csvGpuStats`.

**Reference Laptop:** AMD Ryzen 7 8845H · AMD Radeon 780M (`32.0.31019.2002`) · 32 GB RAM · Windows 11 Home.

> Single-system measurements without live player input. Not minimum system requirements or guaranteed FPS on other hardware.

## Optimization Summary (v6.1 → v7, On Battery, 1920×1080w, 4P)

| Mini-Game | v6.1 Avg FPS | v7 Avg FPS | v6.1 GPU | v7 GPU | v6.1 RAM | v7 RAM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Cat Paws (`L_RatRace`) | 28.2 | **60.0** | 31.2 ms | **6.2 ms** | 2024 MB | **1331 MB** |
| Plague Rat (`L_PlagueRat`) | 29.2 | **59.4** | 30.2 ms | **6.1 ms** | 2029 MB | **1372 MB** |
| Tug of War (`L_TugOfWar`) | 38.3 | **60.0** | 21.8 ms | **5.8 ms** | 2022 MB | **1128 MB** |

*(At 1280×720w uncapped on battery, v7 reached **168.9 FPS** / `1% Low 105.2 FPS`. IoStore size dropped from `268.22` to `212.81 MiB`.)*

## Cat Paws Multi-Paw Check (v7 vs v8, AC Power, 1920×1080w, 4P)

| Build | Avg FPS | 1% Low | GPU | Draw Calls | Frames >33.3 ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| v7 | 139.1 | 73.7 | 4.82 ms | 73 | 0 |
| v8 (Max Difficulty: 3 paws @ 1.0 s) | **142.0** | 75.0 | **4.80 ms** | 75 | 0 |

*(Do not compare AC-power runs directly against battery-mode runs as a version speedup.)*

Full methodology and all scenarios: [`docs/PERFORMANCE.md`](https://github.com/SerebryanskyKD/RatRace/blob/dev/docs/PERFORMANCE.md).
