# Session: gk.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [gk](../users/bbugyi200/machines/apollo/hoods/gk/README.md) / gk.2

Owner: `bbugyi200.apollo` · Hood: `gk` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["gk.2--plan [completed]"]
  n1["gk.2--gate [completed]"]
  n0 --> n1
  n2["gk.2--code [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | gk.2--plan | completed | opus / claude | 2026-11-30T13:26:00.546903+00:00 → 2026-11-30T13:33:07.906606+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gk.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.gk.2--plan/chat.md) |
| <a id="member-gate"></a>gate | gk.2--gate | completed | opus / claude | 2026-11-30T14:39:48.633796+00:00 → 2026-11-30T14:40:20.670212+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gk.2--gate/chat.md) |
| <a id="member-code"></a>code | gk.2--code | completed | muse-spark-1.3-contributor / muse | 2026-11-30T14:40:49.679535+00:00 → 2026-11-30T15:26:27.163484+00:00 | [1](../agents/bbugyi200.apollo.gk.2--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gk.2--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.gk.2--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`f963650`](https://github.com/bobs-org/bob-cli/commit/f9636505fa1d7a67eccfc4dcbfbe1a0e26c5e674) | docs(capture): document the whole % directive menu | 2026-11-30 10:25:46 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [gk.2.f0](bbugyi200.apollo.gk.2.f0.md) (session · 5) | descendant | active 1, completed 3, failed 1 |
| [gk.1](bbugyi200.apollo.gk.1.md) (session · 3) | gk hood | completed 3 |
