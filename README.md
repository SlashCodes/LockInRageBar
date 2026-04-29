# LockIn Rage Bar

> Clean Warrior rage bar with proc thresholds. Yellow at 60. Green at 80. Flash at 100.

[![Version](https://img.shields.io/badge/version-1.0.0-brightgreen)](CHANGELOG.md)
[![Interface](https://img.shields.io/badge/interface-12.0.5-blue)](https://www.wowhead.com/midnight)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

Hosted by **[Toxic Army](https://www.toxicarmy.com/addons/lockinragebar)**.

Pairs with [LockInProcCore](https://github.com/SlashCodes/LockInProcCore). Same family. Same philosophy: install, play, no setup needed.

---

## What It Does

Drops a clean rage bar in the middle of your screen. Color shifts as you build:

- **Gray** under 60 — you're rage starved
- **Yellow** 60-79 — approach safe spend
- **Green** 80-99 — you're capping soon, dump it
- **Red flash** at 100 — stop sitting on rage

Tick marks at 60 and 80 so you can hit thresholds at a glance. Only loads for Warriors.

## Install

### From ToxicArmy

1. Download the latest release from [toxicarmy.com/addons/lockinragebar](https://www.toxicarmy.com/addons/lockinragebar)
2. Extract the `LockInRageBar` folder into:
   ```
   World of Warcraft\_retail_\Interface\AddOns\
   ```
3. Type `/reload` in chat (or restart WoW)

### From GitHub

```bash
cd "World of Warcraft/_retail_/Interface/AddOns"
git clone https://github.com/SlashCodes/LockInRageBar.git
```

## Slash Commands

```
/lockinragebar test          toggle test sweep (0 → 100 → 0 cycle)
/lockinragebar unlock        enable drag to reposition
/lockinragebar lock          save position
/lockinragebar text          toggle the "X / 100" text label
/lockinragebar flash         toggle red flash at cap
/lockinragebar width <N>     set bar width (80-800px)
/lockinragebar height <N>    set bar height (8-80px)
/lockinragebar reset         restore defaults
/lockinragebar status        debug info
/lirb                        short alias for /lockinragebar
```

## Repositioning

```
/lockinragebar unlock
```
Border turns green to indicate drag mode is active. Drag the bar anywhere. When done:

```
/lockinragebar lock
```

## Resizing

```
/lockinragebar width 320
/lockinragebar height 28
```

Width range: 80-800px. Height range: 8-80px. Tick marks reposition automatically.

## Why Use This Over WeakAuras / ElvUI?

- **Zero setup.** No imports, no config trees, no element layouts.
- **Tiny footprint.** ~7 KB zipped.
- **Single purpose.** It's a rage bar. Not a unit frame replacement.
- **Threshold-aware.** Color changes at the rage values that actually matter for Warriors.

## Tested On

- WoW Midnight Season 1 (12.0.5)
- US, EU clients
- Arms, Fury, Protection — all 3 work the same since they all use rage

## Sister Addons

- [LockInProcCore](https://github.com/SlashCodes/LockInProcCore) — proc overlay for Heroic Strike, Execute, Mortal Strike, Overpower

## License

MIT — see [LICENSE](LICENSE).

## Credits

Hosted by [Toxic Army](https://www.toxicarmy.com).
