# Session: bob-cli-125.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-125](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) / bob-cli-125.1.1

Owner: `bbugyi200.athena` · Hood: `bob-cli-125` · Members: 3 · Bead: [bob-cli-125.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-125/bob-cli-125.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-125.1.1--mon [failed]"]
  n1["bob-cli-125.1.1--1 [active]"]
  n0 --> n1
  n2["bob-cli-125.1.1--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-125.1.1--mon | failed | opus / claude | 2026-12-22T02:42:25.794965+00:00 → 2026-12-22T04:03:43.092001+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-125.1.1--1 | active | opus / claude | 2026-12-22T04:23:27.279764+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.1--1/prompt.md) | — |
| <a id="member-plan"></a>plan | bob-cli-125.1.1--plan | completed | opus / claude | 2026-12-22T02:05:37.238670+00:00 → 2026-12-22T02:43:48.308801+00:00 | [1](../agents/bbugyi200.athena.bob-cli-125.1.1--plan/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.1--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| plan | bob-cli | [`6ba5590`](https://github.com/bobs-org/bob-cli/commit/6ba5590ddb27f0965583c35277c5eea53cea3e01) | fix: repair CI and report a target's machine in capture dry runs | 2026-12-21 21:43:03 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-125](bbugyi200.athena.bob-cli-125.md) (session · 4) | ancestor | completed 4 |
| [bob-cli-125.1.2](bbugyi200.athena.bob-cli-125.1.2.md) (session · 3) | bob-cli-125.1 hood | active 1, completed 1, failed 1 |
| [bob-cli-125.1.3](../agents/bbugyi200.athena.bob-cli-125.1.3/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.1.4](../agents/bbugyi200.athena.bob-cli-125.1.4/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.1.5](bbugyi200.athena.bob-cli-125.1.5.md) (session · 3) | bob-cli-125.1 hood | completed 3 |
| [bob-cli-125.1.6](../agents/bbugyi200.athena.bob-cli-125.1.6/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.1.land](../agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) | ancestor hood | — |
