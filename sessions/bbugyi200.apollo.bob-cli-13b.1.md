# Session: bob-cli-13b.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-13b](../users/bbugyi200/machines/apollo/hoods/bob-cli-13b/README.md) / bob-cli-13b.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-13b` · Members: 7 · Bead: [bob-cli-13b.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/bob-cli-13b.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-13b.1--mon-1 [completed]"]
  n1["bob-cli-13b.1--plan [completed]"]
  n0 --> n1
  n2["bob-cli-13b.1--mon [failed]"]
  n0 --> n2
  n3["bob-cli-13b.1--1 [completed]"]
  n0 --> n3
  n4["bob-cli-13b.1--2 [completed]"]
  n0 --> n4
  n5["bob-cli-13b.1--mon-0 [failed]"]
  n0 --> n5
  n6["bob-cli-13b.1--3 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-1"></a>mon-1 | bob-cli-13b.1--mon-1 | completed | opus / claude | 2026-12-23T04:23:38.796375+00:00 → 2026-12-23T07:27:06.385830+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--mon-1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-13b.1--plan | completed | opus / claude | 2026-12-22T18:28:09.608462+00:00 → 2026-12-22T18:44:24.971788+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-13b.1--mon | failed | opus / claude | 2026-12-22T18:43:48.517978+00:00 → 2026-12-23T01:16:55.942754+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-13b.1--1 | completed | opus / claude | 2026-12-23T01:17:30.309410+00:00 → 2026-12-23T01:46:38.852154+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--1/chat.md) |
| <a id="member-2"></a>2 | bob-cli-13b.1--2 | completed | opus / claude | 2026-12-23T04:21:18.521538+00:00 → 2026-12-23T04:24:13.829302+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-13b.1--mon-0 | failed | opus / claude | 2026-12-23T01:45:16.657976+00:00 → 2026-12-23T04:17:43.507531+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--mon-0/chat.md) |
| <a id="member-3"></a>3 | bob-cli-13b.1--3 | completed | opus / claude | 2026-12-23T07:27:24.180929+00:00 → 2026-12-23T07:29:01.785736+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--3/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-13b.2](bbugyi200.apollo.bob-cli-13b.2.md) (session · 5) | bob-cli-13b hood | completed 3, failed 2 |
| [bob-cli-13b.3](bbugyi200.apollo.bob-cli-13b.3.md) (session · 4) | bob-cli-13b hood | active 1, completed 3 |
| [bob-cli-13b.4](bbugyi200.apollo.bob-cli-13b.4.md) (session · 4) | bob-cli-13b hood | active 1, completed 2, failed 1 |
| [bob-cli-13b.land](../agents/bbugyi200.apollo.bob-cli-13b.land/README.md) | bob-cli-13b hood | waiting |
