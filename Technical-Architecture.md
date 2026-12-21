# Technical Architecture

**RatRace** is implemented in **Unreal Engine 5.7.4** with a single C++ runtime module (`RatRace`), Slate in-match UI (`SRatRaceMatchHUD`, `SRatRacePauseMenu`), and UMG/Blueprint main menu integration (`WBP_MainMenu`).

## Key Classes

- **Persistent State & Lobby:** `UCoopGameInstance`, `URatRaceLobbySubsystem`, `FRatRaceMiniGameDef`, `FRatRaceShuffleBag`, `FRatRaceRotationMatchState`.
- **Game Modes:** `ARatRaceGameMode` (Cat Paws base), `ARatRacePlagueMode` (`L_PlagueRat`), `ARatRaceTugMode` (`L_TugOfWar`).
- **World & Hazards:** `ARatRaceArenaBuilder`, `ARatRaceTugArena`, `ARatRaceCatPawsHazard`.
- **Player & Input:** `ARatRaceCharacter`, `URatRaceTailComponent`, `ARatRacePlayerController`, `FRatRaceGamepadRouter`.
- **HUD & Pause:** `ARatRaceHUD`, `SRatRaceMatchHUD`, `SRatRacePauseMenu`, `RatRaceMatchScoring`.

```mermaid
flowchart TB
    GI["UCoopGameInstance"] --> Lobby["URatRaceLobbySubsystem"]
    GI --> Cat["RatRaceMiniGames & ShuffleBag"]
    Router["FRatRaceGamepadRouter"] --> PC["ARatRacePlayerController"]
    PC --> Char["ARatRaceCharacter"] --> Tail["URatRaceTailComponent"]
    GM["ARatRaceGameMode"] --> P["ARatRacePlagueMode"]
    GM --> T["ARatRaceTugMode"]
    GM --> H["ARatRaceCatPawsHazard"]
    GM --> HUD["ARatRaceHUD (Player 0)"]
```

For full class breakdowns and all 6 sequence/state diagrams, see [`docs/ARCHITECTURE.md`](https://github.com/SerebryanskyKD/RatRace/blob/dev/docs/ARCHITECTURE.md).
