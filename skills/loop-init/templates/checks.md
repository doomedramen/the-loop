# Checks

Which check runs when, and why there (L17). The aim is that a mistake is caught by the
cheapest check that can catch it, and that nobody waits for a check that tells them
nothing new. A tune-up keeps this page true; the commands themselves live in the
project's one place for commands, named below.

- **Commands live in**: <justfile, Makefile, package scripts, or `.loop/config.toml`>
- **Hooks are set up by**: <the command that installs them, or "none">

## When each check runs

| Stage | Meant for | Time to aim for | Checks |
|---|---|---|---|
| While working | The tests of the part being changed | seconds | |
| On commit | Formatting, quick lint, a scan for secrets | under 5 seconds | |
| Before a merge | The commands under `[commands]` in `.loop/config.toml`, all but `run` | minutes | |
| CI | Other systems and versions, slow end-to-end tests | holds nobody up | |
| Scheduled | Long random trials, dependency audits, benchmarks | as long as needed | |

With `review_fail_fast = true` in `.loop/config.toml`, a review may reject on a quick
probe before it runs the "Before a merge" checks. Every one of them still runs before an
approval and again before the merge.

**Before a release every check on this page has passed**, whatever its stage. Each
milestone's review pack shows the newest result of each.

## Moved or dropped

One line per check that changed its stage or was removed: the date, from where to where, the reason,
and the decision record if the human was asked.

- (none yet)
