---
title: Byterive kit
summary: "Front page of the byterive-kit marketplace: what it lists, how to install the six plugins and how to check the kit."
keywords: [kit, marketplace, plugins, install, byterive]
status: confirmed
updated: 2026-12-30
---

![Byterive kit: Claude Code plugins, built and used by Byterive. The kit icon and the icons of the six plugins](assets/readme-banner.png)

# Byterive kit

Six Claude Code plugins, one marketplace.

MIT · Works with Claude Code

## What it is

We built these plugins and share them as a marketplace called `byterive-kit`. Each of the six has its own repository; this repository lists them, holds the how-to for each, and contains the byterive-kit pack.

## Install

![Install from Byterive kit in four steps: add the marketplace once with /plugin marketplace add Byterive/kit, choose a plugin, install it with /plugin install followed by the plugin name and @byterive-kit, and update with /plugin marketplace update byterive-kit](assets/install-flow.png)

```
/plugin marketplace add Byterive/kit
/plugin install kickoff@byterive-kit
/plugin install guidebook@byterive-kit
/plugin install idea2spec@byterive-kit
/plugin install cachepulse@byterive-kit
```

For a Unity game, choose unity-game-kit or game-craft-2d, not both: the first already contains the second's 2D notes, so they would appear twice. Only game-craft-2d has the asset licence, ledger and disclosure skills. In a terminal, in the game's folder, run one of these:

```
claude plugin install unity-game-kit@byterive-kit --scope project
```

```
claude plugin install game-craft-2d@byterive-kit --scope project
```

To install five of them at once (all except game-craft-2d), use the byterive-kit plugin, our pack. In a terminal, in your project's folder:

```
claude plugin install byterive-kit@byterive-kit --scope project
```

The pack includes unity-game-kit, so do not install it in a project that has game-craft-2d.

After a new version is released: `/plugin marketplace update byterive-kit`. More in [install and update](docs/howto/00-install-and-update.md).

## What you get

| plugin | what it does | how-to |
|---|---|---|
| [kickoff](https://github.com/Byterive/kickoff) | Starts a project in one command (a short brief interview, a per-project plugin set, status and decision files, a health check, optional safety guards) and picks it up again next session | [01](docs/howto/01-kickoff.md) |
| [kickoff-lite](https://github.com/Byterive/kickoff/tree/directory/kickoff-lite) | The smaller, text-only edition of kickoff, without scripts or Python. It is in Anthropic's plugin directory, not in this marketplace. Use kickoff or kickoff-lite, not both | [01](docs/howto/01-kickoff.md#the-text-only-edition-kickoff-lite) |
| [guidebook](https://github.com/Byterive/guidebook) | Turns a project into plain-language HTML guides for different readers and refreshes them when the project changes | [13](docs/howto/13-guidebook.md) |
| [unity-game-kit](https://github.com/Byterive/unity-game-kit) | Sets up a Unity game for Claude Code: Android build and install, Editor checks, local ComfyUI art, 2D game skills, and a doctor that says what is missing | [02](docs/howto/02-unity-game-kit.md) |
| [game-craft-2d](https://github.com/Byterive/game-craft-2d) | Gives Claude checklists for 2D games in Unity: code habits, game feel, touch UI, saves, performance, art import and pacing, with optional modules. Python scripts check asset licences, sprites and WAV files | [15](docs/howto/15-game-craft-2d.md) |
| [idea2spec](https://github.com/Byterive/idea2spec) | Tests an idea before you build it: a short interview, web research on the nearest alternatives, a score, and a GO, CLARIFY or KILL verdict. It writes a spec only on GO | [12](docs/howto/12-idea2spec.md) |
| [cachepulse](https://github.com/Byterive/cachepulse) | Shows whether Claude Code reused its prompt cache, how long the cache may last, and the likely cause of a miss with its evidence | [14](docs/howto/14-cachepulse.md) |
| [byterive-kit](plugins/byterive-kit/README.md) (the pack) | Installs kickoff, guidebook, idea2spec, unity-game-kit and cachepulse together. Each also installs on its own. Claude Code only, because cachepulse is a Claude Code mod | [00](docs/howto/00-install-and-update.md) |

To add or change a skill, command, agent, hook or plugin in a kit like this one, see [07](docs/howto/07-add-or-change-a-skill.md).

## Needs and limits

- Claude Code, and Python 3 for the plugins' scripts.
- unity-game-kit targets Windows, Unity 6 and Android.
- Some kickoff profiles suggest optional third-party companion plugins (for example Unity's own skills or frontend-design). They are not part of kickoff, we do not endorse them, and nothing installs without your yes.
- game-craft-2d is early (version 0.2.1).
- guidebook is early (version 0.3.3).
- idea2spec is early (version 0.2.5). Its research agents search and fetch public web pages.
- cachepulse is early (version 0.1.59) and is a Claude Code mod (on by default from 2.1.287; no API stability promise).

## Check the kit

```
python tools/kit.py status      (for maintainers) every plugin repo: branch, uncommitted files, remote
python tools/kit.py validate    every plugin and this marketplace
```

`marketplace.json` is generated from `kit.json` (`python tools/kit.py sources github`); do not edit it by hand.

## Credits and license

License: MIT. Copyright (c) 2026 Junaid Iqbal (Byterive).

Unity, ComfyUI and Android are trademarks of their owners; this project is not affiliated with them.

*Independent project by Byterive. Not affiliated with or endorsed by Anthropic.* · [byterive.com](https://byterive.com)
