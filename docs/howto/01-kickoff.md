---
title: How to use kickoff
summary: "The project system plugin: what each command, skill, optional guard and agent does, the normal flow (brief, audit, kickoff, daily work, wrap-up), profiles, plugin switches, tracking tiers and upgrades."
keywords: [kickoff, kickoff-lite, pinned rules, bootstrap, audit, wrapup, reindex, status, profiles, hooks, upgrade, card, siblings, program hubs, trust, idea2spec]
status: confirmed
updated: 2026-12-30
---

# kickoff (version 1.8.0)

Keeps a project readable for Claude at low token cost: every document has frontmatter (title, summary, keywords, status, updated), each folder has a generated `INDEX.md`, files have size budgets, and `PROJECT_STATUS.md` is the one-page dashboard. A new thread reads the index and status first and opens deeper files only when needed. Repository: https://github.com/Byterive/kickoff (its `GUIDE.md` is the longer guide).

Install: `/plugin install kickoff@byterive-kit`. Python 3 (standard library only) is needed for the tools.

## The text-only edition, kickoff-lite
kickoff-lite is a smaller edition for Anthropic's plugin directory. It has no scripts and needs no Python: Claude does the work by following written steps. It has 8 commands (`kickoff`, `resume`, `checkpoint`, `wrapup`, `status`, `audit`, `reindex`, `profiles`) under `/kickoff-lite:`. It has no health check, undo, upgrade, plugin switches, plan, cards or guards.

To get it, open [Plugins on claude.ai](https://claude.ai/customize/plugins) or Plugins in the Claude desktop app, find Kickoff Lite, select it, then select **Add**. It comes to Claude Code the next time you start a session signed in to the same account (in a terminal, version 2.1.273 or later). Run `/reload-plugins` in that session, or start Claude Code again, to load it. It is not in the byterive-kit marketplace. We have not tested it in Cowork or claude.ai chat.

Install one edition, not both. To change to the full one, remove kickoff-lite on claude.ai (open the plugin, open its menu, select **Remove**), install kickoff, and run `/kickoff:upgrade` once in each project. Then move your rules from `PROJECT_RULES.md` to `CLAUDE.md`: the full edition does not read the first file.

## Commands
| command | does | when |
|---|---|---|
| `/kickoff:kickoff <profile or custom> [--dry-run]` | git state check, brief interview, plugin set, folders, `CLAUDE.md`, status, decisions, `NEXT.md`, `.gitignore`, hooks, health check (`/kickoff:bootstrap` is an alias) | start of a project |
| `/kickoff:resume` | reads `NEXT.md` and `PROJECT_STATUS.md` (and the plan if there is one); repeats your pinned rules, then says where you stopped and the next 3 steps; reports when the last save was only a checkpoint (knowledge capture, reindex and budget checks still pending) | start of a thread |
| `/kickoff:status` | summarises `PROJECT_STATUS.md` | quick look |
| `/kickoff:checkpoint` | light mid-session save: always `NEXT.md` (marked `saved: checkpoint`) and `PROJECT_STATUS.md`; `REQUIREMENTS.md` and `DECISIONS.md` only if something new was decided; no reindex, budget check, knowledge capture or commit; warns about uncommitted changes; ends with one line saying `/clear` then `/resume` is safe; also refreshes the project card | mid-session, before `/clear` |
| `/kickoff:wrapup` | saves knowledge, appends decisions, writes `NEXT.md` (marked `saved: wrapup`), reindexes, runs the verify commands, lists changed files; with status sections on, also re-runs the "How to run" and "Setup" commands in `PROJECT_STATUS.md` that the thread touched or that are marked GUESSED; then refreshes the project card (a missing or refused card is reported and never stops the wrap-up) | end of a thread |
| `/kickoff:doctor [--repair] [--dry-run]` | OK/WARN/FAIL/INFO health check: status freshness, `CLAUDE.md` size, budgets, plugin set, stale plugin installs, risky permissions, absolute local paths in tracked files, a profile changed in the kit since the project was set up, missing companion plugins, `profile_lib.py` missing from `tools/`, and whether the contribution line is allowed for this project; card checks (schema, privacy rules, git-ignored, not stale) and hub path checks; it no longer stops when git is missing; `--repair` prunes stale install records | before work, after changes |
| `/kickoff:upgrade` | lists what it will change in an older project and acts after your yes; `--refresh-tools` replaces old tool copies after saving them to `.kickoff/backup/<date>/` | after updating the plugin |
| `/kickoff:plugins list\|on\|off\|find\|preset\|choose\|undo` | per-project plugin and skill switches; `undo` restores the backup of the last write only | any time |
| `/kickoff:audit` | read-only inventory of an existing project into `_audit/` | before kickoff on a folder that has files |
| `/kickoff:reindex` | rebuilds `INDEX.md` files and checks budgets; a subfolder with its own `.git` is left alone and named | before commit |
| `/kickoff:profiles` | lists profiles, families, aliases and the profiles you saved in `~/.claude/kickoff/profiles/` | choosing a profile |
| `/kickoff:new-profile` | drafts a profile from a finished project | after a project that could be reused |
| `/kickoff:undo` | removes what bootstrap created while it is unchanged (uses `.kickoff/before.json` and `manifest.json`); it refuses the whole run, and removes nothing, if `before.json` or `manifest.json` is a link, or if the manifest holds an absolute path, a `..` path or a path through a symlink or junction, or a path inside `.git`. It also removes `.git/hooks/pre-commit` when it is identical to the hook setup installs (any other or edited hook is kept) and does not read or remove secret files (`.env`, `.env.*`, `*.pem`, `*.key`, `secrets/`) | a setup went wrong |
| `/kickoff:trust` | shows the source and hash of a project's own `tools/build_index.py`; records the hash only after your yes (`--revoke` removes it) | before letting a project's own script run in reindex and wrap-up |
| `/kickoff:card` | writes `.kickoff/card.json` (state, phase, next steps, blockers, open questions) for tools that look across projects; no flag previews, `--apply` writes; refuses a card whose text matches its path, secret or e-mail patterns (they do not catch every one) | any time (wrap-up and checkpoint run it for you) |
| `/kickoff:siblings` | shows the cards of the projects listed in `.kickoff/siblings.json` (at most 50): state, phase, first next step, blocker and question counts, stale or fresh; read only, does not print the listed projects' folder paths, but a path written inside a card's text can appear | to see several projects at once |
| `/kickoff:idea2spec [status\|profile]` | checks that the separate idea2spec plugin is installed (if your kickoff config names its marketplace, shows the install command and runs it only after your yes); starts its idea-to-spec run when you ask; uses a READY spec (GO, GO (unaudited) or an explicit override) as the first draft of the kickoff brief; CLARIFY, KILL, PARK or a Gate B KILL stops there unless the spec is an override | before `/kickoff:kickoff` on a new idea |

## Command details


One block per command, in the order of the table. "Asks" means Claude waits for your answer.

### `/kickoff:kickoff`
- **When:** to start a project. A folder with files but no `_audit/` gets the audit first; a folder that already has `PROJECT_STATUS.md` is pointed to `/kickoff:resume`.
- **Arguments:** `<profile|custom>` (with none, you get a numbered list); `--dry-run` lists every file and plugin change and writes nothing; `--plan-only` drafts `PROJECT_BRIEF.md` and the open decisions, then stops.
- **Writes and asks:** folders, `tools/`, `CLAUDE.md`, `PROJECT_STATUS.md`, `DECISIONS.md`, `NEXT.md`, `REQUIREMENTS.md`, `.gitignore`, `.gitattributes` and `.kickoff/`; deny rules merged into `.claude/settings.json`; plugin choices in `.claude/settings.local.json`; in a git repository, a pre-commit hook that runs the project's `tools/build_index.py` and `tools/check_budgets.py`. The main files are shown before they are written. It asks about uncommitted changes, the brief, the plugin set, a guide, tracking fields, the Claude contribution line, the VS Code extensions file and each companion plugin install. A custom profile you name is also saved in `~/.claude/kickoff/profiles/`.
- **Skills:** `project-bootstrap` (and `project-audit` when files already exist).
- **Example:** `/kickoff:kickoff backend-go --dry-run`

### `/kickoff:bootstrap`
Alias of `/kickoff:kickoff`, for example `/kickoff:bootstrap unity`.

### `/kickoff:resume`
- **When:** at the start of a session.
- **Arguments:** none.
- **Writes and asks:** writes nothing. Reads `NEXT.md`, `PROJECT_STATUS.md` and the root `INDEX.md`, the plan if the project has one, and the hub inbox for a program hub member.
- **Pinned rules:** `NEXT.md` can start with a `**Pinned rules:**` section, at most 5 rules you approved. Resume repeats them; checkpoint and wrap-up are told to keep them word for word and to ask you before any change. They are reminders to Claude, not a lock.
- **Example:** `/kickoff:resume`

### `/kickoff:checkpoint`
- **When:** in the middle of a session, before `/clear`.
- **Arguments:** none.
- **Writes and asks:** writes without asking: `NEXT.md`, `PROJECT_STATUS.md`, plan step statuses if there is a plan, and the project card; `REQUIREMENTS.md` and `DECISIONS.md` only if something new was decided or asked. No reindex, no commit.
- **Example:** `/kickoff:checkpoint`

### `/kickoff:wrapup`
- **When:** at the end of a thread.
- **Arguments:** none.
- **Writes and asks:** updates knowledge documents, `PROJECT_STATUS.md`, `DECISIONS.md`, `NEXT.md`, `REQUIREMENTS.md`, the `INDEX.md` files, the plan, the project card and, for your corrections, `CLAUDE.md`; runs `guidebook update` if a guide is enabled. It runs the commands listed under "How to verify" in `CLAUDE.md`. It also re-runs the "How to run" and "Setup" commands in `PROJECT_STATUS.md` that this thread touched or that are marked GUESSED (copied from the project's own files). It follows `.kickoff/kit/WRAPUP_PROMPT.md` from the project when that file exists, so read it in a project you did not set up. It asks before writing a program hub message or raising a budget, and commits only if you ask.
- **Skill:** `wrap-up-thread`.
- **Example:** `/kickoff:wrapup`

### `/kickoff:doctor`
- **When:** to check a project's health.
- **Arguments:** `--repair` removes stale plugin install records; add `--dry-run` to only list them.
- **Writes and asks:** in a project with the kickoff tools, it rebuilds `INDEX.md` files and lists the ones it changed (also with `--dry-run`). With `--repair` it edits `~/.claude/plugins/installed_plugins.json` after saving a backup, without a further question.
- **Example:** `/kickoff:doctor --repair --dry-run`

### `/kickoff:upgrade`
- **When:** to bring an existing kickoff project up to the installed version.
- **Arguments:** `--profile NAME`, `--guide local`, `--fields none|fields|plan`, `--sections yes|no`, `--clarity yes|no`, `--refresh-tools`.
- **Writes and asks:** lists what it would do and writes only after your yes: missing files and folders, missing lines in `.gitignore` and `.gitattributes`, status sections, tracking fields, and the clarity rule in `CLAUDE.md` with `REQUIREMENTS.md` (on unless `--clarity no`). It can repoint old kit references in `CLAUDE.md` and refresh `.kickoff/kit/` copies you have not edited. `--refresh-tools` replaces the tool copies in `tools/` and saves the old ones in `.kickoff/backup/`. Then it runs the doctor.
- **Example:** `/kickoff:upgrade --fields plan`

### `/kickoff:plugins`
- **When:** to choose which plugins and skills are on in this project.
- **Arguments:** `list`, `on <names>`, `off <names>`, `find <term>`, `preset <profile> [--tier minimal|recommended|full]`, `choose`, `undo`.
- **Writes and asks:** writes `.claude/settings.local.json`, keeping a backup if the file already existed. `on`, `off` and `preset` show a dry run and then apply it unless you said not to. `choose` asks, then gives you one command to run yourself. `undo` restores that backup, so it reverses only the last write. Start a new session to apply.
- **Example:** `/kickoff:plugins preset unity --tier minimal`

### `/kickoff:audit`
- **When:** a project already has files and you want an inventory before setup.
- **Arguments:** `<profile>` (with none, you get a numbered list).
- **Writes and asks:** writes only in `_audit/`, ending with `_audit/SUMMARY.md` and a draft status file, then stops. Moves, renames and deletes nothing.
- **Skill:** `project-audit`.
- **Example:** `/kickoff:audit netsuite`

### `/kickoff:status`
- **When:** to see what is done, in progress, blocked and next.
- **Arguments:** none.
- **Writes and asks:** writes nothing. Reads `PROJECT_STATUS.md`, the root `INDEX.md` and the plan if there is one.
- **Example:** `/kickoff:status`

### `/kickoff:reindex`
- **When:** after adding or changing documents, or before a commit.
- **Arguments:** none.
- **Writes and asks:** rebuilds the `INDEX.md` files and checks the budgets. It then fixes violations without asking first: it writes missing summaries, splits or shortens long files and creates subfolders for crowded folders. It asks before raising a budget. A subfolder with its own `.git` is left alone, and the output says so.
- **Skill:** `index-and-budget`.
- **Example:** `/kickoff:reindex`

### `/kickoff:undo`
- **When:** to take back what setup created.
- **Arguments:** `--apply`; the list is still shown and confirmed first.
- **Writes and asks:** shows a dry run and asks. After your yes it removes the recorded files that are still unchanged and folders left empty, and `.git/hooks/pre-commit` if it is identical to the hook setup installs; any other or edited hook is kept and reported. Edited files are kept. Secret files (`.env`, `.env.*`, `*.pem`, `*.key`, `secrets/`) are never read or removed. Files that existed before setup are listed, not reverted. It refuses to run when `.kickoff/before.json` or `.kickoff/manifest.json` is a symlink, junction or hard link.
- **Example:** `/kickoff:undo`

### `/kickoff:trust`
- **When:** you want the project's own `tools/build_index.py` to run instead of the plugin's copy.
- **Arguments:** `--revoke` removes the approval.
- **Writes and asks:** shows the status, the file's hash and its source (for a long file, the parts that matter) and asks. Only after your yes it records the hash in `~/.claude/kickoff/trust.json`, outside the project. Reindex, wrap-up and the doctor then run that file; any edit to it removes the approval.
- **Example:** `/kickoff:trust`

### `/kickoff:card`
- **When:** to give tools that look across projects a short summary of this one.
- **Arguments:** `--apply` writes the card. `--schema 2` (or a `.kickoff/card_schema` file holding `2`) writes the schema 2 card instead (opt-in, see CHANGES.md).
- **Writes and asks:** without `--apply` it shows the card and asks whether to write it. Writing creates `.kickoff/card.json` and adds that path to `.gitignore`. No card is made without a plan or a `project_status` in `PROJECT_STATUS.md`, or if a text matches its path, secret or e-mail patterns. The patterns do not catch every one, so read the card before you share it.
- **Example:** `/kickoff:card --apply`

### `/kickoff:siblings`
- **When:** to see where your related projects stand.
- **Arguments:** `--json`.
- **Writes and asks:** writes nothing. Reads only the folders listed in `.kickoff/siblings.json`, for example `{"paths": ["../project-b"]}`: their card, their plan and the time of their last commit. You create that file yourself. It does not print the listed folders' paths, but it shows text from their cards, and a path written there can appear.
- **Example:** `/kickoff:siblings`

### `/kickoff:idea2spec`
- **When:** you start from a rough idea. Needs the separate idea2spec plugin.
- **Arguments:** `status` only shows the plugin state and your ideas; `<profile>` is the profile for the setup that follows.
- **Writes and asks:** the check writes nothing. It asks before installing the plugin and before starting its run. A spec is READY when its verdict is GO or GO (unaudited) and the decision file also says GO, or when it is an explicit override. A last Gate B verdict of KILL (the real test failed) is not READY; an explicit override spec stays READY. From a READY spec it drafts `PROJECT_BRIEF.md` and continues like `/kickoff:kickoff`.
- **Example:** `/kickoff:idea2spec status`

### `/kickoff:profiles`
- **When:** to pick a profile.
- **Arguments:** none.
- **Writes and asks:** writes nothing. Lists the built-in families, aliases and your saved profiles. It does not start a setup.
- **Example:** `/kickoff:profiles`

### `/kickoff:new-profile`
- **When:** a finished project has a layout you want to reuse.
- **Arguments:** `<name>` (lowercase letters, digits, hyphens), `--extends <main-profile>`.
- **Writes and asks:** shows a draft and asks about everything it could not find. After your yes it saves `~/.claude/kickoff/profiles/<name>/profile.md` and never overwrites an existing profile.
- **Example:** `/kickoff:new-profile data-tool --extends utility`

### Skill without a command
`trading-test-logger`: after a backtest or strategy test finishes, it writes a results file in `results/`, updates `PROJECT_STATUS.md` and reindexes (for the trading-research profile).

## Profiles and plugin sets
Built in, as families (a main profile plus secondaries that add only what differs; a secondary says `extends: <main>` and its tools merge with the main's):
- `backend` (secondaries `backend-go`, `backend-python`, `backend-rust`, `backend-node`; the old name `go-backend` is an alias of `backend-go`)
- `frontend` (`frontend-react`, `frontend-vue`)
- `data-research` (`trading-research` extends it)
- `utility` (`personal-utilities` extends it)
- stand-alone: `unity`, `netsuite`, `mobile-app`, `desktop-app`, `claude-plugin`, `custom`

Every profile has a plugin preset (`kit/presets/<profile>.json`, `{"keep": [...]}`), a `.gitignore` (`kit/gitignore/`) and a `## VS Code` section. Some also have a `## Companion plugins` section (see below). Plugin sets: **minimal** (only the always-keep list), **recommended** (the profile preset, default), **full** (keep all), or **select**. Everything else is turned off for that project only, in the git-ignored `.claude/settings.local.json`; `/kickoff:plugins undo` restores the previous state if the settings file existed before.

The always-keep list is only `kickoff`. To keep other plugins on in every project, put `{"keep": ["plugin-name"]}` in `~/.claude/kickoff/always.json` (per machine).

**Custom profile:** `/kickoff:kickoff custom` interviews you (at most 6 questions) and writes `.kickoff/profile.md` and `.kickoff/presets/custom.json`. Give it a name and it is also saved to `~/.claude/kickoff/profiles/<name>/` for reuse. Lookup order: project, user folder, plugin.

### Companion plugins
Some profiles list companion plugins: unity lists `unity` (Unity's own skills, third-party) and `unity-game-kit` (ours); frontend and desktop-app list `frontend-design`. They are third-party or separate plugins, optional and not endorsed or required by kickoff. Setup checks whether each is installed and offers the install command only after your yes for that plugin; nothing is installed automatically and kickoff works without them.

## Program hubs, cards and siblings (optional)
A program hub is a shared folder for the goals, decisions and messages of several projects. A member project lists its hubs in `.kickoff/programs.json` (`{"hubs": [{"path", "member"}]}`). With it, `/kickoff:resume` shows a "Program inbox" (open requests and decisions addressed to this project, read only), and `/kickoff:wrapup` asks first, then writes each answer or new item as a new file in `<hub>/messages/`; it never edits the hub's `program.json`, `DECISIONS.md` or `REQUIREMENTS.md`, or another member's files. Under profile `custom`, `programs.py hub-init` adds a hub's missing files and never creates or overwrites `program.json`. The contract is `kit/PROGRAMS_CONTRACT.md`. A project without `.kickoff/programs.json` sees no change.

The card (`.kickoff/card.json`, git-ignored) is a short summary of one project; its format is `kit/CARD_SCHEMA.md` (schema 1, the default). Schema 2 is opt-in: it adds `since`, `owner_actions` (shown as **Waiting on you:** in `NEXT.md`), `deadlines` and six wider path and secret patterns (`kit/CARD_SCHEMA_2.md`). To use it, write `2` into `.kickoff/card_schema` or run `card.py --schema 2`; the generator reads `git log` (read only) for `since`. `/kickoff:doctor` and `/kickoff:siblings` read both schemas. Existing projects need `/kickoff:upgrade` for the new wrap-up wording. `/kickoff:siblings` reads the cards of the projects you list.

## Plugin and skill switches by hand
`python tools/proj_toggle.py list|on|off <names>|find <term>|preset <profile> --tier <t>|pick|localize|undo` (add `--dry-run` to preview). A turned-off plugin is removed; a turned-off skill is blocked but still listed. Changes apply in a new session (terminal: `/reload-plugins`). `localize` moves older choices out of the shared `settings.json`. Not available in Cowork projects. We have not tested kickoff in Cowork or claude.ai.

## Skills (Claude picks them from your words)
project-bootstrap ("set up this project"), project-audit ("audit this project"), index-and-budget ("reindex", "check budgets"), wrap-up-thread ("wrap up", "hand over"), trading-test-logger (right after a backtest, trading-research profile).

## Optional guards (nothing runs by itself)
From 1.7.0 the plugin registers no Claude Code hooks. Three scripts in `kit/guards/` do what 1.6 ran as hooks, and 1.8.0 adds a fourth. They run only if you add them to your own Claude Code settings. The plugin's `GUIDE.md` ("Optional guards") shows how.

| script | event you add it to | does |
|---|---|---|
| `reindex_if_project.py` | Stop | rebuilds `INDEX.md` files after each turn when the folder has `PROJECT_STATUS.md` |
| `block_rm_rf.py` | PreToolUse (Bash, PowerShell) | blocks common recursive forced deletes such as `rm -rf`; Claude must show what would be deleted and get your yes |
| `block_claude_coauthor.py` | PreToolUse (Bash, PowerShell) | blocks commits and pull requests that add Claude co-author or "Generated with" lines, unless the project chose Yes at setup (`.kickoff/attribution.json`) |
| `compact_handoff.py` | PreCompact, and SessionStart with matcher `compact` | in a kickoff project, tells the compaction summary what to keep, then shows Claude `NEXT.md` and the git state again; writes no files, so checkpoint is still how you save |

Without the Stop guard, `/kickoff:reindex` and `/kickoff:wrapup` rebuild the `INDEX.md` files. They run the `build_index.py` bundled with the plugin; they run a project's own `tools/build_index.py` only after you trusted that exact file with `/kickoff:trust` (the hash is stored in `~/.claude/kickoff/trust.json`, outside the project; any edit to the file untrusts it; `--revoke` removes the record). `/kickoff:doctor` warns when your script differs from the plugin's copy and is not trusted. Two things still run the project's own copies: the git pre-commit hook that setup installs, and an older `.kickoff/kit/WRAPUP_PROMPT.md`. `KICKOFF_DISABLED_HOOKS=reindex,coauthor,rmrf,compact` turns off guards you added. To strip Claude lines without a guard, install `kit/tools/commit-msg.sample` as `.git/hooks/commit-msg`; `/kickoff:doctor` checks that git hook, not a guard in your settings.

## Agents (call by name: "use the verifier agent to check this")
| agent | tools | does |
|---|---|---|
| `verifier` | Read, Grep, Glob, Bash | runs the repo's build, test and lint commands from `CLAUDE.md` and reports PASS, FAIL or NOT VERIFIED with real output; edits nothing |
| `backtest-skeptic` | Read, Grep, Glob | reviews a backtest or ML result for look-ahead, leakage, missing fees, small samples and overfitting; proposes PASSED, DOUBTFUL or FAILED |
| `netsuite-engineer` | Read, Grep, Glob, Edit, Write, Bash | sandbox-first NetSuite scripts, searches and workflows, with documentation and a rollback plan; never touches production |

## Optional tracking
Tiers in `.kickoff/fields.json`: `none` (default), `fields` (status, deadline and next keys in frontmatter) and `plan` (adds a shared `.kickoff/plan.json` with phases, steps, planned and actual dates and priority). Choose with `/kickoff:upgrade --fields none|fields|plan`; fill the plan with `python tools/plan.py init --profile <p>`. `/kickoff:wrapup` records status and evidence through `plan.py`; planned dates, priority and structure are yours. `/kickoff:resume` and `/kickoff:status` read the live plan; `/kickoff:doctor` validates it and warns about late steps. An older tier name in `fields.json` is read as `fields` (or `plan` when the file has `"plan": true`). Contracts: `kit/FIELDS_CONTRACT.md` and `kit/PLAN_SCHEMA.md` in the kickoff repo.

## Clarity rule and status sections
`/kickoff:upgrade` appends one marked block to `CLAUDE.md` and creates `REQUIREMENTS.md`: when a phase starts, a requirement is added or anything new needs a decision, Claude asks first with a numbered brief (options, recommendation, question), waits for an answer per number and records what it changes. On by default; `--clarity no` opts out. It is advice to Claude, not a blocking hook. `--sections yes` adds How to run, Setup, Data and Troubleshooting to `PROJECT_STATUS.md`, pre-filled from the README and repo and marked GUESSED. Choices are kept in `.kickoff/options.json`.

## Safety built in
- Kickoff starts with `git status`: uncommitted work means commit (or confirm a backup) first.
- The starter `.claude/settings.json` denies reading `.env*`, `secrets/`, `*.pem` and `*.key`.
- `CLAUDE.md` gets "How to verify" (real build, test and lint commands found in the repo, never invented), "Never do in this repo" and "Mistakes Claude made before", and is capped at 200 lines.
- Wrap-up runs the verify commands and ends with 3 things to try next time.
- After a history rewrite: `python tools/fix_hashes.py --map FILE [--apply]` fixes hash references.
- The release archive of the plugin leaves out the maintainer's working files (`_audit/`, `.kickoff/`, `.github/`, status and decision files): they are `export-ignore` in `.gitattributes`; `kit/` ships.

## Optional guide
`/kickoff:kickoff` can ask "Build a plain-language guide? No / Local" and writes `.kickoff/guide.json`. If the guidebook plugin is installed (see [13](13-guidebook.md)), wrap-up refreshes the guide and doctor checks it. A guide failure never fails kickoff or wrap-up. If `guidebook` is not on PATH (guidebook 0.3.1 and later has no `bin/` folder), the doctor, setup and wrap-up use the installed plugin's `scripts/guidebook`, run with python.

## Normal flow
1. New folder: copy `kit/PROJECT_BRIEF.template.md` to `PROJECT_BRIEF.md` and fill it in (or let `/kickoff:kickoff` interview you).
2. Folder with files: `/kickoff:audit` first.
3. `/kickoff:kickoff <profile>`. After the profile is chosen, setup also offers (each after your yes, each optional): `.vscode/extensions.json` from the profile's VS Code section (merged, never overwritten, never installs anything); missing companion plugins (the install command runs only after you agree for that plugin); a plain-language guide; tracking fields; and the **Claude contribution line** question: "Add the Claude contribution line to commits and PRs? No (default) / Yes". Yes writes `.kickoff/attribution.json` and the `Git:` rule in `CLAUDE.md` (`python kit/tools/attribution.py <project> --set yes|no`); no git hook is installed; existing projects switch it by running that tool by hand (`/kickoff:upgrade` does not offer it).
4. Each thread: `/kickoff:resume` at the start, `/kickoff:wrapup` at the end.
5. Older projects: `/kickoff:upgrade` (dry run first). A project set up before 1.5.0 keeps its old rule in `CLAUDE.md` that runs its own `tools/` scripts, and an older `.kickoff/kit/WRAPUP_PROMPT.md` may not be refreshed: compare both by hand. Its `.kickoff/before.json` can hold hashes of secret files: delete it if you no longer need `undo`, and untrack it if git has it.

## Tests
`python kit/tools/smoke_test.py` scaffolds a throwaway project and runs every suite. Others in `kit/tools/`: `test_hooks.py`, `test_plan.py`, `test_safety.py`, `test_privacy.py`, `test_upgrade143.py`, `test_families.py`, and the linter `check_profiles.py`. Each exits 1 on any failure. The workflow in the kickoff repo runs the smoke test on Windows and Linux (it passed on both for commit 212262c; it does not ship with the plugin). Full change list: `CHANGES.md` in the kickoff repo.
