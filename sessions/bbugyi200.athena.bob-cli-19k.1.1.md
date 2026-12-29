# Session: bob-cli-19k.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-19k](../users/bbugyi200/machines/athena/hoods/bob-cli-19k/README.md) / bob-cli-19k.1.1

Owner: `bbugyi200.athena` · Hood: `bob-cli-19k` · Members: 5 · Bead: [bob-cli-19k.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19k/bob-cli-19k.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19k.1.1--mon [failed]"]
  n1["bob-cli-19k.1.1--2 [completed]"]
  n0 --> n1
  n2["bob-cli-19k.1.1--mon-0 [failed]"]
  n0 --> n2
  n3["bob-cli-19k.1.1--plan [completed]"]
  n0 --> n3
  n4["bob-cli-19k.1.1--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-19k.1.1--mon | failed | opus / claude | 2026-12-28T17:07:47.406986+00:00 → 2026-12-28T18:42:25.415648+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.1--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-19k.1.1--2 | completed | opus / claude | 2026-12-28T19:57:16.748533+00:00 → 2026-12-28T19:58:46.098207+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.1--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.1--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-19k.1.1--mon-0 | failed | opus / claude | 2026-12-28T18:44:56.397258+00:00 → 2026-12-28T19:47:38.038121+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.1--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19k.1.1--plan | completed | opus / claude | 2026-12-28T16:40:18.459340+00:00 → 2026-12-28T17:08:28.250485+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.1--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-19k.1.1--1 | completed | opus / claude | 2026-12-28T18:42:27.188084+00:00 → 2026-12-28T18:46:12.042582+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19k.1.1--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19k.1.1--1/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19k.1.2](../agents/bbugyi200.athena.bob-cli-19k.1.2/README.md) | bob-cli-19k.1 hood | completed |
| [bob-cli-19k.1.3](bbugyi200.athena.bob-cli-19k.1.3.md) (session · 3) | bob-cli-19k.1 hood | completed 3 |
| [bob-cli-19k.1.4](bbugyi200.athena.bob-cli-19k.1.4.md) (session · 5) | bob-cli-19k.1 hood | completed 5 |
| [bob-cli-19k.1.5](bbugyi200.athena.bob-cli-19k.1.5.md) (session · 7) | bob-cli-19k.1 hood | completed 6, failed 1 |
| [bob-cli-19k.1.6](bbugyi200.athena.bob-cli-19k.1.6.md) (session · 8) | bob-cli-19k.1 hood | active 1, completed 5, failed 2 |
| [bob-cli-19k.1.land](../agents/bbugyi200.athena.bob-cli-19k.1.land/README.md) | bob-cli-19k.1 hood | waiting |
| [bob-cli-19k.](../users/bbugyi200/machines/athena/hoods/bob-cli-19k/README.md) | ancestor hood | — |
