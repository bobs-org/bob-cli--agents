# Agent: bob-cli-1bw--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [athena](../../users/bbugyi200/machines/athena/README.md) / [bob-cli-1bw](../../users/bbugyi200/machines/athena/hoods/bob-cli-1bw/README.md) / [bob-cli-1bw](../../sessions/bbugyi200.athena.bob-cli-1bw.md) / bob-cli-1bw--review

**Global name:** `bbugyi200.athena.bob-cli-1bw--review` · **State:** completed · **Source run:** `run-ac34e3672efd8db507fd1bfa27590dc6`

**Owner:** `bbugyi200.athena` · **Project:** bob-cli · **Hood:** bob-cli-1bw

## Summary

- Bead: [bob-cli-1bw](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bw/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2027-01-01T22:30:03.624706+00:00 → 2027-01-01T22:38:05.003073+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Clarified the replay setup and separated the planner’s four reproduced failures from the three findings that still need hosted tests., Moved the leave check past type-ahead buffering so queued keys,… |

#### grill_notes

```yaml
- Clarified the replay setup and separated the planner’s four reproduced failures from the three findings that still need hosted tests.
- Moved the leave check past type-ahead buffering so queued keys, picker interaction and panel shortcuts cannot end a session prematurely.
- Covered both directions of SwiftUI lag so a quick Tab uses the accepted text and a late callback cannot shift the fields twice.
- Specified which Bob edits preserve a snippet and how to map separate picker edits so untouched fields between them survive.
- Restored the scratch harness’s suffix adjustment so overlapping matches in repeated text cannot give negative edit lengths.
- Added checks for each first-field choice and a distinct backward move because the existing nested test selects the same text twice.
- Preserved recipe menu and preload priority and added a scoped expansion test so the Tab order change stays within the completion contract.
- Clarified latency checks and the order of the two macOS monitors so the landed check runs after the host commits and before the bead closes.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
