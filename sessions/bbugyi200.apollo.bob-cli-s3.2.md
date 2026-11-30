# Session: bob-cli-s3.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s3](../users/bbugyi200/machines/apollo/hoods/bob-cli-s3/README.md) / bob-cli-s3.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s3` · Members: 7 · Bead: [bob-cli-s3.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s3.2--gate [completed]"]
  n1["bob-cli-s3.2--code [completed]"]
  n0 --> n1
  n2["bob-cli-s3.2--mon [failed]"]
  n0 --> n2
  n3["bob-cli-s3.2--2 [completed]"]
  n0 --> n3
  n4["bob-cli-s3.2--plan [completed]"]
  n0 --> n4
  n5["bob-cli-s3.2--1 [completed]"]
  n0 --> n5
  n6["bob-cli-s3.2--mon-0 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-s3.2--gate | completed | gpt-6-astra / codex | 2026-11-29T20:42:49.408721+00:00 → 2026-11-29T20:42:57.001173+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-s3.2--code | completed | grok-4.6 / grok | 2026-11-29T20:43:35.147129+00:00 → 2026-11-29T23:36:43.870323+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-s3.2--mon | failed | grok-4.6 / grok | 2026-11-29T23:33:14.088761+00:00 → 2026-11-29T23:47:42.945768+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-s3.2--2 | completed | grok-4.6 / grok | 2026-11-30T00:16:53.773613+00:00 → 2026-11-30T00:22:51.614194+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s3.2--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.2--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--2/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s3.2--plan | completed | gpt-6-astra / codex | 2026-11-29T20:36:58.847925+00:00 → 2026-11-29T23:36:43.870323+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s3.2--1 | completed | grok-4.6 / grok | 2026-11-29T23:47:42.654248+00:00 → 2026-11-30T00:06:32.409320+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-s3.2--mon-0 | completed | grok-4.6 / grok | 2026-11-30T00:05:17.459764+00:00 → 2026-11-30T00:16:54.127974+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.2--mon-0/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`98d476c`](https://github.com/bobs-org/bob-cli/commit/98d476cc3ae54cdc1f7800ab1499408795099cec) | feat(capture)!: apply %s/%p/%z task directives at either edge | 2026-11-29 19:21:25 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s3.1](../agents/bbugyi200.apollo.bob-cli-s3.1/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.3](bbugyi200.apollo.bob-cli-s3.3.md) (session · 3) | bob-cli-s3 hood | completed 3 |
| [bob-cli-s3.4](bbugyi200.apollo.bob-cli-s3.4.md) (session · 7) | bob-cli-s3 hood | completed 6, failed 1 |
| [bob-cli-s3.5](../agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.6](bbugyi200.apollo.bob-cli-s3.6.md) (session · 5) | bob-cli-s3 hood | completed 4, failed 1 |
| [bob-cli-s3.land](bbugyi200.apollo.bob-cli-s3.land.md) (session · 3) | bob-cli-s3 hood | active 2, completed 1 |
