# Cat Paws

- **Map:** `L_RatRace` (`ARatRaceGameMode`)
- **Round Duration:** `60 s`
- **Tail Grabbing:** Enabled

## Rules

Players dodge giant cat paws striking the arena floor after a **`1.0 s` non-damaging warning telegraph**. Each strike stays active for **`0.65 s`** and eliminates any overlapping alive rat.

- First wave spawns after a **`1.5 s`** delay.
- Up to **`6`** active zones run simultaneously from a reusable hazard pool (`≥35%` arena guaranteed safe).
- Pausing freezes all wave and paw timers.
- Ending a round clears all zones; difficulty resets on the next round.
- Round ends at `60 s` or when **`≤ 1` rat** remains alive. Survivors earn **`+1` point**.

## Difficulty Progression

| Round Time | Paws per Wave | Wave Interval |
| --- | :---: | :---: |
| `0–15 s` | `1` | `2.5 s` |
| `15–30 s` | `2` | `2.0 s` |
| `30–45 s` | `2` | `1.5 s` |
| `45–60 s` | `3` | `1.0 s` |

```mermaid
flowchart LR
    A["0s Start<br/>(1.5s Delay)"] --> B["Stage Wave<br/>(1→2→2→3 Paws)"]
    B --> C["Telegraph (1.0s)<br/>No Damage"]
    C --> D["Strike (0.65s)<br/>Eliminates Hits"]
    D --> E{"Timer 0s or<br/>≤1 Alive?"}
    E -->|No| B
    E -->|Yes| F["Clear Zones<br/>Survivors +1 pt"]
```

Verified in Windows v8: **10/10** manual checks passed.
