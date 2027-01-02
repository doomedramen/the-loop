# Adopting a project that has its own ways

Use this when the project already has a ticket system, docs, a roadmap, or rules for
how agents and people work in it.

The human ran `loop-init` because they want this project to work the loop's way. So
**migrating to the loop's way is the recommended choice in every decision below**, and
you say so. One layout that every brief matches exactly is more dependable than a
project-specific mapping that each agent has to translate on every step. Keeping one
of the project's own ways is the exception, and it needs a reason from the short list
in "When to recommend keeping something".

Three things hold throughout:

- **Recommend the migration; let the human choose.** In every question, the migrate
  option comes first and is marked as recommended. The human can still pick otherwise.
- **Survey first, ask second, change last.** Nothing in the project is edited, moved or
  created until the human has answered.
- **One commit, easy to undo.** Everything adoption changes lands in the one "Set up
  the loop" commit, and you tell the human the command that reverts it. Files are moved
  with `git mv`, so history follows them and nothing is lost.

## When to recommend keeping something

Recommend keeping one of the project's own ways only when one of these is true, and
name which one when you ask:

- **Something outside this repository depends on it** and cannot be changed in the
  same commit: another repository that links to the tickets by path, a sync with an
  outside tracker, a published URL.
- **It guards against harm the loop knows nothing about**: a rule about hardware,
  security, licensing, money or a legal duty.

These are not reasons to keep something:

- **Size.** Converting five hundred tickets is mechanical work. Do it.
- **Tooling inside the repository.** A script, hook or CI job that checks the old
  format is updated in the same commit.
- **Habit.** "It has always been this way" is exactly what the human asked to change.
- **Your own caution.** The change is one revertable commit that the human approves
  after seeing a sample.

## 1. Survey

Read only. On a large repository, give this to a fresh agent and take its report.

- **Tickets**: where they live; the states and how a state is shown (folder, field,
  label); every frontmatter field and its allowed values; how a ticket is identified;
  how many tickets sit in each state; where finished tickets go; the document that
  states these rules; any script, hook or CI job that checks tickets.
- **Docs**: what exists and where; which documents answer "what is this for", "how is
  it built", "what must each feature do", "what was decided and why"; any rule about
  how docs are written or cited; what links to them from code and from other docs.
- **Rules for working here**: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and anything
  they point to. Sort each rule into one of two kinds:
  - *workflow*: branches, worktrees, merging, pushing, review, commit messages, how
    tickets and docs are handled. The loop has its own answer for each of these.
  - *project*: what the software must or must not do, and anything guarding hardware,
    security, licensing or money. The loop has no opinion on these.
- **Roadmap and status**: any document that orders future work or records what is
  built.
- **Checks**: hooks and CI jobs, and which of them would be affected by moved tickets
  or docs.
- **Outside dependencies**: anything outside this repository that refers to its
  tickets or docs by path.

## 2. Show the human the migration

One short table, before any question: what the project has now, and what it becomes.
For example:

| Area | Now | After migration |
|---|---|---|
| Ticket states | `open`, `in-progress`, `needs-review`, `done` | `draft`, `open`, `in-progress`, `review`, `needs-input`, `done`; `needs-review` becomes `draft` |
| Priority | `low`, `medium`, `high` | `P3`, `P2`, `P1` |
| Architecture doc | `DESIGN.md` | `docs/architecture.md`, 41 links updated |
| Merging | pull requests | the loop's merger, fast-forward to `main` |
| Ticket lint script | checks the old fields | updated to check the new ones |

Then list, separately, anything you would keep and the reason from the list above.

## 3. Decide

Start with one question, with these options in this order:

1. **Migrate everything to the loop's way** (recommended). Keep only the items you
   listed with a reason.
2. **Decide area by area.**
3. **Keep the project's ways and map the loop onto them.**

Use the harness's question tool if it has one, with option 1 marked as recommended.

- On **1**: go to "Migrating", and ask only "Existing tickets" below.
- On **2**: ask each area in turn. In each, the migrate option is first and
  recommended unless a reason from the list applies to that area.
- On **3**: go to "Mapping". Do not argue the point, but say once what it costs: every
  agent translates names on every step, which is the less dependable setup.

### The areas

- **Tickets**: migrate to the loop's folders, fields and filename scheme
  (recommended), or map.
- **Docs**: move into the loop's layout under `docs/` with every link updated
  (recommended), or leave in place and index.
- **Workflow rules**: replace with the loop's rules (recommended), or keep the
  project's. Project rules are never part of this question: they always stay.
- **Roadmap and status**: convert to the loop's `ROADMAP.md` and `STATUS.md`
  (recommended), or keep and map.

### Existing tickets: may the loop work them?

Always ask this one; it is about trust in the backlog, not about layout.

- all open tickets, as they are (recommended when the backlog is current);
- none yet: they go to `draft/`, and the human promotes the ones they want
  (recommended when many tickets are old or nobody has reviewed them recently);
- only those the human assigns to the first milestone during `loop-spec`.

## Migrating

Show before you convert. For tickets and for docs, convert two real examples first and
show the human the before and after. Carry on with the rest once they approve.

- **Tickets.** Move every ticket into the loop's folder for its state, rename it to
  the loop's filename scheme, and rewrite its frontmatter to the loop's fields,
  translating values (`high` to `P1`). Keep the whole body. Where the old system had a
  field the loop lacks, keep its value as a line under `## Notes`. Leave `milestone`
  empty where it cannot be known yet; `loop-spec` assigns it. Replace the old ticket
  rules document with the loop's `tickets/README.md`.
- **Docs.** Move each document to its place in the loop's layout: what the project is
  for into `docs/goals.md`, how it is built into `docs/architecture.md`, each feature
  into `docs/features/`, each decision into `docs/decisions/` in the loop's record
  format. Update every link and citation that pointed at the old location, in code and
  in docs. A document that fits nowhere stays where it is and gets a row in the map in
  `docs/README.md`.
- **Workflow rules.** Remove the superseded workflow rules from `AGENTS.md` and the
  files it points to, so that two sets of rules do not contradict each other, and add
  the loop's section. Leave every project rule where it is. Show the human the diff of
  `AGENTS.md` before the commit.
- **Roadmap and status.** Rewrite the roadmap in the loop's shape, carrying its content
  over as draft milestones for `loop-spec` to confirm with the human. Move "what is
  built" into the loop's `STATUS.md`.
- **Tooling.** Update each script, hook and CI job that reads the old ticket or doc
  layout so that it reads the new one. Run it afterwards. Never bypass a hook; if one
  cannot be made to pass, stop and tell the human.
- **Anything kept**, and every choice made, is recorded in `.loop/local.md`.

## Mapping

For an area the human chose to keep. The project's layout and names stay, and
`.loop/local.md` records what each of the loop's names means here. Every agent reads
that file straight after `.loop/LOOP.md`, and it wins where they disagree (rule L15).

- **Ticket states.** For each loop state (`draft`, `open`, `in-progress`, `review`,
  `needs-input`, `done`): which existing state stands for it. A loop state with no
  counterpart gets a new folder or value, named in the project's own style.
- **Ticket fields.** For each loop field (`milestone`, `priority`, `area`, `raised-by`,
  `owner`, `branch`, `rejections`, `max-rejections`, `blocked-by`): the existing field
  that carries it and how its values translate. A field with no counterpart is added to a
  ticket when the loop first touches it.
- **Docs.** The map in `local.md` points each of the loop's doc names at the project's
  file. The loop adds only what is missing, such as `docs/knowledge.md` and the
  decision procedure.
- **Workflow rules.** Each kept rule is written in `local.md` with the loop rule or
  brief it replaces. A kept rule the loop cannot work under at all (for example
  "agents never commit") is a stop: tell the human plainly and set nothing up until
  they decide.
- Where an existing file is kept in a place a loop template would go, put the loop's
  version in `.loop/` (the loop's ticket rules become `.loop/tickets.md`) and record
  the location in `local.md`.

## 4. Apply

1. Carry out the migration, the mapping, or both, as decided.
2. Write `.loop/local.md` from `templates/local.md`. After a full migration it holds
   only the kept items and "Decided at adoption". Leave out sections with nothing in
   them.
3. Do step 3 of the main skill for everything not already in place.
4. Run the project's checks and its updated tooling. They must pass before the commit.
5. After the commit, tell the human the one command that undoes all of it:
   `git revert <hash>`.

## Done when

The human has answered the first question and every question that followed from it;
each choice is recorded in `.loop/local.md`; for every migrated area, nothing of the
old layout remains and no link points at an old location; for every kept area,
`local.md` maps it; the checks pass; and you have opened three tickets and worked out
each one's state, priority and milestone from the loop's ticket rules, with `local.md`
only where an area was kept.
