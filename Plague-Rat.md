# Plague Rat

- **Map:** `L_PlagueRat` (`ARatRacePlagueMode`)
- **Round Duration:** `30 s` (balanced down from `45 s` in `v0.1.0-alpha.3`)
- **Arena:** Dedicated quarantine-crate theme; Cat Paws hazards are disabled.

## Rules & Parameters

One random rat starts as the **Plague Rat** (shown with a ground aura and overhead beacon while preserving player color).

| Parameter | Value |
| --- | --- |
| Base Walk Speed | `600 uu/s` |
| Infected Walk Speed | **`720 uu/s` (`+20%`)** |
| Bite Radius | `175 uu` |
| Post-Bite Stun | `1.0 s` |
| Bite Cooldown | `1.25 s` |
| Transfer Flash | `0.45 s` |

- Pressing **`E` / `RT`** as the Plague Rat bites the closest healthy rat within `175 uu` (consuming the press so it never grabs a tail).
- The speed bonus transfers cleanly to the new Plague Rat (never stacks) and restores to `600 uu/s` on the former carrier and at round end.
- At **`0 s`**, the remaining plagued rat is eliminated (`0 pts`) and **all healthy rats earn `+1` point**.

```mermaid
flowchart LR
    P["Plague Rat<br/>720 uu/s (+20%)"] -->|"Bite (E / RT)<br/>≤ 175 uu"| T["Transfer Role<br/>Flash (0.45s)"]
    T --> O["Old Carrier → Healthy<br/>600 uu/s"]
    T --> N["New Carrier → Stun (1.0s)<br/>Cooldown (1.25s)"]
    N --> P
```

Verified in Windows v8: **8/8** manual checks passed (including stun and anti-ping-pong bite cooldown). Physical gamepads remain unverified.
