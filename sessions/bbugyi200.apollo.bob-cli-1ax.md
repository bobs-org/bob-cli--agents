# Session: bob-cli-1ax

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1ax](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) / bob-cli-1ax

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1ax` · Members: 4 · Bead: [bob-cli-1ax](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ax/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1ax--review [completed]"]
  n1["bob-cli-1ax--plan [completed]"]
  n0 --> n1
  n2["bob-cli-1ax--mon [completed]"]
  n0 --> n2
  n3["bob-cli-1ax--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-1ax--review | completed | gpt-6.3-astra / codex | 2026-12-30T03:56:30.540905+00:00 → 2026-12-30T04:07:59.375308+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax--review/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1ax--plan | completed | opus / claude | 2026-12-30T03:41:32.537397+00:00 → 2026-12-30T04:07:59.375308+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1ax--mon | completed | gpt-6.3-astra / codex | 2026-12-30T04:09:56.044593+00:00 → 2026-12-30T04:14:34.236323+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax--mon/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1ax--gate | completed | gpt-6.3-astra / codex | 2026-12-30T04:09:32.735035+00:00 → 2026-12-30T04:10:09.679489+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax--gate/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Matched Obsidian’s agent priority, tie breaks, machine fallback and sighting cutoffs so the panel picks the same robot and pip., Separated the robot from the waiting count because a run sent back fo… |

#### grill_notes

**Role:** `review`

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

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1ax.1.1](../agents/bbugyi200.apollo.bob-cli-1ax.1.1/README.md) | descendant | completed |
| [bob-cli-1ax.1.2](bbugyi200.apollo.bob-cli-1ax.1.2.md) (session · 4) | descendant | active 1, completed 2, failed 1 |
| [bob-cli-1ax.1.2](../agents/bbugyi200.apollo.bob-cli-1ax.1.2/README.md) | descendant | waiting |
| [bob-cli-1ax.1.3](bbugyi200.apollo.bob-cli-1ax.1.3.md) (session · 9) | descendant | completed 4, failed 4, waiting 1 |
| [bob-cli-1ax.1.3](../agents/bbugyi200.apollo.bob-cli-1ax.1.3/README.md) | descendant | active |
| [bob-cli-1ax.1.4](bbugyi200.apollo.bob-cli-1ax.1.4.md) (session · 7) | descendant | completed 6, failed 1 |
| [bob-cli-1ax.1.5](bbugyi200.apollo.bob-cli-1ax.1.5.md) (session · 3) | descendant | completed 2, failed 1 |
| [bob-cli-1ax.1.6](../agents/bbugyi200.apollo.bob-cli-1ax.1.6/README.md) | descendant | waiting |
| [bob-cli-1ax.1.7](../agents/bbugyi200.apollo.bob-cli-1ax.1.7/README.md) | descendant | waiting |
| [bob-cli-1ax.1.8](../agents/bbugyi200.apollo.bob-cli-1ax.1.8/README.md) | descendant | completed |
| [bob-cli-1ax.1.9](../agents/bbugyi200.apollo.bob-cli-1ax.1.9/README.md) | descendant | waiting |
| [bob-cli-1ax.1.land](../agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) | descendant | waiting |
