# Agent: bob-cli-1c0--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [athena](../../users/bbugyi200/machines/athena/README.md) / [bob-cli-1c0](../../users/bbugyi200/machines/athena/hoods/bob-cli-1c0/README.md) / [bob-cli-1c0](../../sessions/bbugyi200.athena.bob-cli-1c0.md) / bob-cli-1c0--review

**Global name:** `bbugyi200.athena.bob-cli-1c0--review` · **State:** completed · **Source run:** `run-ca8552c68c8c8caf8b45295e5cadd9d0`

**Owner:** `bbugyi200.athena` · **Project:** bob-cli · **Hood:** bob-cli-1c0

## Summary

- Bead: [bob-cli-1c0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c0/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2027-01-02T00:44:52.464902+00:00 → 2027-01-02T00:51:14.704471+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Separated the scratch CLI result from unverified Mac behavior because the existing tests exercise routing and deletion separately., Specified repeat protection on both presses and a last-row test be… |

#### grill_notes

```yaml
- Separated the scratch CLI result from unverified Mac behavior because the existing tests exercise routing and deletion separately.
- Specified repeat protection on both presses and a last-row test because repeats can disarm the row or edit the draft once the shelf closes.
- Clarified cancellation and stash feedback because Backspace disarms a pending delete and switching to the stash has its own notices.
- Added refresh tests and prompt cleanup because an armed ID can disappear or change number while the old instruction stays visible.
- Made the armed VoiceOver hints ask for one more press and spell out Control-D because repeating the idle hint would give the wrong count.
- Required explicit event-consumption checks, raw fake-bob log counts and a completed refresh because the hosted helper filters calls and local removal is optimistic.
- Clarified empty-shelf recovery and documented the delete command because rollback restores the cache without reopening the shelf.
- Cited the client, latency and Escape decisions and flagged the existing Q shortcut conflict separately to keep other row keys unchanged.
- Specified the host docs checkout and both CI passes because the docs wrapper can fall back to a clone and Linux cannot compile the app.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
