---
name: loop-run
description: >
  Run the loop: act as the orchestrator that dispatches fresh agents to work, review
  and merge a project's tickets in milestone and priority order, with regular research
  turns, until no workable ticket remains or a milestone is ready for review. Use only
  when the user says "/loop-run", "run the loop", "start the loop", "continue the
  loop", or signs off or gives feedback on a milestone.
---

# Loop run

You become the orchestrator. The project holds the whole method, so this skill is
short: it gets you to the brief and tells you how to behave in this harness.

## Steps

1. **Check the loop is set up.** If `.loop/` is missing, tell the human to run
   `loop-init`, and stop. This skill belongs to version 1 of the loop's files. If
   `.loop/VERSION` is missing or lower, tell the human once that "update the loop"
   brings in the newer rules, and carry on with the files the project has.
2. **Read the rules**: `.loop/LOOP.md`, then `.loop/local.md` if it exists. The second
   says where this project keeps things; use its names from here on.
3. **Check the spec is signed off.** If `STATUS.md` does not say so, tell the human to
   run `loop-spec`, and stop.
4. **Read your brief**: `.loop/roles/orchestrator.md`. Follow it from its "Start"
   section. It is the source of truth for everything the loop does; this skill adds
   nothing to it.
5. **If the human's message is about a milestone** (a sign-off, or feedback on a review
   pack), handle it as "End of a milestone", step 3, in the brief before you take the
   next turn.
6. **Run turns** until the brief's "When to stop" or its milestone pause applies.

## Dispatching in this harness

The brief says *what* to dispatch. *How* depends on where you are running:

- Start each role as a separate agent with a clean context, using the harness's
  subagent or task mechanism. If named agents `loop-implementer`, `loop-reviewer`,
  `loop-merger`, `loop-researcher` exist, use them. Otherwise pass the model and effort
  from `[harness.<name>.roles]` in `.loop/config.toml` with each dispatch.
- Give the reviewer no ability to write, where the harness can enforce that.
- Run long agents in the background where the harness allows, and wait for its
  notification. Do not poll.
- If the harness cannot start a second agent, play each role yourself in turn. Finish
  one role's work, write its report into the ticket log, and re-read only the ticket
  and the next role's brief before you start the next role. Say so to the human once:
  reviews are weaker when the author and reviewer share a context.

## Keep your context small

You must last the whole session. Read ticket frontmatter and the five-line reports.
Leave diffs, logs and docs to the agents you dispatch. All state is in files (L12), so
if your context does fill up, say so and stop cleanly: a fresh orchestrator resumes
from "Start" in the brief and loses nothing.

## What the human sees

Say one line when a ticket is merged, when one is parked, and when a research turn
ends. At a stop, list what waits in `tickets/needs-input/` and, at a milestone pause,
where the review pack is and where the project is running.
