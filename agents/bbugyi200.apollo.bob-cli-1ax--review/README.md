# Agent: bob-cli-1ax--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1ax](../../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) / [bob-cli-1ax](../../sessions/bbugyi200.apollo.bob-cli-1ax.md) / bob-cli-1ax--review

**Global name:** `bbugyi200.apollo.bob-cli-1ax--review` · **State:** completed · **Source run:** `run-1a4e4f4cdd9395f155178ada85f9325f`

**Owner:** `bbugyi200.apollo` · **Project:** bob-cli · **Hood:** bob-cli-1ax

## Summary

- Bead: [bob-cli-1ax](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ax/README.md)
- Epic: [bob-cli-1ax.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ax/bob-cli-1ax.1.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-30T03:56:30.540905+00:00 → 2026-12-30T04:07:59.375308+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Matched Obsidian’s agent priority, tie breaks, machine fallback and sighting cutoffs so the panel picks the same robot and pip., Separated the robot from the waiting count because a run sent back fo… |

#### grill_notes

```yaml
- Matched Obsidian’s agent priority, tie breaks, machine fallback and sighting cutoffs so the panel picks the same robot and pip.
- Separated the robot from the waiting count because a run sent back for changes can still show a robot without counting in `a`.
- Added draw order and a text warning flag to the JSON so Swift can merge reports and style unknown machines without guessing.
- Separated card state before an operation from final staged rows so completing a task keeps the robot on the card only.
- Covered subtask titles, no-row task previews and UTF-8 offsets so marks survive title cleanup, indentation and strikethrough.
- Corrected the 39.9 ms figure to a whole preview and separated task, agent and clock reads so the performance guards measure the right work.
- Added warm-cache and agent-only edit checks plus Mac timing limits so stale marks and picker slowdowns are detectable.
- Included project move rows and sized Mac picker work as medium because several search indexes must preserve agent and bead matches.
- Added a failing example for an uncatalogued plugin widget so the catalog guard proves it can catch omissions.
- Split the walks report from its Mac integration so the missing dependency facts and shared vectors land before Swift consumes them.
- Matched walks marks by day, ledger line, path and block ID so an embed cannot inherit marks from a plain link to the same task.
- Added governing decisions and fixture coverage for unavailable live states so verification stays read-only and repeatable.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1ax.1.1](../bbugyi200.apollo.bob-cli-1ax.1.1/README.md) | descendant | completed |
| [bob-cli-1ax.1.2](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.2.md) (session · 5) | descendant | completed 4, failed 1 |
| [bob-cli-1ax.1.3](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.3.md) (session · 9) | descendant | completed 4, failed 4, waiting 1 |
| [bob-cli-1ax.1.3](../bbugyi200.apollo.bob-cli-1ax.1.3/README.md) | descendant | completed |
| [bob-cli-1ax.1.4](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.4.md) (session · 7) | descendant | completed 6, failed 1 |
| [bob-cli-1ax.1.5](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.5.md) (session · 3) | descendant | completed 2, failed 1 |
| [bob-cli-1ax.1.6](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.6.md) (session · 8) | descendant | active 1, completed 5, failed 2 |
| [bob-cli-1ax.1.7](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.7.md) (session · 11) | descendant | completed 9, failed 2 |
| [bob-cli-1ax.1.8](../bbugyi200.apollo.bob-cli-1ax.1.8/README.md) | descendant | completed |
| [bob-cli-1ax.1.9](../../sessions/bbugyi200.apollo.bob-cli-1ax.1.9.md) (session · 5) | descendant | completed 5 |
| [bob-cli-1ax.1.land](../bbugyi200.apollo.bob-cli-1ax.1.land/README.md) | descendant | waiting |
