# Agent: bob-cli-1b0--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [athena](../../users/bbugyi200/machines/athena/README.md) / [bob-cli-1b0](../../users/bbugyi200/machines/athena/hoods/bob-cli-1b0/README.md) / [bob-cli-1b0](../../sessions/bbugyi200.athena.bob-cli-1b0.md) / bob-cli-1b0--review

**Global name:** `bbugyi200.athena.bob-cli-1b0--review` · **State:** completed · **Source run:** `run-8dc6962f63345774857fe2121887eb93`

**Owner:** `bbugyi200.athena` · **Project:** bob-cli · **Hood:** bob-cli-1b0

## Summary

- Bead: [bob-cli-1b0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b0/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-31T01:03:48.054315+00:00 → 2026-12-31T01:14:25.174144+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Planned support for schemas 2 and 3 in the Refs plan fetcher because it currently rejects bob’s schema 3. Schema 4 will test rejection., Specified direct child links, live snoozes and legacy tracker… |

#### grill_notes

```yaml
- Planned support for schemas 2 and 3 in the Refs plan fetcher because it currently rejects bob’s schema 3. Schema 4 will test rejection.
- Specified direct child links, live snoozes and legacy trackers so nested notes, blocked snoozes and missing #task tags are handled correctly.
- Kept the reports choice and required checking reverse links against authored links because stale LINKED FROM or BLOCKS lines can point to unrelated PDFs.
- Defined time formats, ordering and duplicate winners so each PDF has a consistent position, caption and inspector explanation.
- Confined Daily to plan JSON and specified scan reuse to avoid extra work in capture and hooks.
- Added Bob’s configured time zone and separate loading, failure and unsupported states so the cache expires at the right midnight and an old cache cannot imply an old bob.
- Covered plan-only updates, scans, renames and both fetch orders so eligible rows appear without Return opening a neighbour after selection loss.
- Specified where to swallow repeat events and how to test the key window and Edit menu so Daily and Duplicate can safely share Command-D.
- Specified the refs-rank inputs, note paths and documentation so the result can be checked against the daily note even when titles repeat.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
