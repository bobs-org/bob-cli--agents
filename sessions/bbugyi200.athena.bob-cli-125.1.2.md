# Session: bob-cli-125.1.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-125](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) / bob-cli-125.1.2

Owner: `bbugyi200.athena` · Hood: `bob-cli-125` · Members: 5 · Bead: [bob-cli-125.1.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-125/bob-cli-125.1.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-125.1.2--1 [completed]"]
  n1["bob-cli-125.1.2--mon-0 [failed]"]
  n0 --> n1
  n2["bob-cli-125.1.2--plan [completed]"]
  n0 --> n2
  n3["bob-cli-125.1.2--2 [completed]"]
  n0 --> n3
  n4["bob-cli-125.1.2--mon [failed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | bob-cli-125.1.2--1 | completed | opus / claude | 2026-12-22T04:18:22.071783+00:00 → 2026-12-22T04:26:12.631734+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.2--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.2--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-125.1.2--mon-0 | failed | opus / claude | 2026-12-22T04:25:08.836319+00:00 → 2026-12-22T05:32:12.265841+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.2--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-125.1.2--plan | completed | opus / claude | 2026-12-22T02:05:28.922853+00:00 → 2026-12-22T02:36:57.161836+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.2--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.2--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-125.1.2--2 | completed | opus / claude | 2026-12-22T05:33:02.975145+00:00 → 2026-12-22T05:43:08.091087+00:00 | [1](../agents/bbugyi200.athena.bob-cli-125.1.2--2/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.2--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.2--2/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-125.1.2--mon | failed | opus / claude | 2026-12-22T02:36:05.578413+00:00 → 2026-12-22T03:51:56.246976+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.2--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`a82ee82`](https://github.com/bobs-org/bob-cli/commit/a82ee82e92d4a1ae0f9f7eae9978e09faaf4e011) | feat(ci): retry missing runners and reuse green trees in macos-ci-check | 2026-12-22 00:41:52 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-125](bbugyi200.athena.bob-cli-125.md) (session · 4) | ancestor | completed 4 |
| [bob-cli-125.1.1](bbugyi200.athena.bob-cli-125.1.1.md) (session · 5) | bob-cli-125.1 hood | completed 3, failed 2 |
| [bob-cli-125.1.3](bbugyi200.athena.bob-cli-125.1.3.md) (session · 7) | bob-cli-125.1 hood | completed 4, failed 3 |
| [bob-cli-125.1.4](bbugyi200.athena.bob-cli-125.1.4.md) (session · 7) | bob-cli-125.1 hood | completed 4, failed 3 |
| [bob-cli-125.1.5](bbugyi200.athena.bob-cli-125.1.5.md) (session · 3) | bob-cli-125.1 hood | completed 3 |
| [bob-cli-125.1.6](bbugyi200.athena.bob-cli-125.1.6.md) (session · 4) | bob-cli-125.1 hood | active 1, completed 2, failed 1 |
| [bob-cli-125.1.land](../agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) | ancestor hood | — |
