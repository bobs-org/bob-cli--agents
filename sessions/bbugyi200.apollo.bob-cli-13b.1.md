# Session: bob-cli-13b.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-13b](../users/bbugyi200/machines/apollo/hoods/bob-cli-13b/README.md) / bob-cli-13b.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-13b` · Members: 4 · Bead: [bob-cli-13b.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/bob-cli-13b.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-13b.1--plan [completed]"]
  n1["bob-cli-13b.1--mon [failed]"]
  n0 --> n1
  n2["bob-cli-13b.1--1 [completed]"]
  n0 --> n2
  n3["bob-cli-13b.1--mon-0 [active]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-13b.1--plan | completed | opus / claude | 2026-12-22T18:28:09.608462+00:00 → 2026-12-22T18:44:24.971788+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-13b.1--mon | failed | opus / claude | 2026-12-22T18:43:48.517978+00:00 → 2026-12-23T01:16:55.942754+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-13b.1--1 | completed | opus / claude | 2026-12-23T01:17:30.309410+00:00 → 2026-12-23T01:46:38.852154+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.1--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-13b.1--mon-0 | active | opus / claude | 2026-12-23T01:45:16.657976+00:00 | 0 | — | — |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-13b.2](bbugyi200.apollo.bob-cli-13b.2.md) (session · 4) | bob-cli-13b hood | active 1, completed 2, failed 1 |
| [bob-cli-13b.3](../agents/bbugyi200.apollo.bob-cli-13b.3/README.md) | bob-cli-13b hood | waiting |
| [bob-cli-13b.4](../agents/bbugyi200.apollo.bob-cli-13b.4/README.md) | bob-cli-13b hood | waiting |
| [bob-cli-13b.land](../agents/bbugyi200.apollo.bob-cli-13b.land/README.md) | bob-cli-13b hood | waiting |
