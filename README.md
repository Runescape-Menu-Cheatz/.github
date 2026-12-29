<h1>Runescape Menu Cheatz — tabs, config and setup</h1>

[![Download Runescape Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Rotation, cooldowns and world layers — read from outside the client.**

A menu for Runescape: cooldown tracking, rotation state, node and vendor lookups, and a minimap layer, all drawn by a process that sits outside the client.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 🎯 Aim | FOV, smoothing, hitbox priority, visibility | 8 |
| 👁️ Vision | Boxes, skeletons, distance, loot markers | 8 |
| ⚔️ Rotation & cooldowns | menu specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Per-weapon aim profiles switched with a hotkey
- Silent aim option that lands hits without a visible snap
- Smoothing curve expressed in milliseconds of travel time
- Maximum engagement distance in metres with a slider
- Aim trace readout showing the last engagement inside the menu
- Ignore downed or already-engaged targets toggle
- Instant disable key that overrides every tab at once
- Target switching behaviour — nearest, lowest health, first seen

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Loot and objective highlighting with per-category filters
- Item rarity colours you define yourself
- Off-screen direction arrows for threats behind you
- Streamproof rendering so the overlay stays out of captures
- Distance markers in metres with a configurable cap
- Box thickness, fill opacity and distance fade controls
- Name labels with team and enemy colour separation
- Visibility state — visible, occluded, last known

</details>

<details>
<summary><b>⚔️ Rotation & cooldowns</b> — 8 options</summary>

- Per-class rotation profiles
- Priority queue for the next three skills
- Node and vendor mapping
- Boss mechanic timers
- Cooldown tracker with per-skill readouts
- Quest objective tracker
- Buff and debuff duration timers
- Resource and proc indicators

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Profiles storing the whole menu layout, not one tab
- Panel repositioned per monitor and remembered
- Panic key that resets every tab to default
- Font size and language hints for non-English Windows
- Menu opened with one key, no injection dialog
- Menu FPS counter with a toggle
- Plain-text config files you can diff and back up
- Portable folder layout — move it, back it up, delete it

</details>

## How it works

An MMO is a spreadsheet wearing graphics. Cooldown alignment, resource flow and knowing where a node or a vendor sits decide more fights than reaction time. The menu reports state instead of pressing buttons, which keeps it a read-only overlay rather than an input automaton.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Runescape and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Runescape and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
runescape-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

runescape menu cheatz, runescape menu cheats, runescape cheat menu, runescape mod menu, runescape menu, runescape cheats, runescape hacks, runescape cheat panel, runescape cheat download, runescape menu download 2026, runescape cheats 2026, runescape esp, runescape esp download, runescape radar, runescape radar download, runescape cooldown tracker

runescape cooldown tracker download, runescape rotation helper, runescape rotation helper download, runescape node esp, runescape node esp download, runescape quest helper, runescape quest helper download, runescape teleport, runescape teleport download, runescape speed hack, runescape speed hack download, runescape auto loot, runescape auto loot download, runescape mod menu download, runescape cheat panel download, runescape external menu

runescape external menu download, runescape cooldown overlay, runescape cooldown overlay download, runescape cheat features, runescape menu tabs, runescape cheat overlay, runescape external overlay, runescape cheat config, runescape cheat profile, runescape menu settings, runescape cheat guide, runescape cheat setup, runescape cheat tutorial, runescape cheat not working, runescape cheat update, runescape cheat reddit

runescape cheat github, runescape cheat working, runescape menu cheatz download, runescape best cheats, runescape cheat pc, runescape cheat windows 10, runescape cheat windows 11, runescape cheat system requirements

[![Download Runescape Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
