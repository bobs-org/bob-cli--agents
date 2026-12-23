# Session: bob-cli-13b.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-13b](../users/bbugyi200/machines/apollo/hoods/bob-cli-13b/README.md) / bob-cli-13b.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-13b` · Members: 5 · Bead: [bob-cli-13b.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/bob-cli-13b.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-13b.2--plan [completed]"]
  n1["bob-cli-13b.2--mon [failed]"]
  n0 --> n1
  n2["bob-cli-13b.2--2 [completed]"]
  n0 --> n2
  n3["bob-cli-13b.2--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-13b.2--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-13b.2--plan | completed | opus / claude | 2026-12-22T18:28:03.370335+00:00 → 2026-12-22T18:53:38.349467+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.2--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-13b.2--mon | failed | opus / claude | 2026-12-22T18:52:57.172371+00:00 → 2026-12-22T23:47:20.675683+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.2--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-13b.2--2 | completed | opus / claude | 2026-12-23T03:46:52.194521+00:00 → 2026-12-23T04:06:12.129146+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.2--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.2--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-13b.2--mon-0 | failed | opus / claude | 2026-12-23T00:02:09.240339+00:00 → 2026-12-23T03:42:38.096646+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.2--mon-0/chat.md) |
| <a id="member-1"></a>1 | bob-cli-13b.2--1 | completed | opus / claude | 2026-12-22T23:47:21.526698+00:00 → 2026-12-23T00:04:19.830042+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-13b.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.2--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`d2e9eba`](https://github.com/bobs-org/bob-cli/commit/d2e9ebaa0e7c7b0a8eae5ca9896bd689da93eecb) | fix(ci): keep macos-ci-check alive through rate limits and long queues | 2026-12-22 19:02:53 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-13b.1](bbugyi200.apollo.bob-cli-13b.1.md) (session · 7) | bob-cli-13b hood | completed 5, failed 2 |
| [bob-cli-13b.3](bbugyi200.apollo.bob-cli-13b.3.md) (session · 4) | bob-cli-13b hood | active 1, completed 3 |
| [bob-cli-13b.4](bbugyi200.apollo.bob-cli-13b.4.md) (session · 4) | bob-cli-13b hood | active 1, completed 2, failed 1 |
| [bob-cli-13b.land](../agents/bbugyi200.apollo.bob-cli-13b.land/README.md) | bob-cli-13b hood | waiting |
