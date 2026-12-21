# Local Multiplayer

**RatRace** supports **2–4 local players** sharing one screen with **no splitscreen** (`bUseSplitscreen=False`).

## Player Colors

| Slot | Color | Linear RGB |
| --- | --- | --- |
| Player 1 | Red | `(0.90, 0.05, 0.05)` |
| Player 2 | Blue | `(0.05, 0.20, 0.90)` |
| Player 3 | Green | `(0.05, 0.75, 0.10)` |
| Player 4 | Yellow | `(0.95, 0.80, 0.05)` |

## Setup & Input Routing

- Players join and toggle Ready in `L_MainMenu` before launching (start stays blocked until 2–4 players are joined and ready).
- Single-player mode (1 rat) is **not** supported.
- Direct launch of an arena map in Unreal Editor auto-fills 4 players for testing.
- `FRatRaceGamepadRouter` forwards gamepad events straight to `UGameViewportClient` so local players 2–4 work without Slate focus issues.
- **Keyboard limitation:** Full movement/jump/interact (`WASD` / `Space` / `E`) targets **Player 1** only. All 4 players can share one keyboard only in [Tug of War](Tug-of-War) (`F/G/H`, `U/I/O`, `J/K/L`, `1/2/3`).
- **Physical gamepads:** Not manually verified on hardware ([#5](https://github.com/SerebryanskyKD/RatRace/issues/5), [#20](https://github.com/SerebryanskyKD/RatRace/issues/20)).
