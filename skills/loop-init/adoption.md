# Adopting a project that has its own ways

Use this when the project already has a ticket system, docs, a roadmap, or rules for
how agents and people work in it. The loop must fit around what is there. The human
built those ways for reasons you cannot see from the files.

Three principles hold throughout:

- **The project's ways stay** unless the human chooses to change them.
- **Survey first, ask second, change last.** Nothing in the project is edited, moved or
  created until the human has answered every decision below.
- **One commit, easy to undo.** Everything adoption changes lands in the one "Set up
  the loop" commit, and you tell the human the command that reverts it.

The outcome is `.loop/local.md`: the record of where this project keeps things and
where its rules differ from the loop's. Every agent reads it straight after
`.loop/LOOP.md`, and it wins where they disagree (rule L15). So the loop's briefs keep
using the loop's own names, and `local.md` says what each is called here.

## 1. Survey

Read only. On a large repository, give this to a fresh agent and take its report.

- **Tickets**: where they live; the states and how a state is shown (folder, field,
  label); every frontmatter field and its allowed values; how a ticket is identified;
  how many tickets sit in each state; where finished tickets go; the document that
  states these rules; any script, hook or CI job that checks tickets.
- **Docs**: what exists and where; which documents answer "what is this for", "how is
  it built", "what must each feature do", "what was decided and why"; any rule about
  how docs are written or cited.
- **Rules for working here**: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and anything
  they point to. Note every rule about branches, worktrees, merging, pushing, review,
  commit messages, and what must pass before work lands.
- **Roadmap and status**: any document that orders future work or records what is
  built.
- **Checks**: hooks and CI jobs, and what each would do to new files in `tickets/`,
  `docs/` and `.loop/`.

## 2. Show the human what you found

One short table, before any question: what the project has, what the loop expects, and
whether they fit as they are. For example:

| Area | Here | The loop expects | Fit |
|---|---|---|---|
| Ticket states | `open`, `in-progress`, `needs-review`, `done` | `draft`, `open`, `in-progress`, `review`, `needs-input`, `done` | two states missing, one to map |
| Priority | `low`, `medium`, `high` | `P1`, `P2`, `P3` | map |
| Merging | pull requests only | fast-forward to `main` | conflict |

## 3. Decide, one question at a time

Ask each decision with the option you recommend and why. Skip a decision when the
survey found nothing in that area.

### Tickets: map or migrate

- **Map**: the project's layout, names and fields stay. `local.md` records which of
  the project's states and fields stand for each of the loop's. Recommend this when
  there are many live tickets, when tooling checks the ticket format, or when other
  people or repositories refer to the tickets.
- **Migrate**: the existing tickets are converted to the loop's layout. Recommend this
  when there are few tickets and nothing checks their format.

For **map**, settle each row with the human:

- Each loop state (`draft`, `open`, `in-progress`, `review`, `needs-input`, `done`):
  which existing state stands for it. A loop state with no counterpart gets a new
  folder or value, named in the project's own style. Adding one is allowed; renaming
  or removing an existing one is not.
- Each loop field (`milestone`, `priority`, `area`, `raised-by`, `owner`, `branch`,
  `rejections`, `blocked-by`): the existing field that carries it, and how its values
  translate (`high` is `P1`). A field with no counterpart is added to a ticket when the
  loop first touches that ticket; existing tickets are not rewritten in bulk.
- Identity and archive: the project's filename scheme and its rule for where finished
  tickets go are kept as they are.

For **migrate**, convert two real tickets first and show the human the before and
after. Convert the rest only once they approve the result. Move files with `git mv` so
history follows, and list any script or hook that will need changing because of it.

### Existing tickets: may the loop work them?

An old backlog often holds stale or half-agreed work. Ask which tickets the loop may
pick up:

- all open tickets, as they are;
- none yet: they move to the draft state, and the human promotes the ones they want
  (recommend this for a backlog nobody has reviewed recently);
- only those the human assigns to the first milestone during `loop-spec`.

### Docs: index or reorganise

- **Index** (recommend): every document stays where it is. The map in `local.md`
  points the loop's doc names at the project's files, for example "architecture" at
  `DESIGN.md`. The loop adds only what is missing, such as `docs/knowledge.md` and the
  decision procedure.
- **Reorganise**: documents are moved into the loop's layout. Offer this only if the
  human asks; moving docs breaks links and citations.

If the project has its own format or folder for decision records, keep it and map it.
The loop's decision procedure still applies; `local.md` says where records go.

### Rules that conflict

Compare the project's rules with `templates/LOOP.md` and the briefs in
`templates/roles/`. For each conflict, say what the project does, what the loop would
do, and ask which applies. The project's rule is the default. Common ones:

- how work lands: pull requests against fast-forward merges to `main`; whether an
  agent may push at all;
- who must review: a rule that a human reviews every change turns `human_review` on;
- where worktrees live and how branches are named;
- commit message rules and trailers;
- rules about what may be cited or linked from code and docs.

A project rule that the loop cannot work under at all (for example "agents never
commit") is a stop: tell the human plainly, and set nothing up until they decide.

### Roadmap and status

- If a roadmap exists: keep it. Ask what the loop's milestones are in its terms (its
  phases, streams or releases). `loop-spec` adds the fields each milestone needs
  (`Done when`, `Shown by`, `Planned`, `Signed off`) under the project's own headings.
- If a status document exists: keep it, and record in `local.md` where "what is built"
  is written.

### Checks

For each hook or CI job that would reject the loop's files or commits, ask whether to
exclude the loop's paths from it or to make the loop's files satisfy it. Never bypass
a hook.

## 4. Apply

1. Write `.loop/local.md` from `templates/local.md`, filling every section from the
   decisions. Leave out a section that has nothing in it.
2. Create the states or folders the human agreed to add. Carry out a migration if one
   was chosen.
3. Do step 3 of the main skill, with these changes: where the human chose to keep an
   existing file, do not copy the template over it. Put the loop's own version in
   `.loop/` instead (the loop's ticket rules become `.loop/tickets.md`) and record the
   location in `local.md`.
4. After the commit, tell the human the one command that undoes it:
   `git revert <hash>`.

## Done when

Every row of the survey table has a decision recorded in `.loop/local.md`; no existing
file was changed except in a way the human approved; every loop state has a place in
the project; and you have opened three existing tickets and, using only `local.md` and
the project's ticket rules, worked out each one's state, priority and milestone.
