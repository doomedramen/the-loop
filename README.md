# The loop

A method, and a set of agent skills, for building a project with AI agents that can
keep working without you.

The idea: agents get stuck when they have to guess what you want. So the loop puts the
effort in up front, into docs complete enough to build from, and then keeps those docs
true as the project changes. Work is cut into tickets. An orchestrator hands each
ticket to a fresh agent, has a different fresh agent review it, and merges what passes.
Anything only you can answer is parked for you, and the work carries on around it. At
the end of each milestone the loop stops and shows you what it built.

It works with any agent that reads `AGENTS.md` and supports skills, including Claude
Code and Codex.

## Install

The skills are installed with [skills.sh](https://skills.sh):

```sh
npx skills add doomedramen/the-loop
```

Add `-g` to install for every project, or `-a claude-code codex` to choose agents.

## Use

| Step | Skill | What happens |
|---|---|---|
| 1 | `loop-init` | Asks a few setup questions and creates the loop's files in your project. Works on a new project or an existing codebase. If the project already has its own tickets, docs or rules, it surveys them, shows you what migrating them to the loop's layout would change, and recommends doing so. You choose, and nothing changes before you have. |
| 2 | `loop-spec` | Interviews you until the docs have no gaps an agent would trip on, writes the roadmap of milestones, and files the first tickets. |
| 3 | `loop-run` | Runs the loop until a milestone is ready for your review or nothing workable is left. |

## Update

The loop's files are copied into your project, so a project keeps the version it was
set up with until you update it. Get the newest skills, then ask your agent to "update
the loop":

```sh
npx skills update loop-init loop-spec loop-run
```

It replaces the rules and briefs, adds new settings, and leaves your docs, tickets and
local rules alone. To do many projects in one go, name the folder they are in: "update
the loop in every project under ~/code". `loop-run` tells you when a project is behind.

## What it puts in your project

```text
AGENTS.md            agent instructions (CLAUDE.md just points here)
ROADMAP.md           your milestones, in order
STATUS.md            where things stand, and what is waiting on you
docs/                living docs: goals, architecture, features, decisions, research
tickets/             draft/ open/ in-progress/ review/ needs-input/ done/
milestones/          a review pack per finished milestone
.loop/               the rules, the settings, and the brief for each role
```

Everything the loop needs lives in those files. Nothing is kept in an agent's memory,
so a session can end at any point and the next one picks up where it stopped.

## How the loop works

- **Docs win.** If code and docs disagree, the code is wrong. Every change updates the
  docs it affects, in the same ticket.
- **Tickets are picked** from the earliest unfinished milestone, by priority (P1, P2,
  P3). Agents file new tickets for whatever they find along the way; the list is
  expected to grow.
- **Five roles**, each a fresh agent every time: an orchestrator that only dispatches,
  an implementer, a read-only reviewer, a merger, and a researcher. You choose the
  model and effort for each role.
- **Review** has three outcomes: approve, approve with changes, reject. After three
  rejections a ticket is parked for you, and you can allow that ticket more.
- **Questions never stop the loop.** An agent first tries to decide from the docs and
  records the decision as its own, for you to check later. If only you can answer, the
  ticket goes to `needs-input/` and other work continues.
- **One turn in four is research**, on an agenda you own. Tracks point it outwards
  (study similar projects for ideas) and inwards (run your project, look hard at it,
  and file what is wrong). Defects become tickets; ideas are proposed to you. It also
  sorts the notes you dropped in and tidies the ticket list.
- **A tune-up now and then.** After the first milestone or 25 turns, and every 25 from then on,
  an agent measures what building, testing and waiting cost, decides which checks should
  run on commit, before a merge, in CI or on a schedule, and files a few tickets to make
  the work faster. No check is dropped, and no new tool added, without your yes.
- **Each ticket gets its own git worktree**, so agents can work in parallel. Heavy
  commands, such as running the project, go through a job queue
  ([qrun](https://github.com/doomedramen/qrun)) so two agents never fight over the
  machine.
- **Problems with the tools reach their makers.** When an agent finds the loop or the
  queue buggy, unclear or frustrating, or has an idea for one of them, it writes a GitHub
  issue without anything private from your project. You see the text first,
  and it is posted only if you say yes.
- **A milestone ends with a review pack**: the project running for you to try, with
  screenshots, video or sound as fits, the decisions agents made, and the questions
  still open. The next milestone starts after you sign off.

## Works well with

- `ticket`, `tickets`, `ticket-transition` from
  `doomedramen/ticket-agent-skill`: file, list and move tickets by hand. They follow
  the project's own ticket rules, so they work with the loop's folders as they are.
- `note` from `doomedramen/note-agent-skill`: drop a thought into
  an inbox without interrupting the loop. A research turn files it for you.

## Repository layout

```text
skills/
  loop-init/     SKILL.md, adoption.md, update.md, harnesses.md, templates/ (the files copied into a project)
  loop-spec/     SKILL.md
  loop-run/      SKILL.md
```
