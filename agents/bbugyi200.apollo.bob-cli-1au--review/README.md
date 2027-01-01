# Agent: bob-cli-1au--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1au](../../users/bbugyi200/machines/apollo/hoods/bob-cli-1au/README.md) / [bob-cli-1au](../../sessions/bbugyi200.apollo.bob-cli-1au.md) / bob-cli-1au--review

**Global name:** `bbugyi200.apollo.bob-cli-1au--review` · **State:** completed · **Source run:** `run-655b602497f54cebaf0f70480e20c573`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-1au

## Summary

- Bead: [bob-cli-1au](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1au/README.md)
- Epic: [bob-cli-1au.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1au/bob-cli-1au.1.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-30T02:44:40.420209+00:00 → 2026-12-30T02:53:26.667195+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Matched the mock-up to Go To’s filtered rows because its task list has no note counts., Corrected the copy rules because Bob keeps personal tags and prose dates., Required lookup and copying from on… |

#### grill_notes

```yaml
- Matched the mock-up to Go To’s filtered rows because its task list has no note counts.
- Corrected the copy rules because Bob keeps personal tags and prose dates.
- Required lookup and copying from one saved note snapshot because the picker digest covers only the task line and a task can move.
- Aligned line counting with Bob’s LF, CRLF and CR handling and gave fenced blocks priority so blank lines cannot split a recipe.
- Extended the placement proof to both parsers, task home checks and all four draft reference kinds to prevent silent changes to existing items.
- Specified exclusion lookup before identical rows collapse and added regression and timing tests so stale refs cannot hide a different task.
- Kept Go To’s cache and row keys and required a fresh fetch after a stale choice because the session normally refreshes only once.
- Guarded pending submits, cancellation, stale replies and held Return so a single acceptance cannot capture the draft.
- Required validated replies and a byte-exact edit of the draft editor before closing the card so a failed insert or matching filter cannot lose text.
- Tied each exclusion to undo and redo so the original stays hidden only while its copy is active.
- Clarified the Swift checks and made the record update conditional so the Mac phase follows its repo instructions and the review decision.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1au.1.1](../bbugyi200.apollo.bob-cli-1au.1.1/README.md) | descendant | completed |
| [bob-cli-1au.1.2](../../sessions/bbugyi200.apollo.bob-cli-1au.1.2.md) (session · 9) | descendant | completed 7, failed 2 |
| [bob-cli-1au.1.land](../../sessions/bbugyi200.apollo.bob-cli-1au.1.land.md) (session · 5) | descendant | completed 4, dismissed 1 |
