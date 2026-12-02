# Session: bob-cli-sd.5.1.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-sd](../users/bbugyi200/machines/athena/hoods/bob-cli-sd/README.md) / bob-cli-sd.5.1.4

Owner: `bbugyi200.athena` · Hood: `bob-cli-sd` · Members: 5 · Bead: [bob-cli-sd.5.1.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.5.1.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sd.5.1.4--mon [failed]"]
  n1["bob-cli-sd.5.1.4--plan [completed]"]
  n0 --> n1
  n2["bob-cli-sd.5.1.4--mon-0 [completed]"]
  n0 --> n2
  n3["bob-cli-sd.5.1.4--2 [completed]"]
  n0 --> n3
  n4["bob-cli-sd.5.1.4--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-sd.5.1.4--mon | failed | gpt-6-luna / codex | 2026-12-01T14:41:14.294234+00:00 → 2026-12-01T14:46:41.770785+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-sd.5.1.4--plan | completed | gpt-6-luna / codex | 2026-12-01T13:27:36.635039+00:00 → 2026-12-01T14:42:25.561223+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-sd.5.1.4--mon-0 | completed | gpt-6-luna / codex | 2026-12-01T14:51:12.956711+00:00 → 2026-12-01T15:04:49.394580+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--mon-0/chat.md) |
| <a id="member-2"></a>2 | bob-cli-sd.5.1.4--2 | completed | gpt-6-luna / codex | 2026-12-01T15:04:49.017486+00:00 → 2026-12-01T15:22:19.286850+00:00 | [1](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--2/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-sd.5.1.4--1 | completed | gpt-6-luna / codex | 2026-12-01T14:46:41.439851+00:00 → 2026-12-01T14:52:54.034751+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.5.1.4--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`125ba7f`](https://github.com/bobs-org/bob-cli/commit/125ba7fce9e8f9f6eae184b8a85ab3939c7d1b66) | test(capture): prove moving-close invariants | 2026-12-01 10:21:26 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sd.5](bbugyi200.athena.bob-cli-sd.5.md) (session · 3) | ancestor | active 1, completed 2 |
| [bob-cli-sd.5.1.1](../agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md) | bob-cli-sd.5.1 hood | completed |
| [bob-cli-sd.5.1.2](../agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md) | bob-cli-sd.5.1 hood | completed |
| [bob-cli-sd.5.1.3](bbugyi200.athena.bob-cli-sd.5.1.3.md) (session · 4) | bob-cli-sd.5.1 hood | active 1, completed 1, failed 2 |
| [bob-cli-sd.5.1.3](../agents/bbugyi200.athena.bob-cli-sd.5.1.3/README.md) | bob-cli-sd.5.1 hood | completed |
| [bob-cli-sd.5.1.land](bbugyi200.athena.bob-cli-sd.5.1.land.md) (session · 3) | bob-cli-sd.5.1 hood | completed 3 |
| [bob-cli-sd.1](../agents/bbugyi200.athena.bob-cli-sd.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.10](bbugyi200.athena.bob-cli-sd.10.md) (session · 2) | bob-cli-sd hood | completed 1, failed 1 |
| [bob-cli-sd.10](../agents/bbugyi200.athena.bob-cli-sd.10/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.2](../agents/bbugyi200.athena.bob-cli-sd.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.3](../agents/bbugyi200.athena.bob-cli-sd.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.4](bbugyi200.athena.bob-cli-sd.4.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.4.1.1](bbugyi200.athena.bob-cli-sd.4.1.1.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.1](../agents/bbugyi200.athena.bob-cli-sd.4.1.1/README.md) | bob-cli-sd hood | active |
| [bob-cli-sd.4.1.2](../agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.4.1.3](bbugyi200.athena.bob-cli-sd.4.1.3.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.4.1.land](bbugyi200.athena.bob-cli-sd.4.1.land.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.land](../agents/bbugyi200.athena.bob-cli-sd.4.1.land/README.md) | bob-cli-sd hood | completed |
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
