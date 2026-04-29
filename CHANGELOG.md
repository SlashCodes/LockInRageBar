# Changelog

## [1.0.0] — 2026-04-28

Initial release.

### Features
- Movable, resizable rage bar for Warriors
- Threshold colors: gray (<60), yellow (60-79), green (80-99), red flash at 100
- Tick marks at 60 and 80 rage thresholds
- Optional rage text label (`X / Y` format)
- Toggle for flash-at-cap behavior
- Drag-to-reposition with `/lockinragebar unlock`
- SavedVariables — position, size, and toggles persist
- Class gate — only loads for Warriors
- Test mode that sweeps 0 → 100 → 0 to preview color/flash
- Slash commands for width, height, text toggle, flash toggle, reset, status

### Performance
- Subscribed only to `UNIT_POWER_FREQUENT` and `UNIT_MAXPOWER` for the player
- Single status bar with cached color tables — no per-frame allocation

[1.0.0]: https://github.com/SlashCodes/LockInRageBar/releases/tag/v1.0.0
