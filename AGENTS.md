# AGENTS.md: working on the loop

This repository is the loop itself: three agent skills published through
[skills.sh](https://skills.sh). It contains no application code. The product is the
wording of the skill and template files, so treat every edit as a change in behaviour
for every project that uses the loop.

## Layout

- `skills/<name>/SKILL.md`: one skill per folder. This is the layout skills.sh
  discovers; keep it flat.
- `skills/loop-init/adoption.md`: how `loop-init` moves a project that already has its
  own tickets, docs and rules over to the loop's way.
- `skills/loop-init/templates/`: the files `loop-init` copies into a project. These are
  the single source of the method (the rules, the ticket format, the role briefs).
- `README.md`: for people deciding whether to use the loop.

## Rules for this repository

- **Agent-neutral.** The skills must work in any harness that reads `AGENTS.md` and
  supports skills. Describe actions in plain terms ("start a fresh agent", "ask the
  human"), never by one harness's tool names. Harness-specific detail goes only in
  `skills/loop-init/harnesses.md`.
- **No model versions, anywhere.** Name a model by family only, and only in
  `templates/roles/README.md` (the suggested defaults) and `harnesses.md`. Nothing in
  a skill may need editing when a new model version ships.
- **Frontmatter is `name` and `description` only.** `name` is lowercase with hyphens
  and equals the folder name. The description says what the skill does and when to use
  it.
- **Each skill folder stands alone.** skills.sh installs skill folders one by one, so a
  skill may link only to files inside its own folder. Anything two skills need is
  copied into the project by `loop-init` and read from there (`.loop/`).
- **One fact, one place.** A rule of the method lives in one template. Skills and the
  README point to it or summarise it; they do not restate its detail.
- **Rule IDs are permanent.** The `L` rules in `templates/LOOP.md` are cited by
  projects in the wild. Add new IDs at the end; never renumber or reuse one. A rule's
  wording may be made more exact, but not changed to mean something else.
- **One truth for ticket state.** Rule L14 says a ticket's folder and frontmatter
  change on `main` only. Every brief in `templates/roles/` must agree with it: before
  you let a role move a ticket, check who else can move the same ticket at that moment.
- **Migration is the default; mapping is the exception.** A project being adopted is
  moved to the loop's layout, and `adoption.md` must keep recommending that. Rule L15
  and `.loop/local.md` exist for what the human chooses to keep. So a brief may name
  `tickets/needs-input/` or `docs/goals.md` directly, but must never depend on
  something `local.md` cannot remap. A new state, field or file the briefs rely on gets
  a row in `templates/local.md` in the same commit.
- **State the wanted behaviour.** Write what the agent should do. Use a prohibition
  only for a hard limit, and pair it with what to do instead.
- **A template change needs a refresh path.** Projects already set up get the change
  through `loop-init`'s "Refresh" section. If a change needs more than replacing the
  file (a new config key, a new folder), update that section in the same commit.

## Checking a change

```sh
npx skills add . --list
```

It must list exactly `loop-init`, `loop-spec` and `loop-run`. Then read the changed
file once as the agent that will receive it, with no other context: every path it
names must exist, and every step must end in something checkable.
