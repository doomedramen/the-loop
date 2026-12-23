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

## The working record

Keep two files current through the whole interview. Create them if they are missing,
and add them to the map in `docs/README.md`. Update them after every answer, before
you ask the next question, so that nothing the human said lives only in the
conversation.

### `docs/knowledge.md`

Everything known about what the project is, in the human's terms. Use these headings.
Under each, one sub-heading per item, with a short explanation beneath it: what it is,
why it is wanted, and anything the human said about how it should behave.

- **In scope**: what the project will do.
- **Out of scope**: what it will deliberately not do, with the reason. An agent that
  later thinks of one of these must find it here.
- **Features**: each thing a user can do. Link to its `docs/features/<name>.md` once
  that exists; the detail lives there, the explanation here stays short.
- **Functionality**: behaviour that is not a feature of its own: rules that cut across
  features, limits, things that happen in the background.
- **Ideas**: things mentioned but not committed to. Neither in nor out of scope yet.
  An idea is never built until the human moves it to "In scope".

Capture first, sort second: when the human says something that fits nowhere yet, put
it under "Ideas" at once and place it properly later. When an item moves (an idea
becomes in scope, a feature is cut), move its entry; do not leave it in both places.

### `docs/open-questions.md`

The list of questions still to put to the human. Add a question the moment you notice
it, even in the middle of another topic, then carry on with the current one. For each:

- the question, in plain words;
- why it matters: what cannot be written or built until it is answered;
- the options you see, and the one you would recommend.

Ask from this list, most blocking first. When a question is answered, write the answer
into the doc it belongs to, then delete the question from the list. The list holds
only what is still open.

## Asking

Ask one question at a time. If your harness has a tool for putting a question to the
human with options to choose from, use it: offer the options from the list, the
recommended one first, and always leave room for an answer in the human's own words.
Otherwise ask in plain text in the same shape.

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

Ask as "Asking" above describes. With each question give the answer you would
recommend and why, so the human can say "yes" to most of them. Follow each answer to
its consequences before changing subject; put side questions that come up on the open
questions list and return to them. Cover, in this order:

1. **Goals** (`docs/goals.md`): what the project is, who uses it, and what success
   looks like. **Scope** (`docs/knowledge.md`): what is in, and what is deliberately
   out.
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
as `OPEN:`, leave the question on the open questions list, and move on. The interview
part is finished when every topic above is covered and each question left on the list
is one the human has chosen to defer.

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

Turn each question still on `docs/open-questions.md` into a ticket in
`tickets/needs-input/`, with its options and your recommended answer, and link the
`OPEN:` mark in the doc to that ticket. Empty the list: from here on, open questions
live as tickets, in one place.

Show the human the roadmap, the scope from `docs/knowledge.md`, the questions in
`needs-input/`, and the ticket titles for the first milestone. When they approve, set `Spec: signed off` with
the date in `STATUS.md`, and commit everything as "Spec the project".

Tell them the next step is `loop-run`. Do not start it unasked.

## Done when

`docs/knowledge.md` holds every item the human raised, each under one heading with an
explanation; `docs/open-questions.md` is empty; the priority order is written; every
milestone has Goal, Done when and Shown by; a
fresh agent's audit of the first milestone reports no gap that needs the human, or
every such gap has a ticket in `needs-input/`; the first milestone has tickets in
`open/`; and the human has signed off.

## Later use

- **A new or changed milestone**: run steps 3 to 6 for it. Changing a milestone that
  is signed off is a decision record, made by the human.
- **A milestone becoming current**: run steps 4 and 5 for it.
- **"Find the gaps"**: run step 4 on the milestone the human names.
