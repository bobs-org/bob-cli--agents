# Session: bob-cli-w6.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-w6](../users/bbugyi200/machines/apollo/hoods/bob-cli-w6/README.md) / bob-cli-w6.land

Owner: `bbugyi200.apollo` · Hood: `bob-cli-w6` · Members: 6 · Bead: [bob-cli-w6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w6/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-w6.land--mon-0 [active]"]
  n1["bob-cli-w6.land--gate [completed]"]
  n0 --> n1
  n2["bob-cli-w6.land--1 [completed]"]
  n0 --> n2
  n3["bob-cli-w6.land--plan [completed]"]
  n0 --> n3
  n4["bob-cli-w6.land--code [completed]"]
  n0 --> n4
  n5["bob-cli-w6.land--mon [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-w6.land--mon-0 | active | opus / claude | 2026-12-26T21:18:24.617093+00:00 | 0 | — | — |
| <a id="member-gate"></a>gate | bob-cli-w6.land--gate | completed | gpt-6.3-astra / codex | 2026-12-26T15:41:53.616041+00:00 → 2026-12-26T15:42:02.767852+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-w6.land--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-w6.land--1 | completed | opus / claude | 2026-12-26T21:11:37.065831+00:00 → 2026-12-26T21:22:03.400810+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-w6.land--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-w6.land--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-w6.land--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-w6.land--plan | completed | gpt-6.3-astra / codex | 2026-12-26T14:50:21.529352+00:00 → 2026-12-26T20:22:39.845066+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-w6.land--plan/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-w6.land--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-w6.land--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-w6.land--code | completed | opus / claude | 2026-12-26T15:42:58.891478+00:00 → 2026-12-26T20:22:39.845066+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-w6.land--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-w6.land--mon | completed | opus / claude | 2026-12-26T20:21:47.506543+00:00 → 2026-12-26T21:10:19.133064+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-w6.land--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| — | bob-cli | [`06c63b9`](https://github.com/bobs-org/bob-cli/commit/06c63b945801c8b0b2e6b5e99d5f2886d6f80009) | fix(capture): repair ref-parent landing is\_inbox parity and reference predicate | 2026-12-09 19:54:59 EST |
| plan | bob-cli | [`4b1e443`](https://github.com/bobs-org/bob-cli/commit/4b1e443c8a7a315c85d8e78ead680b81ef1766d3) | docs(capture): clarify inbox detection and when a reference needs a parent | 2026-12-26 10:39:56 EST |
| 1 | bob-cli | [`1e4e7f7`](https://github.com/bobs-org/bob-cli/commit/1e4e7f7025339526a7ddae2e902512ace53ab8e5) | fix(capture): accept a parent on each row of a pasted URL list | 2026-12-26 16:19:49 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-w6.1](../agents/bbugyi200.apollo.bob-cli-w6.1/README.md) | bob-cli-w6 hood | active |
| [bob-cli-w6.2](bbugyi200.apollo.bob-cli-w6.2.md) (session · 23) | bob-cli-w6 hood | active 23 |
| [bob-cli-w6.3](../agents/bbugyi200.apollo.bob-cli-w6.3/README.md) | bob-cli-w6 hood | active |
