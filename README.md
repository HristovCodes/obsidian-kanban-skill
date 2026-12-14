# obsidian-kanban-skill

A portable Claude Code skill for managing Kanban boards as markdown files in any project.

## What this does

Teaches Claude how to create and maintain Kanban boards inside a project-local `kanban/` folder. Each board gets its own subfolder holding the board file, per-card issue specs, and a persistent context/memory file, with a `kanban/README.md` index across all boards.

The boards are plain markdown. They read cleanly in any editor and render as interactive drag-and-drop boards in Obsidian when the `obsidian-kanban` plugin is installed. No build step, no runtime dependencies — just files on disk.

## Key features

- **Plain-markdown boards** — `## ` lane headings and `- [ ] ` / `- [x] ` cards work in any editor.
- **One folder per board** — everything for a feature lives under `<project_root>/kanban/<board_name>/`.
- **Board index** — `kanban/README.md` gives a one-screen view of every board: status, `done / total`, and what's next.
- **Issue-spec files** — full implementation detail lives in linked spec files, so cards stay compact.
- **Standing `known_issues` and `security` boards** - created on first use, their open cards sorted into `Critical`, `High`, `Medium` and `Low` lanes. Any issue Claude notices while working and does not fix in the current change is logged there the moment it is found, so nothing is lost between sessions (`STANDING_BOARDS.md`).
- **Optional orchestrated workflow** - on first use the skill offers to add a board workflow to your `CLAUDE.md`: Claude orchestrates sub-agents phase by phase, has each phase independently reviewed, fixes Critical and High findings before every commit, and works until the board, phase or card you asked for is done.
- **Persistent context memory** — each board carries a companion `_context.md` that survives across Claude sessions, preserving architecture decisions, key files, and task history.
- **Nothing copied into your repo** — the example board and the full plugin reference stay inside the skill folder and are read from there; only `kanban/` and its boards land in the project.
- **No binaries shipped** — the Obsidian plugin itself is installed through Obsidian's UI, keeping the skill lightweight and version-flexible.

## Installation

Pick one of the two placements below. Both work; per-project keeps the skill versioned with the codebase, user-global makes it available everywhere.

**Per-project** (auto-picked-up by Claude Code for that project):

```bash
git clone https://github.com/HristovCodes/obsidian-kanban-skill.git \
  <project_root>/.claude/skills/obsidian-kanban
```

**User-global** (available in every project):

```bash
git clone https://github.com/HristovCodes/obsidian-kanban-skill.git \
  ~/.claude/skills/obsidian-kanban
```

Alternatively, clone the repo anywhere and point Claude Code at it with your usual skill-discovery configuration.

## Usage

Ask Claude to work with a Kanban board in your project:

```
Create a kanban board for the auth rewrite with lanes for Backlog, In Progress, and Done.
```

```
Move the "Add password reset" card to Done and log the result in the context file.
```

On every invocation Claude checks five things: `kanban/`, `kanban/README.md`, a Kanban section in the project's `CLAUDE.md`, `kanban/.obsidian/`, and the standing boards `kanban/known_issues/` and `kanban/security/` (with the issue-logging rule in `CLAUDE.md`). If any is missing it reads `SETUP.md` and bootstraps just the missing pieces. Once they exist, bootstrap is skipped and it goes straight to board work.

Registering the skill in your project's `CLAUDE.md` is part of that bootstrap — after it, future sessions load the skill automatically instead of inventing their own board format.

## Optional: the orchestrated board workflow

The first bootstrap ends with one question: should board work run as an orchestrated loop? Say yes
and a `### Working a board` block is added to the Kanban section of your `CLAUDE.md` (the text is in
`SETUP.md` Step 7). From then on, Claude works a board like this:

1. Sub-agents implement the phase (or card); Claude plans, briefs and coordinates.
2. A fresh reviewer that has not seen the implementers' reasoning reviews the result.
3. Critical and High findings are fixed and re-reviewed; smaller findings that belong to the feature
   are fixed too; everything else is logged on `known_issues` or `security`.
4. Claude commits (never pushes), updates the board, and moves on.

What you ask for decides where it stops:

| You ask for | Claude stops when |
|-------------|-------------------|
| the board | every phase is done, then gives a board summary |
| one phase | that phase is committed, then reports |
| one card | that card is committed, then reports |

Say no and nothing changes: the skill works the same without it. You can add it later by asking
Claude for "the orchestrated board workflow", and edit the block freely, for example to name your
own reviewer agents or pre-commit steps.

## Obsidian is optional

The board files are plain markdown and render correctly in any editor. Obsidian with the `obsidian-kanban` plugin just adds an interactive drag-and-drop view on top of the same files. If no one on the team uses Obsidian, the `.md` files still work as a lightweight task tracker on their own.

## Installing the Obsidian plugin (optional)

Only needed for the interactive Kanban view.

1. Install Obsidian from <https://obsidian.md>.
2. Open Obsidian → **Open folder as vault** → select `<project_root>/kanban/`.
3. **Settings → Community plugins**. If this is your first time, click **Turn on community plugins** and accept the warning.
4. Click **Browse**, search for **Kanban** by **mgmeyers**, click **Install**, then **Enable**.
5. Reopen any `.md` file with `kanban-plugin: board` in its frontmatter — it renders as an interactive board.

The `.obsidian/community-plugins.json` copied into `kanban/` during bootstrap already lists the plugin as enabled, so it activates automatically once installed through the UI.

## Repository layout

| Path | Purpose |
|------|---------|
| `SKILL.md` | The skill Claude loads — board format rules, conventions, critical rules, common mistakes, and references. |
| `SETUP.md` | Bootstrap instructions, run when a project is missing `kanban/`, the board index, the `CLAUDE.md` section, or the vault config; also holds the optional orchestrated-workflow block it offers once (Step 7). Referenced from `SKILL.md`. |
| `CLAUDE.md` | Maintainer guidance for editing this skill repo itself. |
| `README.md` | This file — human-facing overview and plugin install instructions. |
| `example_board/` | A working example board folder: `example_board.md`, `example_board_context.md`, and `example_board_issues/`. Read-only reference demonstrating the one-folder-per-board convention — Claude reads it here rather than copying it into your project. |
| `.obsidian/` | Minimal Obsidian vault config, copied into `kanban/` at bootstrap (no plugin binaries — install via UI). |
| `kanban-guides/` | Full obsidian-kanban plugin reference: how-to guides, FAQs, and settings docs. Read from here, not copied. |

## Conventions the skill enforces

- Board folders, board files, issue folders, and context files use `snake_case` and share the same `<board_name>` stem; issue files use `{number}-{kebab-case-title}.md`.
- Each board lives in its own `<project_root>/kanban/<board_name>/` folder with a matching `<board_name>_issues/` subfolder and a `<board_name>_context.md` companion file — never loose in `kanban/`.
- `kanban/README.md` stays a one-screen index; detail belongs in each board's `_context.md`.
- Cards stay small on the board (title + one-line summary + `[[issue_link]]`); full detail lives in the linked issue file.
- The `_context.md` file is persistent memory — read at session start, updated after every completed task.

Full details live in [`SKILL.md`](./SKILL.md).

## License

MIT — use it, modify it, share it.
