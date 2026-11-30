# Session: bob-cli-s3.6

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s3](../users/bbugyi200/machines/apollo/hoods/bob-cli-s3/README.md) / bob-cli-s3.6

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s3` · Members: 5 · Bead: [bob-cli-s3.6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.6.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s3.6--2 [completed]"]
  n1["bob-cli-s3.6--mon-0 [completed]"]
  n0 --> n1
  n2["bob-cli-s3.6--mon [failed]"]
  n0 --> n2
  n3["bob-cli-s3.6--1 [completed]"]
  n0 --> n3
  n4["bob-cli-s3.6--plan [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-2"></a>2 | bob-cli-s3.6--2 | completed | grok-4.6 / grok | 2026-11-30T05:29:59.884275+00:00 → 2026-11-30T05:33:52.275957+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.6--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.6--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-s3.6--mon-0 | completed | grok-4.6 / grok | 2026-11-30T05:02:32.745699+00:00 → 2026-11-30T05:29:59.917490+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.6--mon-0/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-s3.6--mon | failed | grok-4.6 / grok | 2026-11-30T04:33:32.440616+00:00 → 2026-11-30T04:56:46.600197+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.6--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s3.6--1 | completed | grok-4.6 / grok | 2026-11-30T04:56:46.391448+00:00 → 2026-11-30T05:03:31.305724+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.6--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.6--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s3.6--plan | completed | grok-4.6 / grok | 2026-11-30T04:11:00.915852+00:00 → 2026-11-30T04:35:23.597927+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.6--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.6--plan/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s3.1](../agents/bbugyi200.apollo.bob-cli-s3.1/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.2](bbugyi200.apollo.bob-cli-s3.2.md) (session · 7) | bob-cli-s3 hood | completed 6, failed 1 |
| [bob-cli-s3.3](bbugyi200.apollo.bob-cli-s3.3.md) (session · 3) | bob-cli-s3 hood | completed 3 |
| [bob-cli-s3.4](bbugyi200.apollo.bob-cli-s3.4.md) (session · 7) | bob-cli-s3 hood | completed 6, failed 1 |
| [bob-cli-s3.5](../agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.land](bbugyi200.apollo.bob-cli-s3.land.md) (session · 3) | bob-cli-s3 hood | active 2, completed 1 |
