# SETUP — Bootstrap Kanban Boards in a New Project

This file is referenced from `SKILL.md`. Follow it end-to-end the first time this skill is used in a project. After running through these steps the project has a `kanban/` directory ready to hold boards, a board index, a Kanban section in its `CLAUDE.md`, and (optionally) an Obsidian vault config so the boards render as interactive boards.

## When to use this file

`SKILL.md` instructs Claude to check four things before doing board work. Run this bootstrap if **any** of them is missing:

1. `<project_root>/kanban/` — the boards directory
2. `<project_root>/kanban/README.md` — the cross-board index
3. A Kanban section in `<project_root>/CLAUDE.md`
4. `<project_root>/kanban/.obsidian/` — the vault config (optional but bootstrapped by default)

Only the missing pieces need creating — the steps below are individually skippable. If all four exist, bootstrap is done; return to `SKILL.md`.

## Assumptions

- `<project_root>` is the directory containing `.claude/` — equivalently the git repository root.
- `<skill_dir>` is where this skill lives: usually `<project_root>/.claude/skills/obsidian-kanban/`, or `~/.claude/skills/obsidian-kanban/` for a user-global install, or a standalone clone.

**The example board and the plugin guides are not copied into the project.** They stay in `<skill_dir>` as read-only reference material and are read from there. Only the four items above are created inside the project.

## Step 1 — Create the `kanban/` directory

```bash
mkdir -p <project_root>/kanban
```

Boards go in per-board subfolders inside it (`kanban/<board_name>/`), never loose. The board folders themselves are created when a board is created — this step only makes the parent.

## Step 2 — Copy the Obsidian vault config

Copy the `.obsidian/` folder from the skill directory into `kanban/`. It is the minimum configuration Obsidian needs to treat `kanban/` as a vault with the kanban plugin enabled.

```bash
cp -r <skill_dir>/.obsidian <project_root>/kanban/.obsidian
```

What each file does:

| File | Purpose |
|------|---------|
| `community-plugins.json` | Declares `obsidian-kanban` as an enabled community plugin |
| `core-plugins.json` | Standard Obsidian core plugin toggles (file explorer, search, etc.) |
| `appearance.json` | Dark theme with a lime-green accent (`#85f55c`) — safe to customize |
| `app.json` | Empty placeholder required by Obsidian |

Note: the plugin binaries (`plugins/obsidian-kanban/main.js`, `styles.css`, `manifest.json`) are **not** included. The user installs them through Obsidian's Community Plugins browser — see `README.md` for the UI steps. Boards work as plain markdown without them.

This step is optional in the strict sense — nothing breaks without it — but do it by default so the vault is ready if anyone opens the folder in Obsidian.

## Step 3 — Create the board index

Create `<project_root>/kanban/README.md`. It is a one-screen index of every board, so a session can get cross-board context without opening each board file. Keep it short: detail belongs in each board's `<board_name>_context.md`, never here.

Use this as the starting content (the table is empty until the first board exists):

```markdown
# Kanban Boards

Boards for this project. Each board lives in its own folder: `<board_name>/<board_name>.md`,
with `<board_name>_issues/` for per-card specs and `<board_name>_context.md` for feature memory.

| Board | Status | Done / Total | Next up |
|---|---|---|---|
| _no boards yet_ | | | |

## Loose files

_none_

_Last updated: YYYY-MM-DD_
```

Once boards exist, each row links to the board file and carries a one-word status (`planned`, `in progress`, `shipped`, `abandoned`), a `done / total` card count, and the next actionable card. Add 3-5 lines under the table per board saying what the feature is and where it stands. The "Loose files" section lists anything in `kanban/` that is not a board folder.

Refresh the `_Last updated:_` line on every edit.

## Step 4 — Register the skill in the project's `CLAUDE.md`

So the user does not have to invoke this skill manually every session, append a Kanban section to `<project_root>/CLAUDE.md`. This teaches future sessions that the skill exists and where boards live — without it they will improvise a format.

- If `<project_root>/CLAUDE.md` does not exist, mention that to the user rather than creating one just for this.
- If it exists, append the block below to the end — do not overwrite existing content.
- If a Kanban section is already present, leave it alone — do not reword it.
- Use the text below verbatim. `<board_name>` stays a placeholder; adjust the board path only if the project stores boards somewhere unusual.

````markdown
## Kanban Boards, Planning and Task Tracking

Anything involving planning a task into phases/issues/sub-issues, creating or editing a board,
picking up or completing a task, or the per-feature context files is covered by the
**`obsidian-kanban` skill** (`.claude/skills/obsidian-kanban/SKILL.md`). **Load it first** and
follow it — do not improvise the format.

Boards live at the project root in `kanban/`, one folder per board:

```
kanban/<board_name>/
├── <board_name>.md            board (compact cards linking to issue files)
├── <board_name>_issues/*.md   full implementation spec per card
└── <board_name>_context.md    persistent feature memory, read it at session start
```

`kanban/README.md` is the one-screen index of all boards (status, done/total, next up).
Read it for quick cross-board context, and keep it up to date when board state changes.

The skill covers the board file format, card syntax, snake_case naming, the pick-up/complete
workflow, and the context file template.
````

Do this **before** creating or editing any board, so the note lands even if the board work is later abandoned. After inserting, tell the user `CLAUDE.md` was updated so future sessions load the skill automatically.

## Step 5 — Tell the user about the optional Obsidian plugin install

After bootstrap, inform the user:

> `kanban/` is set up. The `.md` board format works as plain markdown and is fully usable without Obsidian. If you want the interactive Kanban view, install the obsidian-kanban plugin in Obsidian — the install steps are in `<skill_dir>/README.md`.

Do **not** attempt to install the Obsidian plugin programmatically — it is a UI-driven install handled by the user.

## Verification

After running all steps, the project root should look like this (board folders appear as boards are created):

```
<project_root>/
├── CLAUDE.md                      ← now contains a Kanban section
└── kanban/
    ├── .obsidian/
    │   ├── app.json
    │   ├── appearance.json
    │   ├── community-plugins.json
    │   └── core-plugins.json
    ├── README.md                  ← board index
    └── <board_name>/              ← created later, one folder per board
        ├── <board_name>.md
        ├── <board_name>_issues/
        └── <board_name>_context.md
```

Quick checks:

- `<project_root>/kanban/README.md` exists and has the board table plus a `_Last updated:_` line.
- `<project_root>/CLAUDE.md` contains a heading mentioning Kanban.
- `<project_root>/kanban/.obsidian/community-plugins.json` exists and contains `"obsidian-kanban"`.
- The example board and `kanban-guides/` were **not** copied into the project — they are read from `<skill_dir>`.

Once these pass, bootstrap is complete. Return to `SKILL.md` and proceed with the user's original board request.
