# Session: bob-cli-19i

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-19i](../users/bbugyi200/machines/apollo/hoods/bob-cli-19i/README.md) / bob-cli-19i

Owner: `bbugyi200.apollo` · Hood: `bob-cli-19i` · Members: 4 · Bead: [bob-cli-19i](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19i/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19i--plan [completed]"]
  n1["bob-cli-19i--mon [completed]"]
  n0 --> n1
  n2["bob-cli-19i--gate [completed]"]
  n0 --> n2
  n3["bob-cli-19i--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-19i--plan | completed | opus / claude | 2026-12-28T15:23:49.029916+00:00 → 2026-12-28T15:51:46.034802+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19i--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19i--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-19i--mon | completed | gpt-6.3-astra / codex | 2026-12-28T16:12:27.384891+00:00 → 2026-12-28T16:19:04.348069+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19i--mon/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-19i--gate | completed | gpt-6.3-astra / codex | 2026-12-28T16:12:07.126425+00:00 → 2026-12-28T16:12:39.285800+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19i--gate/chat.md) |
| <a id="member-review"></a>review | bob-cli-19i--review | completed | gpt-6.3-astra / codex | 2026-12-28T15:39:14.391637+00:00 → 2026-12-28T15:51:46.034802+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19i--review/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Specified exact ^ref detection during scanning and masking inline code because the evaluator loses block IDs and the tag parser can match examples., Added GMAIL → REVIEW → REF tests and narrowed age… |

#### grill_notes

**Role:** `review`

```yaml
- Specified exact ^ref detection during scanning and masking inline code because the evaluator loses block IDs and the tag parser can match examples.
- Added GMAIL → REVIEW → REF tests and narrowed agent refreshes so waiting agents remain visible without rebuilding GMAIL rows.
- Clarified the REVIEW record correction because a reading task with an unreadable agent now falls back to REF.
- Limited the close-after hint to direct, unambiguous matches in the warm index for one Done landing because only Bob can decide what closes.
- Kept hints out of saved exclusions because the walk counts those as answers, which could hide a due report or falsely clear the review.
- Required ordinary navigation when no other landing is legal so a held report stays reachable and checklist boundaries still apply.
- Added ordering, footer and journal checks because note grouping can move rows and the displayed tier affects keep_rate.
- Corrected packaging and deployment guidance because Cargo already omits *_tests.rs and changed plugins need a sync.
- Consolidated the queue comparison on one dated snapshot so a change in rank cannot hide a changed or missing row.
- Required both label settings in the rollout check because creating a closed-after link and acting on it are configured separately.
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19i.1.1](../agents/bbugyi200.apollo.bob-cli-19i.1.1/README.md) | descendant | completed |
| [bob-cli-19i.1.2](../agents/bbugyi200.apollo.bob-cli-19i.1.2/README.md) | descendant | completed |
| [bob-cli-19i.1.3](bbugyi200.apollo.bob-cli-19i.1.3.md) (session · 5) | descendant | completed 5 |
| [bob-cli-19i.1.4](../agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md) | descendant | completed |
| [bob-cli-19i.1.5](bbugyi200.apollo.bob-cli-19i.1.5.md) (session · 2) | descendant | active 1, completed 1 |
| [bob-cli-19i.1.land](../agents/bbugyi200.apollo.bob-cli-19i.1.land/README.md) | descendant | waiting |
