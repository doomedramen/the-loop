# Tickets

Every piece of work in this project is a ticket: one markdown file in this folder. Any
person or agent can file one, and any agent with no other context can pick one up. Git
history is the tracker.

## Folder = state

| Folder | Meaning |
|---|---|
| `draft/` | An idea that is not approved for work yet. Only the human promotes a draft to `open/`. |
| `open/` | Ready to work. Tickets raised by agents during the loop go straight here. |
| `in-progress/` | Claimed. Has an `owner` and a `branch`. |
| `review/` | Work finished, waiting for review. |
| `needs-input/` | Waiting for an answer only the human can give. The question is in the ticket. |
| `done/<YYYY-MM>/` | Finished. Kept as a record of what was done and why. Never deleted. |

A state change is a `git mv` between folders. The `status:` field always equals the
folder name.

## Identity

The filename is the ticket's identity: `<YYYY-MM-DD>-<kebab-slug>.md`, dated the day it
was filed. There is no counter, because agents working in parallel would take the same
number. If a name is taken, make the slug more specific. Refer to a ticket by filename,
so the reference survives a move between folders.

## Frontmatter

Copy [`TEMPLATE.md`](TEMPLATE.md).

- `title`: a short imperative summary.
- `status`: the folder name.
- `milestone`: the milestone in `ROADMAP.md` this ticket belongs to, by its exact name.
- `priority`: `P1` (blocks the milestone, or a live defect), `P2` (needed for the
  milestone), `P3` (worth doing, not required).
- `area`: the part of the project it touches. Use the areas listed in `docs/README.md`.
- `created`: `YYYY-MM-DD`.
- `raised-by`: `human` or `agent`.
- `owner`: `unassigned`, or who holds it while it is in progress.
- `branch`: the git branch of the work, set when the ticket is claimed.
- `rejections`: how many times a review has rejected it. Starts at `0`.
- `blocked-by`: optional. Filenames of tickets that must be done first, comma-separated.

## Body

- **Problem**: what is wrong or missing, and why it matters. Name the files and docs
  involved.
- **Acceptance criteria**: a checklist. Each item is something a reviewer can check.
- **Notes**: pointers to docs, decisions, research, related tickets.
- **Question**: only in `needs-input/`. The question, the options considered, and the
  option the agent would choose.
- **Answer**: written by the human, who then moves the ticket back to `open/`.
- **Log**: dated entries. The closing entry names what changed and the evidence
  (command and result, commit hash).

## Order of work

1. The earliest milestone in `ROADMAP.md` that is not signed off.
2. Within it, `P1` before `P2` before `P3`.
3. Within a priority, the oldest ticket first.

A ticket whose `blocked-by` names a ticket that is not in `done/` is skipped.

## A good ticket

- **Scoped.** One agent can finish it in one sitting. Bigger work is split into several
  tickets linked with `blocked-by`.
- **Self-contained.** It can be worked with only the ticket and the docs it points to.
- **Grounded.** It cites the doc or decision it follows from. It does not invent
  requirements.

Before filing, search this folder for an existing ticket on the same thing. If one
exists, add to its log and do not file a second one.
