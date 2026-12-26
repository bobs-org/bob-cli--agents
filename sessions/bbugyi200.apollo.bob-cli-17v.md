# Session: bob-cli-17v

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-17v](../users/bbugyi200/machines/apollo/hoods/bob-cli-17v/README.md) / bob-cli-17v

Owner: `bbugyi200.apollo` · Hood: `bob-cli-17v` · Members: 3 · Bead: [bob-cli-17v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17v/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-17v--plan [completed]"]
  n1["bob-cli-17v--gate [completed]"]
  n0 --> n1
  n2["bob-cli-17v--code [active]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-17v--plan | completed | opus / claude | 2026-12-26T14:51:28.717014+00:00 → 2026-12-26T15:00:20.350180+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-17v--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-17v--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-17v--gate | completed | opus / claude | 2026-12-26T15:00:10.742346+00:00 → 2026-12-26T15:11:37.344089+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-17v--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-17v--code | active | opus / claude | 2026-12-26T15:15:53.988684+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-17v--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-17v--code/prompt.md) | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`405e773`](https://github.com/bobs-org/bob-cli/commit/405e773001a3e31c3e3bd50a417d16923eaa4d44) | fix(gkeep): stop release builds warning about an unused import | 2026-12-26 11:19:46 EST |
