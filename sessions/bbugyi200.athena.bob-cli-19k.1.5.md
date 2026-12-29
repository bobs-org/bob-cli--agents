# Session: bob-cli-19k.1.5

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-19k](../users/bbugyi200/machines/athena/hoods/bob-cli-19k/README.md) / bob-cli-19k.1.5

Owner: `bbugyi200.athena` · Hood: `bob-cli-19k` · Members: 7 · Bead: [bob-cli-19k.1.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19k/bob-cli-19k.1.5.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19k.1.5--3 [completed]"]
  n1["bob-cli-19k.1.5--mon [failed]"]
  n0 --> n1
  n2["bob-cli-19k.1.5--mon-0 [completed]"]
  n0 --> n2
  n3["bob-cli-19k.1.5--plan [completed]"]
  n0 --> n3
  n4["bob-cli-19k.1.5--2 [completed]"]
  n0 --> n4
  n5["bob-cli-19k.1.5--1 [completed]"]
  n0 --> n5
  n6["bob-cli-19k.1.5--mon-1 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-3"></a>3 | bob-cli-19k.1.5--3 | completed | opus / claude | 2026-12-29T01:56:43.714126+00:00 → 2026-12-29T01:59:33.595136+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.5--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--3/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-19k.1.5--mon | failed | opus / claude | 2026-12-28T23:00:06.627368+00:00 → 2026-12-28T23:30:21.620043+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--mon/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-19k.1.5--mon-0 | completed | opus / claude | 2026-12-28T23:51:22.574844+00:00 → 2026-12-29T01:24:49.059520+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19k.1.5--plan | completed | opus / claude | 2026-12-28T22:22:40.099257+00:00 → 2026-12-28T23:00:45.511930+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.5--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-19k.1.5--2 | completed | opus / claude | 2026-12-29T01:48:38.148530+00:00 → 2026-12-29T01:53:48.700815+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.5--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-19k.1.5--1 | completed | opus / claude | 2026-12-28T23:33:14.714610+00:00 → 2026-12-28T23:52:03.277955+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.5--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--1/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-19k.1.5--mon-1 | completed | opus / claude | 2026-12-29T01:52:35.361602+00:00 → 2026-12-29T01:56:44.108901+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.5--mon-1/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19k.1.1](bbugyi200.athena.bob-cli-19k.1.1.md) (session · 5) | bob-cli-19k.1 hood | completed 3, failed 2 |
| [bob-cli-19k.1.2](../agents/bbugyi200.athena.bob-cli-19k.1.2/README.md) | bob-cli-19k.1 hood | completed |
| [bob-cli-19k.1.3](bbugyi200.athena.bob-cli-19k.1.3.md) (session · 3) | bob-cli-19k.1 hood | completed 3 |
| [bob-cli-19k.1.4](bbugyi200.athena.bob-cli-19k.1.4.md) (session · 5) | bob-cli-19k.1 hood | completed 5 |
| [bob-cli-19k.1.6](bbugyi200.athena.bob-cli-19k.1.6.md) (session · 8) | bob-cli-19k.1 hood | active 1, completed 5, failed 2 |
| [bob-cli-19k.1.land](../agents/bbugyi200.athena.bob-cli-19k.1.land/README.md) | bob-cli-19k.1 hood | waiting |
| [bob-cli-19k.](../users/bbugyi200/machines/athena/hoods/bob-cli-19k/README.md) | ancestor hood | — |
