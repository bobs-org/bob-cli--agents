# Session: bob-cli-1au

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1au](../users/bbugyi200/machines/apollo/hoods/bob-cli-1au/README.md) / bob-cli-1au

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1au` · Members: 4 · Bead: [bob-cli-1au](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1au/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1au--mon [completed]"]
  n1["bob-cli-1au--review [completed]"]
  n0 --> n1
  n2["bob-cli-1au--gate [completed]"]
  n0 --> n2
  n3["bob-cli-1au--plan [dismissed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-1au--mon | completed | gpt-6.3-astra / codex | 2026-12-30T02:56:09.455020+00:00 → 2026-12-30T03:01:50.787586+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1au--mon/chat.md) |
| <a id="member-review"></a>review | bob-cli-1au--review | completed | gpt-6.3-astra / codex | 2026-12-30T02:44:40.420209+00:00 → 2026-12-30T02:53:26.667195+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1au--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1au--gate | completed | gpt-6.3-astra / codex | 2026-12-30T02:55:17.895651+00:00 → 2026-12-30T02:56:24.432051+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1au--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1au--plan | dismissed | opus / claude | 2026-12-29T21:29:44.797744 → 2026-12-29T21:53:27.115452 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1au--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1au--plan/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Matched the mock-up to Go To’s filtered rows because its task list has no note counts., Corrected the copy rules because Bob keeps personal tags and prose dates., Required lookup and copying from on… |

#### grill_notes

**Role:** `review`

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

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1au.1.1](../agents/bbugyi200.apollo.bob-cli-1au.1.1/README.md) | descendant | completed |
| [bob-cli-1au.1.2](bbugyi200.apollo.bob-cli-1au.1.2.md) (session · 9) | descendant | completed 7, failed 2 |
| [bob-cli-1au.1.land](bbugyi200.apollo.bob-cli-1au.1.land.md) (session · 5) | descendant | completed 4, dismissed 1 |
