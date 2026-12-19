# Session: bob-cli-10y.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-10y](../users/bbugyi200/machines/apollo/hoods/bob-cli-10y/README.md) / bob-cli-10y.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-10y` · Members: 4 · Bead: [bob-cli-10y.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10y/bob-cli-10y.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-10y.2--mon-0 [active]"]
  n1["bob-cli-10y.2--plan [completed]"]
  n0 --> n1
  n2["bob-cli-10y.2--1 [completed]"]
  n0 --> n2
  n3["bob-cli-10y.2--mon [failed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-10y.2--mon-0 | active | gpt-6-luna / codex | 2026-12-19T05:07:52.957740+00:00 | 0 | — | — |
| <a id="member-plan"></a>plan | bob-cli-10y.2--plan | completed | gpt-6-luna / codex | 2026-12-19T03:57:26.293540+00:00 → 2026-12-19T04:45:55.692517+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-10y.2--1 | completed | gpt-6-luna / codex | 2026-12-19T04:50:55.229627+00:00 → 2026-12-19T05:10:06.831728+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10y.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-10y.2--mon | failed | gpt-6-luna / codex | 2026-12-19T04:44:59.368118+00:00 → 2026-12-19T04:50:55.313632+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`e66c779`](https://github.com/bobs-org/bob-cli/commit/e66c7791314d4921b3487e3fdb28cc6fb8f7dded) | fix(bank): correct flag planning error handling | 2026-12-19 00:09:24 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-10y.1](../agents/bbugyi200.apollo.bob-cli-10y.1/README.md) | bob-cli-10y hood | completed |
| [bob-cli-10y.3](../agents/bbugyi200.apollo.bob-cli-10y.3/README.md) | bob-cli-10y hood | waiting |
| [bob-cli-10y.4](../agents/bbugyi200.apollo.bob-cli-10y.4/README.md) | bob-cli-10y hood | waiting |
| [bob-cli-10y.5](../agents/bbugyi200.apollo.bob-cli-10y.5/README.md) | bob-cli-10y hood | waiting |
| [bob-cli-10y.land](../agents/bbugyi200.apollo.bob-cli-10y.land/README.md) | bob-cli-10y hood | waiting |
