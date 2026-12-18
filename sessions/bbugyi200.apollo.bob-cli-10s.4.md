# Session: bob-cli-10s.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-10s](../users/bbugyi200/machines/apollo/hoods/bob-cli-10s/README.md) / bob-cli-10s.4

Owner: `bbugyi200.apollo` · Hood: `bob-cli-10s` · Members: 7 · Bead: [bob-cli-10s.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10s/bob-cli-10s.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-10s.4--plan [completed]"]
  n1["bob-cli-10s.4--mon [failed]"]
  n0 --> n1
  n2["bob-cli-10s.4--2 [completed]"]
  n0 --> n2
  n3["bob-cli-10s.4--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-10s.4--mon-1 [completed]"]
  n0 --> n4
  n5["bob-cli-10s.4--1 [completed]"]
  n0 --> n5
  n6["bob-cli-10s.4--3 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-10s.4--plan | completed | grok-4.6 / grok | 2026-12-18T17:31:42.905412+00:00 → 2026-12-18T17:59:46.587574+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10s.4--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-10s.4--mon | failed | grok-4.6 / grok | 2026-12-18T17:58:39.325771+00:00 → 2026-12-18T18:17:50.265612+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-10s.4--2 | completed | grok-4.6 / grok | 2026-12-18T19:03:21.115149+00:00 → 2026-12-18T19:20:07.760384+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10s.4--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-10s.4--mon-0 | failed | grok-4.6 / grok | 2026-12-18T18:22:17.440982+00:00 → 2026-12-18T18:57:20.781090+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--mon-0/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-10s.4--mon-1 | completed | grok-4.6 / grok | 2026-12-18T19:18:25.823030+00:00 → 2026-12-18T20:15:57.910543+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--mon-1/chat.md) |
| <a id="member-1"></a>1 | bob-cli-10s.4--1 | completed | grok-4.6 / grok | 2026-12-18T18:18:33.656623+00:00 → 2026-12-18T18:23:44.326074+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10s.4--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--1/chat.md) |
| <a id="member-3"></a>3 | bob-cli-10s.4--3 | completed | grok-4.6 / grok | 2026-12-18T20:15:59.141985+00:00 → 2026-12-18T20:19:27.841429+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10s.4--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10s.4--3/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-10s.1](bbugyi200.apollo.bob-cli-10s.1.md) (session · 19) | bob-cli-10s hood | completed 12, failed 7 |
| [bob-cli-10s.2](../agents/bbugyi200.apollo.bob-cli-10s.2/README.md) | bob-cli-10s hood | completed |
| [bob-cli-10s.3](bbugyi200.apollo.bob-cli-10s.3.md) (session · 3) | bob-cli-10s hood | completed 3 |
| [bob-cli-10s.5](bbugyi200.apollo.bob-cli-10s.5.md) (session · 3) | bob-cli-10s hood | completed 2, failed 1 |
| [bob-cli-10s.land](../agents/bbugyi200.apollo.bob-cli-10s.land/README.md) | bob-cli-10s hood | completed |
