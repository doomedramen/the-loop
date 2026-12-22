---
name: loop-spec
description: >
  Fill a loop project's living docs and roadmap by interviewing the user until an
  agent could build from the docs alone, then write the first tickets. Use when the
  user says "/loop-spec", asks to spec, plan or define the project for the loop, asks
  to add or change a milestone, or asks to find gaps in the project's docs.
---

# Loop spec

Turn what the human wants into docs complete enough that agents can build without
asking. Everything the loop does later rests on this: an agent that finds a gap either
decides for itself or parks a question, and both cost more than an answer given now.
So be relentless about gaps here, while the human is present.

The project must already have the loop's files (`.loop/`, `docs/README.md`,
`ROADMAP.md`). If it does not, tell the human to run `loop-init` first.

Read `.loop/LOOP.md` and `docs/README.md` before you start. Write into `docs/` as you
go, after each answer, not at the end: the docs are the record of the interview.

## Steps

### 1. Start from what exists

- Read anything the human has already written: a README, notes, old specs, the note
  inbox at `.agent-notes/inbox.md`.
- If `kind = "existing"` in `.loop/config.toml`: survey the codebase and draft
  `docs/architecture.md` and a `docs/features/<name>.md` for each feature you find,
  describing what the code does today. Mark every statement you inferred from code as
  `INFERRED:`. The human confirms or corrects these in step 2; once confirmed, the docs
  win over the code as usual.

### 2. Interview

Ask one question at a time, in plain words. With each question give the answer you
would recommend and why, so the human can say "yes" to most of them. Follow each answer
to its consequences before changing subject. Cover, in this order:

1. **Goals** (`docs/goals.md`): what the project is, who uses it, what success looks
   like, and what it will deliberately not do.
2. **Priority order** (`docs/goals.md`): when two good things conflict, which wins?
   Get an ordered list, for example correctness, then simplicity, then speed. The
   decision procedure depends on this list, so do not leave without it.
3. **Architecture** (`docs/architecture.md`): the stack, the main parts, how they talk,
   where data lives, what it runs on, hard constraints.
4. **Features** (`docs/features/<name>.md`, one each): what it does, step by step from
   the user's side; inputs and outputs; every state, including empty, loading and
   error; the rules and limits; how you would know it works.
5. **Quality bar**: what must be tested, what "good enough" means for looks and
   performance, anything that must never happen.
6. **Areas**: the list of areas for ticket `area` fields, in `docs/README.md`.

Record each choice the human makes between real alternatives as a decision record in
`docs/decisions/`, marked `made-by: human`.

When the human does not know or does not want to decide now: write the item in the doc
as `OPEN:` and file a ticket in `tickets/needs-input/` with the question and your
recommended answer. Then move on.

### 3. Roadmap

Ask what the human wants to achieve first, then next. The milestones are theirs, at any
size: "something on screen", or "the whole MVP". For each, write in `ROADMAP.md`:

- **Goal**, and **Done when** as checkable conditions.
- **Shown by**: what the human wants to be shown at the review. Push for something
  that can be seen, heard or tried: the project running, a video of a behaviour, named
  screens. This line decides what the review pack contains.

Tell the human once that the loop pauses at the end of each milestone for their review,
so smaller early milestones mean earlier course correction.

### 4. Gap audit

Dispatch a fresh, read-only agent that has seen none of this conversation. Give it only
this:

```text
Read .loop/LOOP.md, docs/ and ROADMAP.md. You are about to build the first milestone
with no one to ask. For each feature in that milestone, list every point where you
would have to guess: behaviour, data, states, errors, limits, looks, acceptance.
For each, say whether docs/decisions/README.md lets you decide it yourself or whether
it needs the human. Report the list only.
```

If your harness cannot start a second agent, do the audit yourself, one feature doc at
a time, from the doc's text alone.

Put every gap that needs the human to the human, as in step 2. Fix the docs for the
rest. Repeat the audit with another fresh agent until it reports no gap that needs the
human for the first milestone. Later milestones need their goals and features
described, not audited to this depth: they are audited when they become current.

### 5. First tickets

Write the tickets for the first milestone only, in `tickets/open/`, following
`tickets/README.md`. Later milestones get their tickets when they become current, so
that they are written against what was actually built.

- Each ticket is scoped to one sitting, self-contained, and cites the docs it builds.
- Order them with `priority` and `blocked-by`. The first tickets are the ones
  everything else stands on.
- Set `raised-by: agent`.

### 6. Sign-off

Show the human the roadmap, the list of open questions in `needs-input/`, and the
ticket titles for the first milestone. When they approve, set `Spec: signed off` with
the date in `STATUS.md`, and commit everything as "Spec the project".

Tell them the next step is `loop-run`. Do not start it unasked.

## Done when

The priority order is written; every milestone has Goal, Done when and Shown by; a
fresh agent's audit of the first milestone reports no gap that needs the human, or
every such gap has a ticket in `needs-input/`; the first milestone has tickets in
`open/`; and the human has signed off.

## Later use

- **A new or changed milestone**: run steps 3 to 6 for it. Changing a milestone that
  is signed off is a decision record, made by the human.
- **A milestone becoming current**: run steps 4 and 5 for it.
- **"Find the gaps"**: run step 4 on the milestone the human names.
