# Agent: bob-cli-192--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-192](../../users/bbugyi200/machines/apollo/hoods/bob-cli-192/README.md) / [bob-cli-192](../../sessions/bbugyi200.apollo.bob-cli-192.md) / bob-cli-192--review

**Global name:** `bbugyi200.apollo.bob-cli-192--review` · **State:** completed · **Source run:** `run-22482ffcb81aecf293165662d844ab92`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-192

## Summary

- Bead: [bob-cli-192](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-192/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-28T02:12:05.651809+00:00 → 2026-12-28T02:16:36.443275+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Distinguished the request before insert mode from the next-frame scroll because later Obsidian scrolls could still override it., Accounted for document edges because the editor cannot scroll past it… |

#### grill_notes

```yaml
- Distinguished the request before insert mode from the next-frame scroll because later Obsidian scrolls could still override it.
- Accounted for document edges because the editor cannot scroll past its limits to center every line.
- Corrected the empty-note cursor rule because openLinePrunedCursor preserves a cursor moved elsewhere.
- Set the unit test's Vim insert state directly because emitting vim-mode-change does not update the mode that the command reads.
- Specified mode setup and individual keystrokes because runCase infers Vim from case names and can inherit the previous mode.
- Added a caret check before typing alongside the final check because measuring only after foo could miss a covered note on opening.
- Set BOB_CLI_DIR for docs:check to reuse the host checkout and avoid an unnecessary cache clone.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
