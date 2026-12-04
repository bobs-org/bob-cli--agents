# Session: bob-cli-t1.12

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-t1](../users/bbugyi200/machines/athena/hoods/bob-cli-t1/README.md) / bob-cli-t1.12

Owner: `bbugyi200.athena` · Hood: `bob-cli-t1` · Members: 5 · Bead: [bob-cli-t1.12](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.12.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-t1.12--mon-0 [completed]"]
  n1["bob-cli-t1.12--plan [completed]"]
  n0 --> n1
  n2["bob-cli-t1.12--2 [completed]"]
  n0 --> n2
  n3["bob-cli-t1.12--mon [failed]"]
  n0 --> n3
  n4["bob-cli-t1.12--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-t1.12--mon-0 | completed | gpt-6-luna / codex | 2026-12-02T15:30:27.777388+00:00 → 2026-12-02T15:49:32.052146+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t1.12--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-t1.12--plan | completed | gpt-6-luna / codex | 2026-12-02T14:45:47.745036+00:00 → 2026-12-02T15:11:15.409369+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.12--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.12--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-t1.12--2 | completed | gpt-6-luna / codex | 2026-12-02T15:49:31.759877+00:00 → 2026-12-02T15:51:27.566282+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.12--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.12--2/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-t1.12--mon | failed | gpt-6-luna / codex | 2026-12-02T15:09:28.252628+00:00 → 2026-12-02T15:28:10.909259+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t1.12--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-t1.12--1 | completed | gpt-6-luna / codex | 2026-12-02T15:28:10.430218+00:00 → 2026-12-02T15:31:01.906151+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.12--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.12--1/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-t1.1](../agents/bbugyi200.athena.bob-cli-t1.1/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.10](../agents/bbugyi200.athena.bob-cli-t1.10/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.11](bbugyi200.athena.bob-cli-t1.11.md) (session · 3) | bob-cli-t1 hood | completed 2, dismissed 1 |
| [bob-cli-t1.11.1.1](bbugyi200.athena.bob-cli-t1.11.1.1.md) (session · 7) | bob-cli-t1 hood | completed 4, failed 3 |
| [bob-cli-t1.11.1.2](bbugyi200.athena.bob-cli-t1.11.1.2.md) (session · 3) | bob-cli-t1 hood | completed 3 |
| [bob-cli-t1.11.1.3](../agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.11.1.4](bbugyi200.athena.bob-cli-t1.11.1.4.md) (session · 21) | bob-cli-t1 hood | completed 12, failed 9 |
| [bob-cli-t1.11.1.land](bbugyi200.athena.bob-cli-t1.11.1.land.md) (session · 13) | bob-cli-t1 hood | completed 9, failed 4 |
| [bob-cli-t1.13](../agents/bbugyi200.athena.bob-cli-t1.13/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.14](../agents/bbugyi200.athena.bob-cli-t1.14/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.1](../agents/bbugyi200.athena.bob-cli-t1.15.1/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.2](bbugyi200.athena.bob-cli-t1.15.2.md) (session · 17) | bob-cli-t1 hood | completed 11, failed 6 |
| [bob-cli-t1.15.3](../agents/bbugyi200.athena.bob-cli-t1.15.3/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.land](bbugyi200.athena.bob-cli-t1.15.land.md) (session · 5) | bob-cli-t1 hood | completed 3, dismissed 1, failed 1 |
| [bob-cli-t1.2](../agents/bbugyi200.athena.bob-cli-t1.2/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.3](../agents/bbugyi200.athena.bob-cli-t1.3/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.4](../agents/bbugyi200.athena.bob-cli-t1.4/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.5](../agents/bbugyi200.athena.bob-cli-t1.5/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.6](bbugyi200.athena.bob-cli-t1.6.md) (session · 9) | bob-cli-t1 hood | completed 6, failed 3 |
| [bob-cli-t1.7](../agents/bbugyi200.athena.bob-cli-t1.7/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.8](../agents/bbugyi200.athena.bob-cli-t1.8/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.9](bbugyi200.athena.bob-cli-t1.9.md) (session · 9) | bob-cli-t1 hood | completed 6, failed 3 |
| [bob-cli-t1.land](bbugyi200.athena.bob-cli-t1.land.md) (session · 3) | bob-cli-t1 hood | completed 2, dismissed 1 |
