---
name: loop-init
description: >
  Set up the loop in a project: the tickets folders, living docs, roadmap, config and
  role briefs that let agents build the project ticket by ticket. Use when the user
  says "/loop-init", asks to set up or install the loop in a project, or asks to
  refresh a project's loop files after updating this skill.
---

# Loop init

Set a project up for the loop. The loop is a way of building a project with agents: an
orchestrator dispatches fresh agents to work tickets against living docs, and the human
reviews at each milestone. Init creates the files that hold all of that inside the
project, so the project carries its own method and any harness can run it.

Init sets up the skeleton only. Filling the docs and the roadmap is `loop-spec`.
Running the work is `loop-run`.

## Steps

### 1. Look at what is there

- Is this a git repository? If not, it will become one in step 5.
- Is there code already? Then `kind` is `existing`; otherwise `new`.
- Is `.loop/` already there? Then this is a **refresh**: go to "Refresh" below.
- Does the project have its own ways already: a ticket system, docs, a roadmap or
  status document, or rules for working in it (`AGENTS.md`, `CLAUDE.md`,
  `CONTRIBUTING.md`)? Then this is an **adoption**: follow
  [`adoption.md`](adoption.md) now, before step 2. It surveys what is there and
  recommends migrating it to the loop's way. The human chooses, and nothing changes
  until they have.
- Outside what the human approves in an adoption, init leaves existing content as it
  is.

### 2. Ask the setup questions

Ask one at a time, in plain words, each with a recommended answer. Find what you can
yourself first (a `package.json`, a `Makefile`, a `Cargo.toml`) and offer it as the
recommendation, so the human confirms more than they type.

1. **Checks**: the commands for build, test and lint. Any may be empty.
2. **Run**: the command that starts the project so a person can look at it.
3. **Heavy commands**: which of those must not run twice at once on this machine
   (running a game, a long test suite, anything that uses the GPU).
4. **Queue**: how heavy commands are kept from overlapping. Check which queue tools
   are installed.
   - [`qrun`](https://github.com/doomedramen/qrun), if installed: prefix
     `qrun run -g heavy --`.
   - `pueue`, if installed or the human prefers a standard tool: build the prefix from
     `pueue add --help` so that it waits for the job and returns its output.
   - Neither: suggest installing `pueue`. If the human declines, set `queue = "none"`;
     the loop then runs one implementer at a time.
5. **Parallel implementers**: how many at once. Recommend 2 with a queue, 1 without.
6. **Push**: push `main` after each merge? Default yes. Skip if there is no remote.
7. **Human review of tickets**: default no (a reviewer agent's approval closes a
   ticket).
8. **Pause at each milestone** for the human's sign-off: default yes.
9. **Capture**: which tools this harness has for showing work (browser screenshots,
   screen recording, a simulator, audio capture). List what you find and confirm.
10. **Models**: for each of the five roles, a model and an effort level. Follow
    "Choosing models" in [`templates/roles/README.md`](templates/roles/README.md).

### 3. Write the files

Copy each template into the project, then fill in the answers.

| Template | Goes to |
|---|---|
| `templates/LOOP.md` | `.loop/LOOP.md` |
| `templates/config.toml` | `.loop/config.toml` |
| `templates/roles/*.md` | `.loop/roles/` |
| `templates/tickets-README.md` | `tickets/README.md` |
| `templates/ticket-TEMPLATE.md` | `tickets/TEMPLATE.md` |
| `templates/docs-README.md` | `docs/README.md` |
| `templates/decisions-README.md` | `docs/decisions/README.md` |
| `templates/research-README.md` | `docs/research/README.md` |
| `templates/ROADMAP.md` | `ROADMAP.md` |
| `templates/STATUS.md` | `STATUS.md` |

Also create:

- the six ticket folders (`draft`, `open`, `in-progress`, `review`, `needs-input`,
  `done`), `docs/features/`, `docs/research/`, `docs/assets/` and `milestones/`, each
  with a `.gitkeep` so git keeps the empty folder;
- `.loop/state.toml` holding the single line `turn = 0`;
- two lines in `.gitignore`: `.loop/worktrees/` and `.loop/state.toml`. Worktrees and
  the turn counter are local to this machine.

Write the roles under `[harness.<your harness>.roles]` in the config.

### 4. Wire up the agent instructions

- `AGENTS.md` is the one source of agent instructions. Append
  `templates/AGENTS-section.md` to it, or create it with that section.
- `CLAUDE.md` holds the single line `@AGENTS.md`. If a `CLAUDE.md` with other content
  exists, ask the human before moving that content into `AGENTS.md`.
- Where an existing file sits where a template goes, the adoption has already settled
  it: migrated content is in the loop's file, and a kept file is recorded in
  `.loop/local.md` with the loop's version beside it in `.loop/`.
- If the harness supports agent definitions with their own model, create one per role
  so the orchestrator can dispatch by name. See [`harnesses.md`](harnesses.md).

### 5. Commit

Run `git init` if needed. Commit the new files as one commit, "Set up the loop".

### 6. Hand over

Tell the human what was created, in a few lines, and that the next step is `loop-spec`
to fill the docs and the roadmap. Do not start it unasked.

## Done when

Every file and folder named in step 3 exists in the project, `git status` shows
`.loop/worktrees/` and `.loop/state.toml` as ignored, the config has no empty value for
a question the human answered, `AGENTS.md` points to `.loop/LOOP.md`, the commit
exists, and, for an adoption, the "Done when" of `adoption.md` holds.

## Refresh

When `.loop/` already exists, the human has updated this skill and wants the newer
rules and briefs. Replace `.loop/LOOP.md`, `.loop/roles/*.md`, `tickets/README.md`,
`tickets/TEMPLATE.md` and `docs/decisions/README.md` from the templates. Show the diff
first if any of them was edited in the project. A brief that is new in the templates is
added by the same copy.

`.loop/local.md` is the project's own and is never touched by a refresh. Where it maps
one of the files above to another location, refresh the file at that location.

Files that hold the project's own content are never replaced. Bring them up to date by
adding only what is missing:

- `AGENTS.md`: replace the `## The loop` section with `templates/AGENTS-section.md`.
  Leave the rest of the file alone.
- `.loop/config.toml`: keys that are new in the template, with their defaults. If
  `[heavy]` still names `agentq`, the old name of `qrun`: once `qrun` is installed,
  change `queue` and the start of `prefix` to `qrun`. Until then leave them.
- `docs/README.md`: rows of the template's "Map" table that the project's table lacks.
- `docs/research/README.md`: if it is missing, create it from the template and tell the
  human it holds the research agenda, with two starting tracks for them to edit. If
  it exists, leave it alone: the agenda is the human's.
- `ROADMAP.md`: a `Planned` line on each milestone that has none. Set it to `not yet`
  if the milestone has no tickets, otherwise to the date of its oldest ticket.
- `STATUS.md`: if "Waiting on you" holds a list, replace that section with the
  template's, which points at the folders.
- Folders and `.gitignore` lines from step 3 that do not exist yet, and
  `.loop/state.toml` if it is missing.

Leave everything else in `docs/`, `ROADMAP.md`, `STATUS.md` and every ticket untouched.
Commit as "Refresh the loop".
