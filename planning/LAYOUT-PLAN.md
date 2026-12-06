# Four-round Corne layout plan

**Branch:** `layout-planning-v2`  
**Status:** Round 1 of 4 — awaiting decisions

## Baseline

- Upper-right Base key sends Backspace.
- Outer-right thumb: tap toggles Keypad; hold opens Numpad / F-keys.
- Held Numpad / F-keys layer uses a right-hand `7 8 9 / 4 5 6 / 1 2 3` arrangement with 0 and keypad operators.
- F1–F12 remain on the left half.
- Hardware target remains Corne + nice!nano v2 + nice!view adapter + nice!view.
- Existing right-display artwork module and pinned revision remain unchanged.

## Round 1 — Base and thumbs

Review the six thumb keys, the two Backspace positions, and tap/hold behavior. Prioritize frequent editing keys and avoid accidental layer toggles.

**Pending decision:** confirm whether the current thumbs remain:

- Left: Esc/Nav, Backspace, Code
- Right: Enter, Space, Keypad/Numpad

## Round 2 — Navigation and editing

Review arrows, Home/End, Page Up/Down, Insert, Delete, clipboard shortcuts, and whether Nav should stay left-hand-driven or move to the right hand.

## Round 3 — Code and symbols

Review brackets, braces, parentheses, slash/backslash, pipe, tilde, grave, underscore, minus, and Bluetooth controls. Optimize for programming without disturbing normal typing.

## Round 4 — Numpad, function keys, and build gate

Finalize numpad operators, decimal/Num Lock/Enter placement, F1–F12 positions, layer names, and tap/hold timing. Then open a pull request to trigger the left/right firmware build and verify both artifacts before merging.

## Build policy during planning

Branch pushes do not run the firmware workflow. A pull request, a manual dispatch, or a merge to `master` starts the build.
