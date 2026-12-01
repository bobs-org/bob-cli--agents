# Session: bob-cli-sd.9.1.3

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-sd](../users/bbugyi200/machines/athena/hoods/bob-cli-sd/README.md) / bob-cli-sd.9.1.3

Owner: `bbugyi200.athena` · Hood: `bob-cli-sd` · Members: 5 · Bead: [bob-cli-sd.9.1.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.9.1.3.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sd.9.1.3--plan [completed]"]
  n1["bob-cli-sd.9.1.3--mon [failed]"]
  n0 --> n1
  n2["bob-cli-sd.9.1.3--2 [active]"]
  n0 --> n2
  n3["bob-cli-sd.9.1.3--1 [completed]"]
  n0 --> n3
  n4["bob-cli-sd.9.1.3--mon-0 [failed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-sd.9.1.3--plan | completed | gpt-6-luna / codex | 2026-12-01T23:04:10.484005+00:00 → 2026-12-01T23:40:27.882467+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-sd.9.1.3--mon | failed | gpt-6-luna / codex | 2026-12-01T23:38:35.493507+00:00 → 2026-12-01T23:42:40.460965+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-sd.9.1.3--2 | active | gpt-6-luna / codex | 2026-12-01T23:48:36.915296+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--2/prompt.md) | — |
| <a id="member-1"></a>1 | bob-cli-sd.9.1.3--1 | completed | gpt-6-luna / codex | 2026-12-01T23:42:39.964333+00:00 → 2026-12-01T23:45:53.424277+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-sd.9.1.3--mon-0 | failed | gpt-6-luna / codex | 2026-12-01T23:44:05.134144+00:00 → 2026-12-01T23:48:37.204841+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.9.1.3--mon-0/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sd.9](bbugyi200.athena.bob-cli-sd.9.md) (session · 3) | ancestor | active 1, completed 2 |
| [bob-cli-sd.9.1.1](../agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md) | bob-cli-sd.9.1 hood | completed |
| [bob-cli-sd.9.1.2](../agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md) | bob-cli-sd.9.1 hood | completed |
| [bob-cli-sd.9.1.4](../agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md) | bob-cli-sd.9.1 hood | waiting |
| [bob-cli-sd.9.1.land](../agents/bbugyi200.athena.bob-cli-sd.9.1.land/README.md) | bob-cli-sd.9.1 hood | waiting |
| [bob-cli-sd.1](../agents/bbugyi200.athena.bob-cli-sd.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.10](../agents/bbugyi200.athena.bob-cli-sd.10/README.md) | bob-cli-sd hood | waiting |
| [bob-cli-sd.2](../agents/bbugyi200.athena.bob-cli-sd.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.3](../agents/bbugyi200.athena.bob-cli-sd.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.4](bbugyi200.athena.bob-cli-sd.4.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.4.1.1](bbugyi200.athena.bob-cli-sd.4.1.1.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.1](../agents/bbugyi200.athena.bob-cli-sd.4.1.1/README.md) | bob-cli-sd hood | active |
| [bob-cli-sd.4.1.2](../agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.4.1.3](bbugyi200.athena.bob-cli-sd.4.1.3.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.4.1.land](bbugyi200.athena.bob-cli-sd.4.1.land.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.land](../agents/bbugyi200.athena.bob-cli-sd.4.1.land/README.md) | bob-cli-sd hood | completed |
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
| [bob-cli-sd.land](../agents/bbugyi200.athena.bob-cli-sd.land/README.md) | bob-cli-sd hood | waiting |
