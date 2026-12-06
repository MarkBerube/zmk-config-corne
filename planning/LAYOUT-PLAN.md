# Four-round Corne layout plan

**Branch:** `layout-planning-v2`  
**Status:** Round 4 of 4 — final numpad/timing review

## Baseline

- Upper-right Base key sends Backspace.
- Hardware target remains Corne + nice!nano v2 + nice!view adapter + nice!view.
- Existing right-display artwork module and pinned revision remain unchanged.
- Branch pushes do not build firmware; the pull request is the build gate.

## Round 1 — Base and thumbs (complete)

- Outer-left thumb: tap toggles Keypad; hold opens Numpad / F-keys.
- Middle-left thumb: Backspace.
- Inner-left thumb: tap toggles Code; hold opens Code momentarily.
- Inner-right thumb: Enter.
- Middle-right thumb: Space.
- Outer-right thumb: tap Esc; hold opens Nav.
- The upper-right Base key remains a second Backspace.

## Round 2 — Navigation and editing (complete)

- Nav is held from the outer-right thumb.
- W/A/S/D send Up/Left/Down/Right.
- Q/E send Home/End.
- R/F send Page Up/Page Down.
- T sends Delete.
- Insert and the old V/B/N/M arrow cluster are removed.

## Round 3 — Code and symbols (complete)

- Code-layer Z/X/C/V/B send Undo/Cut/Copy/Paste/Redo using Ctrl+Z/X/C/V/Y.
- Bluetooth profile controls remain only on the dedicated Bluetooth layer.
- Right-hand bracket, brace, parenthesis, slash, pipe, tilde, and underscore placements remain unchanged.

## Round 4 — Numpad, function keys, and build gate (in progress)

Current proposal:

- Right hand: 7/8/9, 4/5/6, 1/2/3 with 0, decimal, keypad Enter, Num Lock, divide, multiply, minus, and plus.
- Left hand while held: F1–F6 on the top row and F7–F12 on the home row.
- Outer thumb tap/hold behaviors use a 180 ms hold-preferred threshold.
- Tap left outer thumb to toggle the dedicated Keypad layer; hold it for temporary Numpad / F-keys.
- Hold right outer thumb for Nav; tap it for Esc.

Build gate:

- After round 4 approval, open a pull request.
- The pull request triggers matched left/right firmware builds.
- Verify both half jobs and the merged firmware artifact before merging.
