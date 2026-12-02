# Session: bob-cli-sd.4.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-sd](../users/bbugyi200/machines/athena/hoods/bob-cli-sd/README.md) / bob-cli-sd.4.1.1

Owner: `bbugyi200.athena` · Hood: `bob-cli-sd` · Members: 5 · Bead: [bob-cli-sd.4.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.4.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sd.4.1.1--mon-0 [completed]"]
  n1["bob-cli-sd.4.1.1--plan [completed]"]
  n0 --> n1
  n2["bob-cli-sd.4.1.1--2 [completed]"]
  n0 --> n2
  n3["bob-cli-sd.4.1.1--mon [failed]"]
  n0 --> n3
  n4["bob-cli-sd.4.1.1--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-sd.4.1.1--mon-0 | completed | grok-4.6 / grok | 2026-12-01T00:11:20.107658+00:00 → 2026-12-01T00:22:20.149477+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-sd.4.1.1--plan | completed | grok-4.6 / grok | 2026-11-30T23:23:06.258737+00:00 → 2026-11-30T23:58:24.292184+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-sd.4.1.1--2 | completed | grok-4.6 / grok | 2026-12-01T00:22:19.775275+00:00 → 2026-12-01T00:39:05.624508+00:00 | [1](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--2/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--2/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-sd.4.1.1--mon | failed | grok-4.6 / grok | 2026-11-30T23:57:00.771668+00:00 → 2026-12-01T00:02:38.994914+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-sd.4.1.1--1 | completed | grok-4.6 / grok | 2026-12-01T00:02:38.624816+00:00 → 2026-12-01T00:13:08.456622+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.1--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`7266182`](https://github.com/bobs-org/bob-cli/commit/72661824c4e98edb5d55e32e84ae38dda3bfd02b) | refactor(task-merge): extract shared dependent-move planner | 2026-11-30 19:38:26 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sd.4](bbugyi200.athena.bob-cli-sd.4.md) (session · 3) | ancestor | active 1, completed 2 |
| [bob-cli-sd.4.1.2](../agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | bob-cli-sd.4.1 hood | completed |
| [bob-cli-sd.4.1.3](bbugyi200.athena.bob-cli-sd.4.1.3.md) (session · 3) | bob-cli-sd.4.1 hood | completed 3 |
| [bob-cli-sd.4.1.land](bbugyi200.athena.bob-cli-sd.4.1.land.md) (session · 5) | bob-cli-sd.4.1 hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.land](../agents/bbugyi200.athena.bob-cli-sd.4.1.land/README.md) | bob-cli-sd.4.1 hood | completed |
| [bob-cli-sd.1](../agents/bbugyi200.athena.bob-cli-sd.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.10](bbugyi200.athena.bob-cli-sd.10.md) (session · 2) | bob-cli-sd hood | completed 1, failed 1 |
| [bob-cli-sd.10](../agents/bbugyi200.athena.bob-cli-sd.10/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.2](../agents/bbugyi200.athena.bob-cli-sd.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.3](../agents/bbugyi200.athena.bob-cli-sd.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5](bbugyi200.athena.bob-cli-sd.5.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.5.1.1](../agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.2](../agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.3](bbugyi200.athena.bob-cli-sd.5.1.3.md) (session · 4) | bob-cli-sd hood | active 1, completed 1, failed 2 |
| [bob-cli-sd.5.1.3](../agents/bbugyi200.athena.bob-cli-sd.5.1.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.4](bbugyi200.athena.bob-cli-sd.5.1.4.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.5.1.land](bbugyi200.athena.bob-cli-sd.5.1.land.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.6](bbugyi200.athena.bob-cli-sd.6.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.6.1.1](bbugyi200.athena.bob-cli-sd.6.1.1.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.6.1.2](bbugyi200.athena.bob-cli-sd.6.1.2.md) (session · 7) | bob-cli-sd hood | completed 5, failed 2 |
| [bob-cli-sd.6.1.land](bbugyi200.athena.bob-cli-sd.6.1.land.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.7](bbugyi200.athena.bob-cli-sd.7.md) (session · 5) | bob-cli-sd hood | completed 5 |
| [bob-cli-sd.8](../agents/bbugyi200.athena.bob-cli-sd.8/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9](bbugyi200.athena.bob-cli-sd.9.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.9.1.1](../agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.2](../agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.3](bbugyi200.athena.bob-cli-sd.9.1.3.md) (session · 13) | bob-cli-sd hood | completed 8, failed 5 |
| [bob-cli-sd.9.1.4](../agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.land](bbugyi200.athena.bob-cli-sd.9.1.land.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.land](bbugyi200.athena.bob-cli-sd.land.md) (session · 3) | bob-cli-sd hood | active 2, completed 1 |
