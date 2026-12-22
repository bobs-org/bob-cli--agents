# Session: bob-cli-125.1.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-125](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) / bob-cli-125.1.4

Owner: `bbugyi200.athena` · Hood: `bob-cli-125` · Members: 7 · Bead: [bob-cli-125.1.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-125/bob-cli-125.1.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-125.1.4--2 [completed]"]
  n1["bob-cli-125.1.4--1 [completed]"]
  n0 --> n1
  n2["bob-cli-125.1.4--mon [failed]"]
  n0 --> n2
  n3["bob-cli-125.1.4--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-125.1.4--plan [completed]"]
  n0 --> n4
  n5["bob-cli-125.1.4--3 [completed]"]
  n0 --> n5
  n6["bob-cli-125.1.4--mon-1 [failed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-2"></a>2 | bob-cli-125.1.4--2 | completed | opus / claude | 2026-12-22T08:18:26.260546+00:00 → 2026-12-22T08:43:52.025730+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.4--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-125.1.4--1 | completed | opus / claude | 2026-12-22T06:52:13.183404+00:00 → 2026-12-22T07:16:38.845109+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.4--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-125.1.4--mon | failed | opus / claude | 2026-12-22T06:29:57.155290+00:00 → 2026-12-22T06:52:13.646481+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--mon/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-125.1.4--mon-0 | failed | opus / claude | 2026-12-22T07:15:56.903477+00:00 → 2026-12-22T08:18:26.398160+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-125.1.4--plan | completed | opus / claude | 2026-12-22T05:47:24.232836+00:00 → 2026-12-22T06:30:44.444632+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.4--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--plan/chat.md) |
| <a id="member-3"></a>3 | bob-cli-125.1.4--3 | completed | opus / claude | 2026-12-22T09:54:23.359529+00:00 → 2026-12-22T10:03:31.283344+00:00 | [1](../agents/bbugyi200.athena.bob-cli-125.1.4--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-125.1.4--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--3/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-125.1.4--mon-1 | failed | opus / claude | 2026-12-22T08:43:15.649622+00:00 → 2026-12-22T09:54:23.625782+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-125.1.4--mon-1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`8c433fe`](https://github.com/bobs-org/bob-cli/commit/8c433fe21706fd1b5aa35717a7b7e09be590222b) | ci: split tests by compiler memory and give macOS its own workflow | 2026-12-22 05:02:56 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-125](bbugyi200.athena.bob-cli-125.md) (session · 4) | ancestor | completed 4 |
| [bob-cli-125.1.1](bbugyi200.athena.bob-cli-125.1.1.md) (session · 5) | bob-cli-125.1 hood | completed 3, failed 2 |
| [bob-cli-125.1.2](bbugyi200.athena.bob-cli-125.1.2.md) (session · 5) | bob-cli-125.1 hood | completed 3, failed 2 |
| [bob-cli-125.1.3](bbugyi200.athena.bob-cli-125.1.3.md) (session · 7) | bob-cli-125.1 hood | completed 4, failed 3 |
| [bob-cli-125.1.5](bbugyi200.athena.bob-cli-125.1.5.md) (session · 3) | bob-cli-125.1 hood | completed 3 |
| [bob-cli-125.1.6](bbugyi200.athena.bob-cli-125.1.6.md) (session · 4) | bob-cli-125.1 hood | active 1, completed 2, failed 1 |
| [bob-cli-125.1.land](../agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | bob-cli-125.1 hood | waiting |
| [bob-cli-125.](../users/bbugyi200/machines/athena/hoods/bob-cli-125/README.md) | ancestor hood | — |
