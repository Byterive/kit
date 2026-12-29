---
title: How to use game-craft-2d
summary: "The 2D game plugin for Unity (version 0.2.1): what its eleven skills and its scripts cover, how to turn on modules, and when to use unity-game-kit instead."
keywords: [game-craft-2d, unity, 2d, skills, modules]
status: draft
updated: 2026-12-29
---

# game-craft-2d (version 0.2.1, early)

Notes for 2D games in Unity that Claude loads when they fit the task. It also checks AI model licences, keeps an asset ledger, checks sprites and WAV files, and drafts store disclosures. No hooks, no server. Repository: https://github.com/Byterive/game-craft-2d (MIT).

## Install and needs
Claude Code and a Unity project; Python 3 for the scripts (standard library only). Install: `/plugin marketplace add Byterive/kit`, then, in a terminal in the game's folder, `claude plugin install game-craft-2d@byterive-kit --scope project`.

Install either this plugin or unity-game-kit, not both: unity-game-kit already contains the 2D notes, so they would appear twice. It does not have the asset licence, ledger and disclosure skills or the asset-making modules.

| you want | use |
|---|---|
| the 2D notes and the asset licence, ledger and disclosure tools | game-craft-2d |
| the notes plus Android builds, Editor checks and local art generation on Windows | unity-game-kit |

## Use it
Ask in plain words, for example "design the save system for this game". Claude picks the skill. To call one by name: `/game-craft-2d:2d-save-systems`.

| skill | covers |
|---|---|
| `2d-code-hygiene` | C# habits, ScriptableObject data, seeded random numbers, no per-frame allocations |
| `2d-game-feel` | feedback, hit-stop, camera shake, easing, reduce-motion settings |
| `2d-ui-touch-mobile` | touch UI, safe areas, touch target sizes, input |
| `2d-performance-android` | profiling on a device, Android release rules |
| `2d-save-systems` | versioned saves, migrations, atomic writes, backups |
| `2d-art-pipeline` | checks before and during sprite, icon and tile import |
| `2d-level-pacing-prototype` | difficulty pacing, quick prototypes, scope |
| `2d-asset-licences` | which AI models allow your use, from a dated licence table; scans ComfyUI workflows |
| `2d-asset-ledger` | logs where each asset came from in `asset-ledger.csv` and checks licences before a release; flags licence text that limits selling, such as CC BY-NC or "personal use only", and asks you to read the terms of any licence it does not know |
| `2d-store-disclosure` | drafts the Steam and itch.io AI disclosure and `CREDITS.md`; you submit the forms |
| `2d-pack-index` | loads the modules the game turned on |

## Modules
List them in `gamekit.json` at the root of the repository: `{ "modules": ["2d-camera", "genre-puzzle"] }`. If the file is missing, Claude suggests modules and asks before creating it.
- Systems: `2d-camera`, `2d-audio`, `2d-shaders`, `2d-physics-tuning`, `2d-ai-pathing`, `2d-procedural`
- Asset making: `2d-comfyui-local` (recipes for your own ComfyUI; Claude sends them only to the address you give), `2d-audio-assets`
- Genres, one per game: `genre-puzzle`, `genre-platformer`, `genre-tower-defense`, `genre-roguelike`, `genre-card`

## Known limits
It guides Claude; it does not build, test or sign a game, and it does not generate art itself. The licence table is dated and is not legal advice. Check the current Google Play rules before a release.

## More
The plugin's own `README.md` and `PRIVACY.md`.
