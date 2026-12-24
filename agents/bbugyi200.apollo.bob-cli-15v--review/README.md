# Agent: bob-cli-15v--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-15v](../../users/bbugyi200/machines/apollo/hoods/bob-cli-15v/README.md) / [bob-cli-15v](../../sessions/bbugyi200.apollo.bob-cli-15v.md) / bob-cli-15v--review

**Global name:** `bbugyi200.apollo.bob-cli-15v--review` · **State:** completed · **Source run:** `run-1b688e6ceeb38b6e14c37684164b497a`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-15v

## Summary

- Bead: [bob-cli-15v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15v/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-24T17:04:03.885485+00:00 → 2026-12-24T17:10:54.725264+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Specified the source path on the settle cursor and isolated callback failures because navigation needs both paths and a throw could repeat an applied edit., Required the real inbox commit in the reg… |

#### grill_notes

```yaml
- Specified the source path on the settle cursor and isolated callback failures because navigation needs both paths and a throw could repeat an applied edit.
- Required the real inbox commit in the regression test and the post-move cursor with a zero-based destination because the move shifted the cursor and can succeed without a task edit.
- Covered failed daily writes explicitly because they bypass the route finish and must retain the settled inbox jump without moving or advancing.
- Kept the PRE/POST fix with a PRE-to-PENDING regression because Ctrl+O returned to the old line when the next row landed elsewhere.
- Accounted for the original walk landing in history and added a Ctrl+O/Ctrl+I round trip because dropping the stay cursor alone leaves a second stale entry.
- Pointed the hook at the existing recordJump and registered the export fragment in the plan because duplicate mixin methods fail and unlisted files are omitted.
- Clarified that Ctrl+Shift+M follows the moved task and Ctrl+O returns to the source, preserving the existing move behavior.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
