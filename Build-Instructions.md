# Build Instructions

> Published prereleases use the Windows x64 **`Development`** configuration (no `Shipping` build exists yet).

## Prerequisites

- **Unreal Engine 5.7.4** (`EngineAssociation: "5.7"`)
- **Visual Studio 2022** (`MSVC 14.44`, Desktop development with C++)
- **Windows SDK** (`10.0.22621.0` / `10.0.26100.0`)
- **Git + Git LFS 3.6+**

## Quick Steps

```powershell
git lfs install
git clone https://github.com/SerebryanskyKD/RatRace.git
cd RatRace
git checkout dev
git lfs pull

$env:UE_ROOT = "C:\Program Files\Epic Games\UE_5.7"
& "$env:UE_ROOT\Engine\Build\BatchFiles\Build.bat" RatRaceEditor Win64 Development -Project="$PWD\RatRace.uproject" -WaitMutex -NoHotReload
```

## Windows Packaging

```powershell
powershell -ExecutionPolicy Bypass -File .\Scripts\PackageWindowsDemo.ps1 `
    -EngineRoot "$env:UE_ROOT" -Configuration Development -OutputDir "<OutputDir>"
```

Packages all 4 required maps (`L_MainMenu`, `L_RatRace`, `L_PlagueRat`, `L_TugOfWar`) with Pak + IoStore + compression and stages `Movies/RatRaceMenuBackground.mp4` as NonUFS.

Full guide (including Automation tests, ZIP archiving, and SHA256 checksums): [`docs/BUILD.md`](https://github.com/SerebryanskyKD/RatRace/blob/dev/docs/BUILD.md).
