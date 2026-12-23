# Agent: bob-cli-153--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-153](../../users/bbugyi200/machines/apollo/hoods/bob-cli-153/README.md) / [bob-cli-153](../../sessions/bbugyi200.apollo.bob-cli-153.md) / bob-cli-153--review

**Global name:** `bbugyi200.apollo.bob-cli-153--review` · **State:** completed · **Source run:** `run-36225db13f7445a25e45cfe0be30c52a`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-153

## Summary

- Bead: [bob-cli-153](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-153/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-23T18:41:30.617522+00:00 → 2026-12-23T18:53:18.234722+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Corrected the evidence to describe the installed Bob dry runs and editor checks, since no build, test or committed capture verified the checkout., Added a combined example and specified directive or… |

#### grill_notes

```yaml
- Corrected the evidence to describe the installed Bob dry runs and editor checks, since no build, test or committed capture verified the checkout.
- Added a combined example and specified directive order because the inline recipe consumes the rest of its line, including anything that looks like a tag or clipboard marker.
- Covered both placeholder passes and the final relationship guard so empty children cannot hide a recipe edit or bypass marker-only restrictions.
- Kept one draft item and aligned edit roles with the final note parent because relative references depend on item order and task previews group by file and line.
- Specified clipboard conversion before early returns and preserved explicit clip sites so the planner neither drops nor duplicates clipboard notes.
- Marked the change as breaking and added migration guidance because an already successful --clip tag command would write clipboard content and change JSON kind.
- Clarified no-op edits and retained the original recipe in previews so clients can tell what was requested and what the existing task held.
- Covered tag checks in both editor and completion because note prose and opaque recipe text can otherwise cause false tag conflicts.
- Guarded direct and expanded MACHINE menus on same-line notes because suppressing the automatic lead alone still lets older Mac clients select the default.
- Added route-sensitive Mac preview tests and specified CLI-first landing to follow the thin-client decision and avoid matching a different task.
- Corrected the affected test list and caret positions and added rollback, signed-agent, TODO and latency checks to cover the existing safeguards.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
