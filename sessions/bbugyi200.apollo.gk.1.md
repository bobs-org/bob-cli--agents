# Session: gk.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [gk](../users/bbugyi200/machines/apollo/hoods/gk/README.md) / gk.1

Owner: `bbugyi200.apollo` · Hood: `gk` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["gk.1--code [completed]"]
  n1["gk.1--gate [completed]"]
  n0 --> n1
  n2["gk.1--plan [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | gk.1--code | completed | grok-4.6 / grok | 2026-11-30T14:40:17.030347+00:00 → 2026-11-30T15:36:35.860560+00:00 | [1](../agents/bbugyi200.apollo.gk.1--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gk.1--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.gk.1--code/chat.md) |
| <a id="member-gate"></a>gate | gk.1--gate | completed | opus / claude | 2026-11-30T14:39:03.548278+00:00 → 2026-11-30T14:39:37.155540+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gk.1--gate/chat.md) |
| <a id="member-plan"></a>plan | gk.1--plan | completed | opus / claude | 2026-11-30T13:25:58.379928+00:00 → 2026-11-30T13:33:15.853725+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gk.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.gk.1--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`0ce0766`](https://github.com/bobs-org/bob-cli/commit/0ce0766a92c32ae4d7f9ff3986bab8be4962cd94) | feat(projects): insert a blank line before flush ^prj tasks | 2026-11-30 10:36:14 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [gk.2](bbugyi200.apollo.gk.2.md) (session · 3) | gk hood | completed 3 |
| [gk.2.f0](bbugyi200.apollo.gk.2.f0.md) (session · 5) | gk hood | active 1, completed 3, failed 1 |
