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
- Are there files init would overwrite (`AGENTS.md`, `CLAUDE.md`, `ROADMAP.md`,
  `STATUS.md`, `docs/`, `tickets/`)? Note them for step 4. Init never overwrites or
  deletes existing content.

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
   - `agentq`, if installed: prefix `agentq run -g heavy --`.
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
| `templates/ROADMAP.md` | `ROADMAP.md` |
| `templates/STATUS.md` | `STATUS.md` |

Also create the six ticket folders (`draft`, `open`, `in-progress`, `review`,
`needs-input`, `done`), `docs/features/`, `docs/research/` and `milestones/`, each with
a `.gitkeep` so git keeps the empty folder.

Write the roles under `[harness.<your harness>.roles]` in the config.

### 4. Wire up the agent instructions

- `AGENTS.md` is the one source of agent instructions. Append
  `templates/AGENTS-section.md` to it, or create it with that section.
- `CLAUDE.md` holds the single line `@AGENTS.md`. If a `CLAUDE.md` with other content
  exists, ask the human before moving that content into `AGENTS.md`.
- Where an existing file collides with a template (step 1), keep the existing file,
  and tell the human what `loop-spec` will need to reconcile.
- If the harness supports agent definitions with their own model, create one per role
  so the orchestrator can dispatch by name. See [`harnesses.md`](harnesses.md).

### 5. Commit

Run `git init` if needed. Commit the new files as one commit, "Set up the loop".

### 6. Hand over

Tell the human what was created, in a few lines, and that the next step is `loop-spec`
to fill the docs and the roadmap. Do not start it unasked.

## Done when

Every file in the step 3 table exists in the project, the config has no empty required
value the human was asked for, `AGENTS.md` points to `.loop/LOOP.md`, and the commit
exists.

## Refresh

When `.loop/` already exists, the human has updated this skill and wants the newer
rules and briefs. Replace `.loop/LOOP.md`, `.loop/roles/*.md`, `tickets/README.md`,
`tickets/TEMPLATE.md` and `docs/decisions/README.md` from the templates. Show the diff
first if any of them was edited in the project. Leave `.loop/config.toml`, `docs/`,
`ROADMAP.md`, `STATUS.md` and every ticket untouched; add to the config only keys that
are new in the template, with their defaults. Commit as "Refresh the loop".
