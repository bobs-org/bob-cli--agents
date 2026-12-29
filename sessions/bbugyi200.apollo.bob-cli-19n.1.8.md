# Session: bob-cli-19n.1.8

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-19n](../users/bbugyi200/machines/apollo/hoods/bob-cli-19n/README.md) / bob-cli-19n.1.8

Owner: `bbugyi200.apollo` · Hood: `bob-cli-19n` · Members: 7 · Bead: [bob-cli-19n.1.8](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19n/bob-cli-19n.1.8.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19n.1.8--mon-1 [completed]"]
  n1["bob-cli-19n.1.8--mon [failed]"]
  n0 --> n1
  n2["bob-cli-19n.1.8--3 [completed]"]
  n0 --> n2
  n3["bob-cli-19n.1.8--plan [completed]"]
  n0 --> n3
  n4["bob-cli-19n.1.8--2 [completed]"]
  n0 --> n4
  n5["bob-cli-19n.1.8--1 [completed]"]
  n0 --> n5
  n6["bob-cli-19n.1.8--mon-0 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-1"></a>mon-1 | bob-cli-19n.1.8--mon-1 | completed | opus / claude | 2026-12-29T06:14:34.736878+00:00 → 2026-12-29T06:56:48.368356+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--mon-1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-19n.1.8--mon | failed | opus / claude | 2026-12-29T04:29:16.603427+00:00 → 2026-12-29T05:15:56.590667+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--mon/chat.md) |
| <a id="member-3"></a>3 | bob-cli-19n.1.8--3 | completed | opus / claude | 2026-12-29T06:57:58.743049+00:00 → 2026-12-29T07:02:34.867442+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19n.1.8--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--3/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19n.1.8--plan | completed | opus / claude | 2026-12-29T03:45:52.515672+00:00 → 2026-12-29T04:29:59.735686+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19n.1.8--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-19n.1.8--2 | completed | opus / claude | 2026-12-29T06:10:56.444749+00:00 → 2026-12-29T06:16:36.596359+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19n.1.8--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-19n.1.8--1 | completed | opus / claude | 2026-12-29T05:16:58.206554+00:00 → 2026-12-29T05:21:53.594652+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19n.1.8--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-19n.1.8--mon-0 | completed | opus / claude | 2026-12-29T05:21:01.092207+00:00 → 2026-12-29T06:09:37.015076+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19n.1.8--mon-0/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19n.1.1](bbugyi200.apollo.bob-cli-19n.1.1.md) (session · 3) | bob-cli-19n.1 hood | completed 3 |
| [bob-cli-19n.1.10](../agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md) | bob-cli-19n.1 hood | completed |
| [bob-cli-19n.1.11](../agents/bbugyi200.apollo.bob-cli-19n.1.11/README.md) | bob-cli-19n.1 hood | completed |
| [bob-cli-19n.1.2](bbugyi200.apollo.bob-cli-19n.1.2.md) (session · 7) | bob-cli-19n.1 hood | completed 7 |
| [bob-cli-19n.1.3](../agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md) | bob-cli-19n.1 hood | active |
| [bob-cli-19n.1.4](bbugyi200.apollo.bob-cli-19n.1.4.md) (session · 5) | bob-cli-19n.1 hood | active 1, completed 4 |
| [bob-cli-19n.1.5](bbugyi200.apollo.bob-cli-19n.1.5.md) (session · 9) | bob-cli-19n.1 hood | completed 7, failed 2 |
| [bob-cli-19n.1.6](../agents/bbugyi200.apollo.bob-cli-19n.1.6/README.md) | bob-cli-19n.1 hood | waiting |
| [bob-cli-19n.1.7](bbugyi200.apollo.bob-cli-19n.1.7.md) (session · 3) | bob-cli-19n.1 hood | completed 3 |
| [bob-cli-19n.1.9](bbugyi200.apollo.bob-cli-19n.1.9.md) (session · 5) | bob-cli-19n.1 hood | active 1, completed 4 |
| [bob-cli-19n.1.land](../agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) | bob-cli-19n.1 hood | waiting |
| [bob-cli-19n.](../users/bbugyi200/machines/apollo/hoods/bob-cli-19n/README.md) | ancestor hood | — |
