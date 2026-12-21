# Random Match

**Random Match (`M`)** runs a **3-round cross-arena match** across all available mini-games:

1. [Cat Paws](Cat-Paws) (`L_RatRace`)
2. [Plague Rat](Plague-Rat) (`L_PlagueRat`)
3. [Tug of War](Tug-of-War) (`L_TugOfWar`)

## How It Works

- Builds the pool from `RatRaceMiniGames::GetCatalog()` filtered by enabled flag, player count, and valid map path.
- Uses **`FRatRaceShuffleBag`** so every mini-game appears **once** in a standard 3-round match in random order, with no immediate repeat across cycle boundaries.
- Stores state inside `UCoopGameInstance` (`FRatRaceRotationMatchState`), surviving `OpenLevel` transitions between arenas.
- Preserves **player count, colors, and cumulative scores** while updating HUD title, rules, and controls hints.
- Isolates each mode's mechanics (no Cat Paws on Plague Rat, no Plague on Tug of War, etc.).
- **Rematch:** preserves roster/colors, resets scores, and reshuffles the order.
- **Main Menu:** clears rotation state and resets the lobby.
- **Direct Card Selection:** clears Random Match mode so single-mode matches stay on the chosen arena.

```mermaid
flowchart LR
    L["Lobby: Random Match (M)"] --> B["Shuffle Bag Pool<br/>(Cat Paws, Plague Rat, Tug of War)"]
    B --> R1["Round 1 Arena"]
    R1 -->|"Commit Score + OpenLevel"| R2["Round 2 Arena"]
    R2 -->|"Commit Score + OpenLevel"| R3["Round 3 Arena"]
    R3 --> MR["Match Results<br/>(Total Scores & Winner/Tie)"]
    MR -->|Rematch| B
    MR -->|Menu| RM["Reset Lobby & Rotation"]
```
