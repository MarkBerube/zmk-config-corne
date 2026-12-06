# Four-round Corne layout plan

**Branch:** `layout-planning-v2`  
**Status:** Round 2 of 4 — navigation/editing in progress

## Baseline

- Upper-right Base key sends Backspace.
- Hardware target remains Corne + nice!nano v2 + nice!view adapter + nice!view.
- Existing right-display artwork module and pinned revision remain unchanged.
- Branch pushes do not build firmware; the pull request will be the build gate.

## Round 1 — Base and thumbs (complete)

Decisions:

- Outer-left thumb: tap toggles Keypad; hold opens Nav.
- Middle-left thumb: Backspace.
- Inner-left thumb: tap toggles Code; hold opens Code momentarily.
- Inner-right thumb: Enter.
- Middle-right thumb: Space.
- Outer-right thumb: tap Esc; hold opens Numpad / F-keys.
- The upper-right Base key remains a second Backspace.

## Round 2 — Navigation and editing (in progress)

Decided:

- Nav arrows use physical W/A/S/D: W = Up, A = Left, S = Down, D = Right.
- The old V/B/N/M arrow cluster is removed.

Pending:

- Choose placements for Home, End, Page Up, Page Down, Delete, and optionally Insert.
- Recommended cluster: Q = Home, E = End, R = Page Up, F = Page Down, T = Delete; omit Insert unless it is regularly used.

## Round 3 — Code and symbols

Review brackets, braces, parentheses, slash/backslash, pipe, tilde, grave, underscore, minus, and Bluetooth controls. Optimize for programming without disturbing normal typing.

## Round 4 — Numpad, function keys, and build gate

Finalize numpad operators, decimal/Num Lock/Enter placement, F1–F12 positions, layer names, and tap/hold timing. Then open a pull request to trigger the left/right firmware build and verify both artifacts before merging.
