# byterive-kit (the pack)

Five Byterive plugins in one install.

Version 0.1.0 · early · MIT · Claude Code only

## What it does

The byterive-kit plugin has no skills, commands or hooks of its own. Installing it also installs these five plugins from the byterive-kit marketplace: [kickoff](https://github.com/Byterive/kickoff), [guidebook](https://github.com/Byterive/guidebook), [idea2spec](https://github.com/Byterive/idea2spec), [unity-game-kit](https://github.com/Byterive/unity-game-kit) and [cachepulse](https://github.com/Byterive/cachepulse). Each also installs on its own.

It leaves out [game-craft-2d](https://github.com/Byterive/game-craft-2d), because unity-game-kit already contains its 2D notes. The asset licence, ledger and disclosure skills come only with game-craft-2d.

## Install

```
/plugin marketplace add Byterive/kit
```

Then, in a terminal, in your project's folder:

```
claude plugin install byterive-kit@byterive-kit --scope project
```

We suggest project scope, because unity-game-kit is meant for Unity game folders. If you do not make Unity games, install the other four one by one instead.

## Remove

```
claude plugin uninstall byterive-kit@byterive-kit --scope project
claude plugin prune --scope project
```

The first command removes the pack and leaves the five plugins working. The second removes plugins that were installed only because another plugin needed them and that no installed plugin needs any more. It keeps plugins you installed yourself.

## Privacy

The pack has no code and handles no data. Each plugin has its own privacy page in its repository.

## Licence

License: MIT. Copyright (c) 2026 Junaid Iqbal (Byterive).

Unity is a trademark of its owner; this project is not affiliated with it.

*Independent project by Byterive. Not affiliated with or endorsed by Anthropic.* · [byterive.com](https://byterive.com)
