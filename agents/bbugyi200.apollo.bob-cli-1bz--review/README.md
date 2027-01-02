# Agent: bob-cli-1bz--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1bz](../../users/bbugyi200/machines/apollo/hoods/bob-cli-1bz/README.md) / [bob-cli-1bz](../../sessions/bbugyi200.apollo.bob-cli-1bz.md) / bob-cli-1bz--review

**Global name:** `bbugyi200.apollo.bob-cli-1bz--review` · **State:** completed · **Source run:** `run-e1cd843ace08b3a21927610b71c455a1`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-1bz

## Summary

- Bead: [bob-cli-1bz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bz/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2027-01-01T22:58:44.541385+00:00 → 2027-01-01T23:06:32.976318+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Clarified that room for a whole agent comes first, since 0 free can still mean 15% free and a zero limit yields no percentage., Specified rounding checks at 12.5% and 99.7% so the row and pick summa… |

#### grill_notes

```yaml
- Clarified that room for a whole agent comes first, since 0 free can still mean 15% free and a zero limit yields no percentage.
- Specified rounding checks at 12.5% and 99.7% so the row and pick summary agree without changing how Bob ranks machines.
- Kept pacing separate from the presence of a pick because excluding every machine still calls for exclusion labels.
- Added stale.auto_note so exclusions survive expiry and failed-check labels leave with the cached reading without Swift interpreting the words.
- Reused Bob’s pick detail and made unchecked picks expire three minutes after report time because a fallback can outlast its cached reading.
- Covered missing deadlines, malformed fields, independent expiries and two notes on one row so older reports stay usable and marks disappear on time.
- Qualified the tooltip by the menu bar setting and limited gap removal to new columns to preserve the existing layout.
- Isolated fixture config and cache per case and seeded a successful fetch before failure to reproduce a live cached reading safely.
- Specified one heavy compile at a time on 16 GB hosts because concurrent compiles can exhaust memory.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
