# Getting Started

This guide helps you download and launch the latest **RatRace** Windows preview without installing Unreal Engine.

## Latest Download

- **Release:** [RatRace v0.1.0-alpha.3 — Gameplay & Balance Update](https://github.com/SerebryanskyKD/RatRace/releases/tag/v0.1.0-alpha.3)
- **Archive:** [`RatRace-v0.1.0-alpha.3-Windows-x64.zip`](https://github.com/SerebryanskyKD/RatRace/releases/download/v0.1.0-alpha.3/RatRace-v0.1.0-alpha.3-Windows-x64.zip)
- **Size:** `416,619,088` bytes (`397.32 MiB`)
- **SHA256:** `fa2093b3239921bde499e5ee91c6f4ae291cbd2d9cfafe679e9863852a2d56d5`
- **Build Configuration:** Windows x64 `Development` (not `Shipping`)

## Installation Steps

1. Download `RatRace-v0.1.0-alpha.3-Windows-x64.zip`.
2. *(Optional)* Verify the SHA256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\RatRace-v0.1.0-alpha.3-Windows-x64.zip -Algorithm SHA256
   ```
3. Extract the **entire** archive preserving its folder structure.
4. Run `RatRace.exe`.

## Starting Your First Match

1. From the main menu (`L_MainMenu`), open the mini-game selection / lobby screen.
2. Join **2–4 players** (`J` on keyboard, `Join Player` button, or gamepad).
3. Choose a specific mini-game card (**Cat Paws**, **Plague Rat**, or **Tug of War**) **or** toggle **Random Match (`M`)**.
4. Mark all joined players **Ready** (`1`–`4` / `R` / `Ready` button).
5. Click **Start Match**.

For controls, see [Controls](Controls). For building from source, see [Build Instructions](Build-Instructions).
