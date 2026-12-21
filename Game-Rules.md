# Game Rules

**RatRace** matches pit **2–4 local players** against each other across short survival mini-games on a shared screen.

## Match Flow

1. **Lobby:** Join 2–4 players, toggle Ready, pick one mini-game or [Random Match](Random-Match).
2. **Countdown (`3 s`):** Displays title, compact rules, and controls hint while movement is locked.
3. **Playing:** Active mini-game runs until timeout or early completion (`≤ 1` survivor).
4. **Round Results (`3 s`):** Awards **`+1` point** to eligible survivors and updates totals.
5. **Match Results:** After `3` rounds, announces winner(s) or a tie (`Player X and Player Y tie`).
6. **Post-Match:** **Rematch** (`Space` / `A`) keeps the roster and resets scores; **Main Menu** (`M` / `Esc` / `B`) resets the lobby.

## Mini-Game Comparison

| Mini-Game | Map | Duration | Tail Grab | Scoring |
| --- | --- | :---: | :---: | --- |
| [Cat Paws](Cat-Paws) | `L_RatRace` | `60 s` | Enabled | `+1` to each surviving rat |
| [Plague Rat](Plague-Rat) | `L_PlagueRat` | `30 s` | Healthy rats only | `+1` to each healthy rat at `0 s` |
| [Tug of War](Tug-of-War) | `L_TugOfWar` | `30 s` | Disabled | `+1` to survivors (`0` if all fall simultaneously) |

## Pause

Press `Esc` (keyboard) or `Start` (gamepad) during `Countdown`, `Playing`, or `RoundResults` to freeze all timers and hazards. Choose **Resume** or **Main Menu** (with exit confirmation).

Full specification: [`docs/GAME_DESIGN.md`](https://github.com/SerebryanskyKD/RatRace/blob/dev/docs/GAME_DESIGN.md).
