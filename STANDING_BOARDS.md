# Standing boards: `known_issues` and `security`

This file is referenced from `SKILL.md`. It holds the templates and conventions for the two boards
every project keeps besides its feature boards. `SKILL.md` has the rule that matters most, the
**log-as-you-find rule**; this file has everything needed to follow it.

| Board | Holds |
|---|---|
| `known_issues` | Defects found but not fixed in the current change: bugs, wrong results, drift between copies, dead code, stale tests, missing checks, product questions a page waits on |
| `security` | Vulnerabilities: missing authentication or authorization, injection (SQL, shell, path), XSS, CSRF, secrets in tracked files, data exposure, unsafe uploads, weak crypto |

A finding that is both (a wrong result that also leaks data) goes on `security`, with a one-line
cross-reference card on `known_issues` only if the defect side needs its own fix.

Both boards are ordinary boards in the sense of `SKILL.md` (own folder, `_issues/`, `_context.md`,
a row in `kanban/README.md`). What differs is the lanes, the card fields and the way cards
arrive: not planned up front, but logged one at a time while other work goes on.

---

## Lanes: by severity, no To Do

Open cards sit in a lane named for their severity. There is **no `To Do` or `Backlog` lane**.

```markdown
---

kanban-plugin: board

---

## Critical



## High



## Medium



## Low



## In Progress



## Done

**Complete**


%% kanban:settings
```
{"kanban-plugin":"board","lane-width":320}
```
%%
```

### Severity levels

| Level | `known_issues` | `security` |
|---|---|---|
| **Critical** | silent data loss or corruption; production down or unusable for everyone | exploitable without login; secrets or credentials exposed; remote code execution |
| **High** | a write that silently goes wrong; credentials in tracked code; a feature broken for a whole role; a go-live blocker | exploitable by a logged-in user beyond their role; injection behind a login; mass data exposure |
| **Medium** | a visible defect with a workaround; a control that does nothing; a decision a page waits on; costly repeats (paid API calls) | needs an unusual precondition or a privileged attacker; CSRF on a harmful action; missing rate limit |
| **Low** | cosmetic, misleading text, dead code, latent (nothing triggers it today), untested path, stale test data | defense in depth, hardening, information leaks of little value |

Rank by **impact if it happens, then how likely it is**. When unsure between two levels, pick the
higher one and say why on the card's `Severity` line; it is cheaper to lower a card later than to
miss it.

Inside a lane, order cards by the order of work (what to fix first on top), and keep the cards of
one group next to each other.

A card **moves lanes when its severity changes** (a new finding raises it, a partial fix lowers it):
move it and update its issue file's `**Severity:**` line in the same edit. Picking a card up moves it
to `In Progress` as usual; finishing it moves it to `Done`.

---

## Logging a finding

### 1. Is it already there?

Search the board file and its `_issues/` folder for the file name, function name or symptom
(`grep -ril <term> kanban/known_issues kanban/security`). If a card already covers it,
do not add a second one: append a `## Seen again YYYY-MM-DD` section to its issue file (what you saw,
where) and, if the new sighting changes the severity, move the card.

### 2. Number it

Cards are numbered `1.N`, continuing from the **highest number on that board, Done lane and
`_issues/` folder included**. Never reuse a number, not even of a merged or deleted card. The two
boards number independently (`known_issues 1.12` and `security 1.12` are different cards); name the
board whenever you cite a number from the other one.

### 3. Write the issue file

`kanban/<board>/<board>_issues/1.N-<kebab-title>.md`:

```markdown
# 1.N <Short title: what is wrong, where>

**Status:** To Do
**Severity:** HIGH (<one line: why this level>)
**Projects:** <repos / apps it hits>
**Found:** YYYY-MM-DD, <during what work: card, review, test run>

## What happens

<The symptom, concretely: who does what, what goes wrong. file:line references.>

## Cause

<What in the code makes it happen, if traced. "Not traced yet" is a valid answer.>

## Fix

<The fix if known, or the options and the decision it waits on.>
```

Rules for the content:

- **Enough to act on in a later session with no memory of this one**: file paths with line numbers,
  the function, the input that triggers it, how you verified it (read the code, ran it, a query).
- **Never quote a secret.** A leaked password or key is named by file and line, never copied.
- Say if it is **pre-existing** (not caused by the current change) or **caused by** the current one.
- Unverified suspicions are welcome: say "not verified" and what would verify it.

### 4. Add the card

Into the lane of its severity, near the top if it should be fixed first:

```markdown
- [ ] 1.N <Short title>
	<One line: projects, the gist, the decision it waits on if any>
	[[<board>_issues/1.N-<kebab-title>]]
```

### 5. Keep the index current

Update the board's row in `kanban/README.md` (`done / total`, the top open card) and, if the
finding came with a decision, the board's `_context.md`.

---

## Merging and grouping

Over time cards turn out to share a cause or a fix. When re-checking a board:

- **Merge** cards whose fix is one change: keep the lower-numbered (or wider) card, retitle it
  `... (holds 1.A, 1.B)`, and add a section listing each absorbed point with its current state. The
  absorbed card goes to `Done` as `- [x] 1.A <title>` with the line `Merged into 1.N (YYYY-MM-DD)`; its
  issue file gets `**Status:** Merged into 1.N (YYYY-MM-DD)` and stays as the detail.
- **Group** cards that belong together but are separate fixes (same page, same decision, same
  role): add a `**Group:** <name>, with 1.A, 1.B` line under the `Status` line of each issue file and
  keep the cards next to each other in their lane. A group can span lanes.
- **Re-check** a board now and then against the code: add a `## Check YYYY-MM-DD` section to each
  issue file with the verdict (still true / partly fixed / fixed) and the evidence, move fixed cards
  to `Done`, and narrow the title of partly fixed ones to what is left.

---

## Context files

Each standing board's `_context.md` follows the usual template (`example_board_context.md`). Its
**Feature Overview** says what the board holds (the table at the top of this file), and its
**Architecture & Decisions** records board-level conventions as they are agreed: which repos share
the board, routing rules between the two boards, the severity lanes, merges made in a review.
