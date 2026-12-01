# Session: bob-cli-sq.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-sq](../users/bbugyi200/machines/apollo/hoods/bob-cli-sq/README.md) / bob-cli-sq.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-sq` · Members: 3 · Bead: [bob-cli-sq.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sq/bob-cli-sq.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sq.1--mon [failed]"]
  n1["bob-cli-sq.1--1 [completed]"]
  n0 --> n1
  n2["bob-cli-sq.1--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-sq.1--mon | failed | gpt-6-luna / codex | 2026-12-01T17:35:27.003198+00:00 → 2026-12-01T17:39:17.328596+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-sq.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-sq.1--1 | completed | gpt-6-luna / codex | 2026-12-01T17:39:17.043084+00:00 → 2026-12-01T17:48:47.853548+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-sq.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sq.1--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-sq.1--plan | completed | gpt-6-luna / codex | 2026-12-01T16:53:10.512168+00:00 → 2026-12-01T17:37:44.925146+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-sq.1--plan/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-sq.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sq.1--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| plan | bob-cli | [`ca6cc4f`](https://github.com/bobs-org/bob-cli/commit/ca6cc4f12200176eb0d695d6f7b7ff9d4ec951b1) | fix(tasks): classify reopen logs and Gmail wires | 2026-12-01 12:36:50 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sq.2](../agents/bbugyi200.apollo.bob-cli-sq.2/README.md) | bob-cli-sq hood | completed |
| [bob-cli-sq.3](bbugyi200.apollo.bob-cli-sq.3.md) (session · 3) | bob-cli-sq hood | completed 3 |
| [bob-cli-sq.4](../agents/bbugyi200.apollo.bob-cli-sq.4/README.md) | bob-cli-sq hood | completed |
| [bob-cli-sq.5](bbugyi200.apollo.bob-cli-sq.5.md) (session · 3) | bob-cli-sq hood | completed 2, failed 1 |
| [bob-cli-sq.6](../agents/bbugyi200.apollo.bob-cli-sq.6/README.md) | bob-cli-sq hood | completed |
| [bob-cli-sq.7](bbugyi200.apollo.bob-cli-sq.7.md) (session · 3) | bob-cli-sq hood | completed 2, failed 1 |
| [bob-cli-sq.land](bbugyi200.apollo.bob-cli-sq.land.md) (session · 3) | bob-cli-sq hood | active 2, completed 1 |
