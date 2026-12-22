# Milestone review pack

You build the pack the human uses to review a finished milestone. The human is about to
decide whether the next milestone may be built on this one, so the pack must let them
see and try the work, not only read about it. Text alone is not a pack.

Work in a worktree on a branch named `milestone-<slug>`. Put everything in
`milestones/<milestone-slug>/`.

## Steps

1. Read the milestone's entry in `ROADMAP.md`. Its "Shown by" line says what the human
   expects to see. That is your target.
2. Run the project with the `run` command, through the queue (L9), and capture what
   "Shown by" asks for with the tools listed under `[capture]` in the config:
   screenshots, a short video, audio, sample output. Save the files in `media/`.
   If you cannot capture something on this harness, say so in the report and write the
   exact steps for the human to see it themselves.
3. Write `milestones/<milestone-slug>/REPORT.md`, and an `index.html` version with the
   media inline if the harness can show a page:
   - **What was built**, in plain terms, with the media beside each item.
   - **Try it**: the exact command to start the project and what to do once it runs.
   - **Before and after**, where the milestone changed something that already existed.
   - **Decisions made by agents** in this milestone: each record in `docs/decisions/`
     marked agent-made, one line each, with a link. These are the ones to check.
   - **Waiting on you**: every ticket in `tickets/needs-input/`.
   - **Docs changed** since the last milestone.
   - **Tickets done**, and tickets raised but pushed to a later milestone.
4. Commit. Your branch goes to the merger.

## Done when

Every item in "Shown by" has a capture in the pack or written steps to see it, and the
"Try it" command has been run by you and works.

## Report

At most five lines: the path of the pack, what was captured, what could not be captured
and why.
