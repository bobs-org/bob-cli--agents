# Session: bob-cli-s0.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s0](../users/bbugyi200/machines/apollo/hoods/bob-cli-s0/README.md) / bob-cli-s0.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s0` · Members: 5 · Bead: [bob-cli-s0.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s0/bob-cli-s0.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s0.1--mon-0 [completed]"]
  n1["bob-cli-s0.1--1 [completed]"]
  n0 --> n1
  n2["bob-cli-s0.1--plan [completed]"]
  n0 --> n2
  n3["bob-cli-s0.1--mon [failed]"]
  n0 --> n3
  n4["bob-cli-s0.1--2 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-s0.1--mon-0 | completed | grok-4.6 / grok | 2026-11-29T17:15:15.840260+00:00 → 2026-11-29T17:28:13.681396+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.1--mon-0/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s0.1--1 | completed | grok-4.6 / grok | 2026-11-29T17:00:28.101118+00:00 → 2026-11-29T17:17:15.559434+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.1--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s0.1--plan | completed | grok-4.6 / grok | 2026-11-29T16:34:36.228911+00:00 → 2026-11-29T16:55:04.900203+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.1--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-s0.1--mon | failed | grok-4.6 / grok | 2026-11-29T16:53:28.307074+00:00 → 2026-11-29T17:00:28.555994+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.1--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-s0.1--2 | completed | grok-4.6 / grok | 2026-11-29T17:28:13.314049+00:00 → 2026-11-29T17:48:39.045193+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s0.1--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.1--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.1--2/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`0b5ea0f`](https://github.com/bobs-org/bob-cli/commit/0b5ea0fd569620aab3cb6f300092a311732d76bf) | feat(capture): type # from an item-start backslash | 2026-11-29 12:47:43 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s0.2](bbugyi200.apollo.bob-cli-s0.2.md) (session · 9) | bob-cli-s0 hood | completed 6, failed 3 |
| [bob-cli-s0.land](bbugyi200.apollo.bob-cli-s0.land.md) (session · 16) | bob-cli-s0 hood | active 1, completed 10, failed 5 |
