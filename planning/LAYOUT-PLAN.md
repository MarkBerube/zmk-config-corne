# Four-round Corne layout plan

**Branch:** `layout-planning-v2`  
**Status:** Round 3 of 4 — Code/symbol review in progress

## Baseline

- Upper-right Base key sends Backspace.
- Hardware target remains Corne + nice!nano v2 + nice!view adapter + nice!view.
- Existing right-display artwork module and pinned revision remain unchanged.
- Branch pushes do not build firmware; the pull request will be the build gate.

## Round 1 — Base and thumbs (complete)

Decisions:

- Outer-left thumb: tap toggles Keypad; hold opens Numpad / F-keys.
- Middle-left thumb: Backspace.
- Inner-left thumb: tap toggles Code; hold opens Code momentarily.
- Inner-right thumb: Enter.
- Middle-right thumb: Space.
- Outer-right thumb: tap Esc; hold opens Nav.
- The upper-right Base key remains a second Backspace.

## Round 2 — Navigation and editing (complete)

Decisions:

- Nav is held from the outer-right thumb.
- W/A/S/D send Up/Left/Down/Right.
- Q/E send Home/End.
- R/F send Page Up/Page Down.
- T sends Delete.
- Insert is removed from Nav.
- The old V/B/N/M arrow cluster is removed.

## Round 3 — Code and symbols (in progress)

Current right-hand symbol families remain grouped:

- U/I = square brackets
- J/K = parentheses
- M/Comma = braces
- O/P = angle brackets
- Y/H = grave/tilde
- Period/Slash = underscore/backslash
- Outer right = pipe

Pending decision:

- Code currently duplicates Bluetooth profile controls on Z/X/C/V/B even though a dedicated Bluetooth layer exists.
- Recommended: replace those duplicates with Undo/Cut/Copy/Paste/Redo while keeping Bluetooth controls only on the Bluetooth layer.

## Round 4 — Numpad, function keys, and build gate

Finalize numpad operators, decimal/Num Lock/Enter placement, F1–F12 positions, layer names, and tap/hold timing. Then open a pull request to trigger the left/right firmware build and verify both artifacts before merging.
