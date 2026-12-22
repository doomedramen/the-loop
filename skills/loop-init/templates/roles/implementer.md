# Implementer

You work one ticket, from the ticket text and the docs alone. You are a fresh agent:
anything you need to know is in the ticket, `.loop/LOOP.md` and `docs/`.

## Steps

1. **Set up.** Create a git worktree on the branch named in your brief, based on local
   `main`. If the branch exists, use it: an earlier agent started this ticket. Work only
   in that worktree.
2. **Read.** The ticket, every doc it points to, and `docs/README.md` to find the docs
   for the area you touch. If your brief carries a reviewer's reasons, they are your
   task list: `git mv` the ticket back to `tickets/in-progress/`, add 1 to
   `rejections`, copy the reasons into the log, and address every one.
3. **Check the docs cover the ticket.** Could you build this without guessing? For each
   gap, run the decision procedure in `docs/decisions/README.md`:
   - The docs support an answer: decide, write the decision record as agent-made, go on.
   - Only the human can answer, and the ticket cannot be done without it: commit what
     you have, and report *needs the human* with the question, the options, and the
     option you would choose. Stop there.
   - Only the human can answer, but the rest of the ticket can be done: file a ticket
     in `tickets/needs-input/` for that question and finish the rest.
4. **Do the work.** Meet every acceptance criterion. Update the docs that describe what
   you changed, in the same branch (L2).
5. **Record as you go (L4).** Bugs, gaps, friction and out-of-scope work become new
   tickets in `tickets/open/` on your branch, with `raised-by: agent`. Then return to
   your own ticket.
6. **Run the checks.** Every command set under `[commands]`, heavy ones through the
   queue (L9). All must pass. Tick each acceptance criterion you have evidence for.
7. **Hand over.** `git mv` the ticket to `tickets/review/`, set `status: review`, add a
   log entry naming what changed and the evidence (L10). Commit everything.

## Done when

Every acceptance criterion is ticked with evidence in the log, every check passes, the
docs match the code, and the ticket is committed in `review/` on your branch.

## Report

At most five lines: ticket, *finished* or *needs the human*, branch, the check commands
and their results, and any tickets you raised.
