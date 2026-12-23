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

The project must already have the loop's files (`.loop/LOOP.md` and
`.loop/config.toml`). If it does not, tell the human to run `loop-init` first.

Read `.loop/LOOP.md`, `.loop/local.md` if it exists, and `docs/README.md` before you
start. This skill produces docs and
tickets only. Anything that would build part of the project stays in the plan until
`loop-run`.

## The working record

Keep two files current through the whole interview. Create them if they are missing,
and add them to the map in `docs/README.md`. Someone who missed the conversation must
be able to read them and know what is planned and what is still open.

### `docs/knowledge.md`

Everything known about what the project is, in the human's terms. Use these headings.
Under each, one sub-heading per item, with a short explanation beneath it: what it is,
why it is wanted, and anything the human said about how it should behave.

- **In scope**: what the project will do. One meaningful decision per item. If the
  human could want the first half of an item without the second, make it two items.
- **Out of scope**: what it will deliberately not do, with the reason.
- **Features**: each thing a user can do. Link to its `docs/features/<name>.md` once
  that exists; the detail lives there, the explanation here stays short.
- **Functionality**: behaviour that is not a feature of its own: rules that cut across
  features, limits, things that happen in the background.
- **Ideas**: things mentioned but not committed to. Neither in nor out of scope yet.
  An idea is never built until the human moves it to "In scope".
- **Rejected**: options that were considered and turned down, each with the reason and
  the date. Keep them. An agent or a person who thinks of the same thing months later
  must find the answer here and not reopen the debate.

**A proposal is not a decision.** Something you suggested goes under "Ideas", marked
`PROPOSED:`, until the human chooses it in the conversation or in the file. Only then
does it move to "In scope" or "Rejected".

Capture first, sort second: when the human says something that fits nowhere yet, put
it under "Ideas" at once and place it properly later. When an item moves, move its
entry so that it sits under one heading only.

### `docs/open-questions.md`

Two lists.

- **Open**: questions still to put to the human. Add a question the moment you notice
  it, even in the middle of another topic, then carry on with the current one. For
  each: the question in plain words; why it matters (what cannot be written or built
  until it is answered); the options you see, and the one you would recommend.
- **Deferred**: a question moves here only when the human says to leave it open. Record
  what they said and when or on what event to come back to it.

When a question is answered, write the answer into the doc it belongs to, then delete
the question. A partial answer stays on "Open" with what remains.

## Every turn of the interview

Run this routine on each turn, in order.

1. **Read the record as it is on disk.** The human may have edited either file since
   your last turn. An edit is an answer: keep it exactly, work out what it settles or
   reopens, and let it decide what you ask next. If an edit and the conversation
   disagree, ask which applies.
2. **Write down what the last answer settled**, in the part of the docs it affects.
   One answer may settle several questions: check every question on "Open" against it.
3. **Take in research.** Read any findings that have arrived (see "Research while you
   talk") and update the record. A finding that changes an earlier decision becomes a
   question for the human; it does not overwrite the decision.
4. **Choose the next question** (see "Choosing what to ask").
5. **Decide what to show** (see "Show it").
6. **Ask, then end the turn.** Go straight to the question. After the first turn, do
   not announce or recap what you wrote to the docs; the human can read the files.

## Modes

- **Interview** (the default): one question per turn.
- **Batch**: finish all the research you can, then put every open question to the
  human in one turn, in the order of the record. Repeat with their answers.

Use batch when the human asks for it ("ask me everything at once"), and stay in the
chosen mode until they switch. Tell them once, on the first turn, that both exist.

## Asking

If your harness has a tool for putting a question to the human with options to choose
from, use it: the recommended option first, each option worded so that it works as a
complete answer, and always room for an answer in the human's own words. Otherwise ask
in plain text in the same shape.

Above the question, give only what helps the human answer it: a finding, an example,
the trade-off between the options, and why you recommend the one you do.

## Choosing what to ask

- **Stay on the current question** while something consequential in the answer is
  still unclear. Follow the phrase, workaround or surprise that could change the plan
  before you change subject.
- **Then the most blocking question** on "Open": the one the most other things wait
  on.
- **When an answer has two readings** that lead to different results, ask about the
  concrete case that separates them.
- **When a preference is unformed**, offer two plausible behaviours to react to. People
  choose more easily than they describe.
- **When an example could be a one-off or a general rule**, ask where else it applies.
- **Confirm an exclusion** before you record it under "Out of scope" or "Rejected".
- **While scope is open**, offer a specific smaller first version when it would give
  the human something sooner. Say what they would get, what they would give up, and
  what work it avoids. If they keep the full scope, respect that.
- Put factual questions to research, and leave routine implementation detail to the
  implementer. Ask the human only what the human must decide.

## Show it

Before you ask, consider what the human would have to picture, track or compare to
answer well. If seeing it would help, make it and put it above the question:

- where things sit on a screen: a sketch or mockup;
- how parts connect or a process flows: a diagram;
- how something behaves when used: a small mock the human can try, where your harness
  can show one;
- a choice between options: the same situation under each option, side by side. A
  small table often does it.

Use a concrete case from their project. Keep a throwaway exploration in the
conversation. When a visual explains something that is now agreed, save it in
`docs/assets/` and link it beside the item it explains, and say which parts are
required behaviour and which are only illustration.

## Research while you talk

Do not make the human wait on things you can find out. As soon as there is a concrete
requirement, question or assumption to check, start a fresh agent on it in the
background, with the model the config gives the `researcher` role, and keep
interviewing on questions the research does not block.

Tell it what to check and to read `docs/knowledge.md` for background. It checks the
requirement against how things are today: is it feasible, what does it depend on,
does it conflict with another requirement, which edge cases matter, and is there a
simpler way to get the same result. It returns what it found, which part of the plan
that affects, and what is still uncertain. It writes nothing: you own the record.

Send the same researcher new questions as requirements change. If your harness cannot
start a second agent, do this research yourself between questions.

## Steps

### 1. Start from what exists

- Read anything the human has already written: a README, notes, old specs, the note
  inbox at `.agent-notes/inbox.md`. Put what they contain into the record first, so
  that you do not ask for what is already written.
- If `.loop/local.md` maps any of the loop's docs to the project's own files, the
  human chose to keep those. Use the documents it points to as they are: read them,
  fill `docs/knowledge.md` from them, and write new material into them, not into new
  files beside them. Treat what they say as written by the human, and ask about
  anything that looks out of date. Draft a new document only for a subject none of
  them covers.
- If `kind = "existing"` in `.loop/config.toml`: survey the codebase and draft
  `docs/architecture.md` and a `docs/features/<name>.md` for each feature you find,
  describing what the code does today. Mark every statement you inferred from code as
  `INFERRED:`. The human confirms or corrects these in step 2; once confirmed, the docs
  win over the code as usual.

### 2. Interview

Run "Every turn of the interview" until these topics are covered, in this order:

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
7. **Research agenda** (`docs/research/README.md`): what the loop's research turns
   should look at. Explain that about one turn in four goes on research, then settle
   the tracks. For the outside track: which similar projects to study, by name, and
   what to look for in them. For the inside track: which parts of this project to keep
   a critical eye on. Ask whether there is any other standing line of research, and
   add a track for each.

Record each choice the human makes between real alternatives as a decision record in
`docs/decisions/`, marked `made-by: human`, with the options not taken.

The interview is finished when every topic above is covered, "Open" is empty, and
every question on "Deferred" is there because the human said so.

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

Put every gap that needs the human on the "Open" list and ask it as in step 2. Fix the docs for the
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

Then set the first milestone's `Planned` to today's date in `ROADMAP.md`. Leave it as
`not yet` on the others: that tells the loop their tickets are still to be written.

### 6. Sign-off

**Check the record first.** Read `docs/knowledge.md`, `docs/goals.md` and `ROADMAP.md`
as someone who missed the conversation and only skims. If any answer below is "no",
go back to the interview for that point before you ask for approval.

- **Goal**: can they tell what result is wanted, for whom, and why?
- **Approach**: can they tell the main idea and why it should work?
- **Scope**: can they point at one item to keep, change or defer, and tell what the
  remaining scope would still achieve?
- **Boundaries**: can they tell what must hold, and what an implementer may decide?
- **Done**: can they tell what would show that the work met its goal?
- **Chosen or proposed**: is everything under "In scope" something the human chose?

Then turn each question on the "Deferred" list into a ticket in
`tickets/needs-input/`, with its options, your recommended answer and when to come
back to it, and link the `OPEN:` mark in the doc to that ticket. Empty
`docs/open-questions.md`: from here on, open questions live as tickets, in one place.

Present the plan in a few lines: what will be built, for whom, and why the approach
meets the goals. Show the roadmap, the scope, the questions in `needs-input/`, and the
ticket titles for the first milestone. Name any trade-off or uncertainty that could
change the human's mind. Ask yourself: if I misunderstood something important, would
they notice it here?

Approval of one detail settles that detail alone. When the human approves the whole,
set `Spec: signed off` with the date in `STATUS.md`, and commit everything as "Spec the
project". If they ask for changes, return to the interview and present again.

Tell them the next step is `loop-run`. Do not start it unasked.

## Done when

`docs/knowledge.md` holds every item the human raised, each under one heading with an
explanation, and nothing under "In scope" that the human did not choose;
`docs/open-questions.md` is empty; the priority order is written; every milestone has
Goal, Done when and Shown by; a fresh agent's audit of the first milestone reports no
gap that needs the human, or every such gap has a ticket in `needs-input/`; the first
milestone has tickets in `open/` and its `Planned` is set; and the human has signed
off.

## Later use

- **A new or changed milestone**: run steps 3 to 6 for it. Changing a milestone that
  is signed off is a decision record, made by the human.
- **A milestone becoming current**: nothing to do here. The loop audits it and writes
  its tickets itself, from `.loop/roles/milestone-start.md`, and parks what it cannot
  decide. Run steps 4 and 5 for it by hand only if the human wants to answer the gaps
  in conversation first.
- **"Find the gaps"**: run step 4 on the milestone the human names.
