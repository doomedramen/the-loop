# Agent definitions per harness

Some harnesses let a project define named agents, each with its own model and effort.
Where that exists, init creates one per role, so the orchestrator dispatches "the
reviewer" and gets the right model without naming it.

These formats change. Check the harness's current documentation before writing the
files, and follow it where it differs from this page.

Each definition is thin. Its instructions are one line, because the brief is in the
project:

```text
You are the <role> for this project. Read .loop/LOOP.md and .loop/roles/<role>.md
first and follow them.
```

Name the agents `loop-orchestrator`, `loop-implementer`, `loop-reviewer`,
`loop-merger`, `loop-researcher`.

## Claude Code

One markdown file per agent in `.claude/agents/`, with YAML frontmatter: `name`,
`description`, `model` (a family alias such as `sonnet` or `opus` is accepted), and
`effort`. The body is the instruction line. Give the reviewer read-only tools.

## Codex

One TOML file per agent in `.codex/agents/`: `name`, `description`,
`developer_instructions`, and optionally `model` and `model_reasoning_effort`. Codex
needs a full model ID, so resolve the family in the config to its newest version when
you write the file, and write it again when a newer version appears.

## Any other harness

If it has no agent definitions, create nothing. The orchestrator passes the model and
effort from `.loop/config.toml` each time it dispatches, in whatever way the harness
allows. If the harness cannot start a second agent at all, the loop still works with
one agent playing each role in turn, starting each role from a clean context where it
can.
