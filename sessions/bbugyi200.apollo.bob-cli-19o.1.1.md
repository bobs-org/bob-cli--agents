# Session: bob-cli-19o.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-19o](../users/bbugyi200/machines/apollo/hoods/bob-cli-19o/README.md) / bob-cli-19o.1.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-19o` · Members: 6 · Bead: [bob-cli-19o.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19o/bob-cli-19o.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19o.1.1--mon-0 [failed]"]
  n1["bob-cli-19o.1.1--mon [failed]"]
  n0 --> n1
  n2["bob-cli-19o.1.1--plan [completed]"]
  n0 --> n2
  n3["bob-cli-19o.1.1--1 [completed]"]
  n0 --> n3
  n4["bob-cli-19o.1.1--2 [completed]"]
  n0 --> n4
  n5["bob-cli-19o.1.1--mon-1 [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-19o.1.1--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-29T00:49:49.454079+00:00 → 2026-12-29T00:49:50.262537+00:00 | 0 | — | — |
| <a id="member-mon"></a>mon | bob-cli-19o.1.1--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-29T00:02:42.557450+00:00 → 2026-12-29T00:41:56.998897+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19o.1.1--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19o.1.1--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-28T21:22:42.906428+00:00 → 2026-12-29T00:04:08.525546+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19o.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19o.1.1--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-19o.1.1--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-29T00:42:39.216981+00:00 → 2026-12-29T00:53:16.652397+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19o.1.1--1/prompt.md) | — |
| <a id="member-2"></a>2 | bob-cli-19o.1.1--2 | completed | gemini-4-neon-xhigh / agy | 2026-12-29T01:26:27.946562+00:00 → 2026-12-29T02:48:02.778603+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-19o.1.1--2/README.md#commits) | — | — |
| <a id="member-mon-1"></a>mon-1 | bob-cli-19o.1.1--mon-1 | completed | gemini-4-neon-xhigh / agy | 2026-12-29T00:51:54.579603+00:00 → 2026-12-29T01:26:15.097611+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19o.1.1--mon-1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`adea154`](https://github.com/bobs-org/bob-cli/commit/adea15469193ddec64289b8237d80e004b7e7cd9) | feat(vault): let config name the vault root note | 2026-12-28 21:47:15 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19o](bbugyi200.apollo.bob-cli-19o.md) (session · 4) | ancestor | completed 4 |
| [bob-cli-19o.1.2](../agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md) | bob-cli-19o.1 hood | completed |
| [bob-cli-19o.1.3](bbugyi200.apollo.bob-cli-19o.1.3.md) (session · 5) | bob-cli-19o.1 hood | completed 4, waiting 1 |
| [bob-cli-19o.1.land](../agents/bbugyi200.apollo.bob-cli-19o.1.land/README.md) | bob-cli-19o.1 hood | waiting |
| [bob-cli-19o.](../users/bbugyi200/machines/apollo/hoods/bob-cli-19o/README.md) | ancestor hood | — |
