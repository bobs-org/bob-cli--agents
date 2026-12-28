# Session: bob-cli-195.1.6

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-195](../users/bbugyi200/machines/apollo/hoods/bob-cli-195/README.md) / bob-cli-195.1.6

Owner: `bbugyi200.apollo` · Hood: `bob-cli-195` · Members: 5 · Bead: [bob-cli-195.1.6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-195/bob-cli-195.1.6.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-195.1.6--1 [completed]"]
  n1["bob-cli-195.1.6--2 [completed]"]
  n0 --> n1
  n2["bob-cli-195.1.6--plan [completed]"]
  n0 --> n2
  n3["bob-cli-195.1.6--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-195.1.6--mon [failed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | bob-cli-195.1.6--1 | completed | gpt-6.3-astra / codex | 2026-12-28T12:48:11.374586+00:00 → 2026-12-28T12:54:16.188687+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-195.1.6--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-195.1.6--1/chat.md) |
| <a id="member-2"></a>2 | bob-cli-195.1.6--2 | completed | gpt-6.3-astra / codex | 2026-12-28T13:53:15.672601+00:00 → 2026-12-28T15:01:53.472686+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-195.1.6--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-195.1.6--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-195.1.6--2/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-195.1.6--plan | completed | gpt-6.3-astra / codex | 2026-12-28T11:52:15.164351+00:00 → 2026-12-28T12:35:55.018857+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-195.1.6--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-195.1.6--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-195.1.6--mon-0 | failed | gpt-6.3-astra / codex | 2026-12-28T12:53:04.014782+00:00 → 2026-12-28T13:52:49.099425+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-195.1.6--mon-0/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-195.1.6--mon | failed | gpt-6.3-astra / codex | 2026-12-28T12:34:52.067290+00:00 → 2026-12-28T12:47:42.907946+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-195.1.6--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`d0d1c4a`](https://github.com/bobs-org/bob-cli/commit/d0d1c4a47ce14a38761eeb158652bc34993b86fb) | feat(tasks): include the Agent Card accept message in close-after dry runs | 2026-12-28 09:59:24 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-195.1.1](../agents/bbugyi200.apollo.bob-cli-195.1.1/README.md) | bob-cli-195.1 hood | completed |
| [bob-cli-195.1.2](../agents/bbugyi200.apollo.bob-cli-195.1.2/README.md) | bob-cli-195.1 hood | completed |
| [bob-cli-195.1.3](../agents/bbugyi200.apollo.bob-cli-195.1.3/README.md) | bob-cli-195.1 hood | completed |
| [bob-cli-195.1.4](bbugyi200.apollo.bob-cli-195.1.4.md) (session · 3) | bob-cli-195.1 hood | completed 3 |
| [bob-cli-195.1.5](../agents/bbugyi200.apollo.bob-cli-195.1.5/README.md) | bob-cli-195.1 hood | completed |
| [bob-cli-195.1.7](bbugyi200.apollo.bob-cli-195.1.7.md) (session · 9) | bob-cli-195.1 hood | completed 7, failed 2 |
| [bob-cli-195.1.8](bbugyi200.apollo.bob-cli-195.1.8.md) (session · 9) | bob-cli-195.1 hood | active 1, completed 8 |
| [bob-cli-195.1.land](../agents/bbugyi200.apollo.bob-cli-195.1.land/README.md) | bob-cli-195.1 hood | waiting |
| [bob-cli-195.](../users/bbugyi200/machines/apollo/hoods/bob-cli-195/README.md) | ancestor hood | — |
