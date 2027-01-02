# Local rules

What this project does differently from the loop's defaults. Read this straight after
`.loop/LOOP.md`. Where it disagrees with that file or with a brief in `.loop/roles/`,
this file wins (rule L15). Anything not listed here follows the loop exactly. A refresh
of the loop never replaces this file, and the human may edit it at any time.

The loop's briefs use the loop's own names for files, ticket states and ticket fields.
A table below appears only for an area the project kept in its own form, and says what
each name is here. Delete the sections that do not apply.

## Where things are

| The loop calls it | In this project |
|---|---|
| `tickets/README.md` (the loop's ticket rules) | |
| the project's own ticket rules | |
| `docs/goals.md` | |
| `docs/architecture.md` | |
| `docs/features/` | |
| `docs/decisions/` | |
| `docs/research/` | |
| `docs/checks.md` | |
| `ROADMAP.md` | |
| `STATUS.md`, "What is built" | |

## Ticket states

| Loop state | Here | Notes |
|---|---|---|
| `draft` | | |
| `open` | | |
| `in-progress` | | |
| `review` | | |
| `needs-input` | | |
| `done` | | |

## Ticket fields

| Loop field | Here | How values translate |
|---|---|---|
| `milestone` | | |
| `priority` | | |
| `area` | | |
| `raised-by` | | |
| `owner` | | |
| `branch` | | |
| `rejections` | | |
| `max-rejections` | | |
| `blocked-by` | | |

A field marked "added when touched" is written to a ticket the first time the loop
changes that ticket.

Identity: <how a ticket is named here>
Archive: <where finished tickets go here>

## Rules that differ

<!-- One entry per rule: the loop rule or brief it replaces, and what applies here. -->

- <L-rule or brief>: here, <what applies>.

## Checks the loop must respect

<!-- Hooks and CI jobs, and what the loop does to satisfy each. -->

## Decided at adoption

<!-- The date, and each choice the human made: map or migrate, which tickets the loop
may work, how docs are handled. -->
