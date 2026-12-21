# Tug of War

- **Map:** `L_TugOfWar` (`ARatRaceTugMode` / `ARatRaceTugArena`)
- **Round Duration:** `30 s`
- **Movement / Tail Grab:** Disabled (QTE only)

## Mechanics

Each of the **2–4 players** stands on an individual **3-section radial platform** facing **away from the central pit**.

- Players receive independent 3-key QTE prompts with no immediate repeats (**`1.35 s`** window, **`0.50 s`** gap).
- **Correct prompt:** moves forward (outward) by `+0.34` section lengths.
- **Wrong or missed prompt:** pulls backward (toward the pit) by `-0.40` section lengths **without turning around**.
- Held keys only count on initial press (`IE_Repeat` ignored).
- Standard movement orientation restores at round end or mode exit.

## Platform Collapse Timeline

```mermaid
flowchart LR
    T0["0s — Start<br/>All 3 Sections Solid<br/>Position: 2.45"] --> T10["10s — Section 1<br/>Inner Drops"]
    T10 --> T20["20s — Section 2<br/>Middle Drops"]
    T20 --> T30["30s — Timeout<br/>Section 3 Remains<br/>Survivors +1 pt"]
```

- **Last remaining player** wins early (`+1 pt`).
- **Simultaneous fall of all players:** **`0` points** awarded.

## Controls

`P1: F / G / H` · `P2: U / I / O` · `P3: J / K / L` · `P4: 1 / 2 / 3` · `Gamepad: X / Y / A`.

Verified in Windows v8: **5/5** manual checks passed (orientation, QTE motion, rope, and visuals).
