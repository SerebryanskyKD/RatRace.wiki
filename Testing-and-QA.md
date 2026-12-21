# Testing and QA

Latest verified build: **Windows x64 Development `v8` (`v0.1.0-alpha.3`)**, December 21, 2026.

## Summary Results

| Suite | Result | Notes |
| --- | --- | --- |
| **UE Automation (`RatRace.*`)** | **55/55 passed** | 21 clean, 34 with known test-harness / negative-path warnings, 0 failed |
| **Manual Acceptance (Windows v8)** | **37/37 passed** | Plague Rat 8/8 · Cat Paws 10/10 · Tug of War 5/5 · Tail Grab 7/7 · Regressions 7/7 |
| **Packaged DX12 Smoke Tests** | **4/4 passed** | `L_MainMenu`, `L_RatRace`, `L_PlagueRat`, `L_TugOfWar` (`ExitCode=0`) |
| **Physical Gamepads** | **Not verified** | Tracked in [#5](https://github.com/SerebryanskyKD/RatRace/issues/5) and [#20](https://github.com/SerebryanskyKD/RatRace/issues/20) |

## Reproducing Automation Tests

See [`docs/TESTING.md`](https://github.com/SerebryanskyKD/RatRace/blob/dev/docs/TESTING.md) for the full test catalog, historical v5–v8 acceptance breakdown, and the portable `UnrealEditor-Cmd.exe` command.
