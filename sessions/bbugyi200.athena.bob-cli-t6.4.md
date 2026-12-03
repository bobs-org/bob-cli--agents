# Session: bob-cli-t6.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-t6](../users/bbugyi200/machines/athena/hoods/bob-cli-t6/README.md) / bob-cli-t6.4

Owner: `bbugyi200.athena` · Hood: `bob-cli-t6` · Members: 5 · Bead: [bob-cli-t6.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t6/bob-cli-t6.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-t6.4--2 [completed]"]
  n1["bob-cli-t6.4--mon [failed]"]
  n0 --> n1
  n2["bob-cli-t6.4--plan [completed]"]
  n0 --> n2
  n3["bob-cli-t6.4--1 [completed]"]
  n0 --> n3
  n4["bob-cli-t6.4--mon-0 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-2"></a>2 | bob-cli-t6.4--2 | completed | gpt-6-luna / codex | 2026-12-02T23:46:45.696693+00:00 → 2026-12-02T23:54:38.661743+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t6.4--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t6.4--2/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-t6.4--mon | failed | gpt-6-luna / codex | 2026-12-02T23:33:16.448360+00:00 → 2026-12-02T23:37:30.879269+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t6.4--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-t6.4--plan | completed | gpt-6-luna / codex | 2026-12-02T22:59:13.267374+00:00 → 2026-12-02T23:34:23.135868+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t6.4--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t6.4--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-t6.4--1 | completed | gpt-6-luna / codex | 2026-12-02T23:37:30.523855+00:00 → 2026-12-02T23:45:44.886998+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t6.4--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t6.4--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-t6.4--mon-0 | completed | gpt-6-luna / codex | 2026-12-02T23:44:36.825091+00:00 → 2026-12-02T23:46:45.982582+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t6.4--mon-0/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-t6.1](../agents/bbugyi200.athena.bob-cli-t6.1/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.2](../agents/bbugyi200.athena.bob-cli-t6.2/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.3](../agents/bbugyi200.athena.bob-cli-t6.3/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.5](../agents/bbugyi200.athena.bob-cli-t6.5/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.6](../agents/bbugyi200.athena.bob-cli-t6.6/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.7](../agents/bbugyi200.athena.bob-cli-t6.7/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.8](bbugyi200.athena.bob-cli-t6.8.md) (session · 3) | bob-cli-t6 hood | active 1, completed 2 |
| [bob-cli-t6.8.1.1](../agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.8.1.2](../agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.8.1.3](bbugyi200.athena.bob-cli-t6.8.1.3.md) (session · 3) | bob-cli-t6 hood | completed 3 |
| [bob-cli-t6.8.1.3](../agents/bbugyi200.athena.bob-cli-t6.8.1.3/README.md) | bob-cli-t6 hood | completed |
| [bob-cli-t6.8.1.land](bbugyi200.athena.bob-cli-t6.8.1.land.md) (session · 4) | bob-cli-t6 hood | active 1, completed 3 |
| [bob-cli-t6.land](../agents/bbugyi200.athena.bob-cli-t6.land/README.md) | bob-cli-t6 hood | waiting |
