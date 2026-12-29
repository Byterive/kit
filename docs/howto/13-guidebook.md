---
title: How to use guidebook
summary: "Plain-language guide plugin: what it reads and writes, the init, status, update and serve commands, the safety rules, and how it works with kickoff."
keywords: [guidebook, guide, documentation, plain-language, html, kickoff]
status: draft
updated: 2026-12-29
---

# guidebook (version 0.3.3, early)

Reads a project and writes guides for different readers (for example a client, a new teammate or a maintainer), builds them as web pages, and refreshes them when the project changes. It writes through `.guidebook/`, `docs/guide-src/` and the output folder (`docs/guide/` by default) and is not meant to edit your own files. A link in these folders that points elsewhere inside the project is followed, and what it points to can be overwritten. Repository: https://github.com/Byterive/guidebook.

## Install and needs
`/plugin install guidebook@byterive-kit`. Python 3.10+ and `pip install markdown`. Claude Code is optional: without it guidebook writes deterministic pages (`--no-model`); with it, `init --model`, `serve --model` and the model steps of `pages` and `update` send text taken from your project (after the scrubbing described under "Rules it keeps") to Claude through `claude -p` and cache the answers in `<project>/.guidebook/cache`. To send nothing, add `--no-model` to `pages` and `update`, and leave `--model` off `init` and `serve`.

## Command
`/guidebook:guide <subcommand>`, or from a clone `python scripts/guidebook <subcommand> <project folder>`. The plugin command runs `scripts/guidebook` (the launcher is no longer in a top-level `bin/` folder, which claude.ai chat and Cowork refuse; we have not tested the plugin in either).
| subcommand | does | result |
|---|---|---|
| `init` | reads the project and proposes guide versions with reasons (writes nothing); after your approval (`--yes`) writes `.guidebook/guide.json` and builds the first guide; `--dry-run` lists the files a first run would create | the proposal, then `docs/guide/index.html` |
| `status` | checks whether the guide is fresh | fresh or stale and why; exit code 1 when pages are stale or missing, the web pages are not built or out of date, or a page holds sensitive-looking text (information, not an error) |
| `update` | refreshes only what changed; `--no-model`, `--dry-run` (plan only: no model call, no write), `--preview` (the model may be called and answers are cached, no page or HTML written), `--max-calls N`; `pages` takes the same two flags | pages written, proposals, model calls made, HTML rebuilt |
| `serve` | local site at http://127.0.0.1:8765 with a "Check and update" button | a browsable guide |

Pages land in `docs/guide-src/<version>/` and the web version in `docs/guide/` (the default output folder). If you edit the text of a generated page (below the `---` header) and its sources change too, the new text goes to `<page>.proposed.md` and your page is left alone. If you change only header lines such as the title or summary, the next rewrite of that page replaces them.

## New in 0.2.0: four task pages
Besides status, decisions and reference pages, the guide gets one page each for How to run, Setup (under `1-start/`), and Data, Troubleshooting (under `4-reference/`), built from the matching sections of `PROJECT_STATUS.md`.
- Each page shows a CONFIRMED, GUESSED or UNKNOWN badge. A section that says UNKNOWN becomes a page that shows "UNKNOWN, question: ...". A project with no such heading gets no page.
- Steps are numbered and each is followed by "What you should see" (or "not known").
- Troubleshooting is a table: what you see, why, what to do.
- The home page of the quick-start version gets a short box (up to 5 items) built from How to run and Setup, shown only when both are confirmed.
- Only the changed section's page is rewritten.

## Rules it keeps
- Skips git-ignored files (outside a git repository, or when git cannot list the files, it reads `.gitignore` itself and misses some patterns, such as `notes/private/`) and files and folders with secret-like names (files such as `.env`, `.env.*`, `*.pem`, `*.key`, `secrets.*`; folders such as `secrets/`). Names for passwords, API keys, private keys and tokens, such as `api_keys.json`, are skipped too, except in most `.md` files; the README lists every name. It scrubs the emails, tokens and absolute paths it recognises in file contents and model answers; file names, folder names, your guide settings and your own edits to pages are not scrubbed. Check the output before you share a guide.
- Files that resolve outside the project folder (symlinks, junctions) are never read.
- `output` in the guide config must be a folder inside the project (not `.git`, `.guidebook` or `docs/guide-src`); version names may use only letters, digits, `.`, `_` and `-`. Anything else stops with an error.
- The built HTML keeps only safe tags and links (http, https, mailto, relative); HTML tags outside that safe list show as text.
- Updating from 0.2.x: the explanations are written again once, as their pages are rewritten (up to 20 model calls per run by default).
- A guide built with an earlier version from files that held a private key may hold that key, and `update` alone does not remove all of it. Copy any text you wrote in `docs/guide-src/` somewhere else (without the key). Then delete `docs/guide-src/`, `.guidebook/cache` and the built guide (`docs/guide/` by default; in another output folder delete only guidebook's files), keep the rest of `.guidebook/`, and run `update`.
- Unknown stays "not known". Status words are PASSED, FAILED, DOUBTFUL, UNTESTED and UNKNOWN.

## With kickoff
`/kickoff:kickoff` can set up a guide, `/kickoff:wrapup` refreshes it and `/kickoff:doctor` checks it (see [01](01-kickoff.md)). The contract is `docs/kickoff-contract.md` in the guidebook repository.
