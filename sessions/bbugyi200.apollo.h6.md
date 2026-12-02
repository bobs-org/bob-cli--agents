# Session: h6

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [h6](../users/bbugyi200/machines/apollo/hoods/h6/README.md) / h6

Owner: `bbugyi200.apollo` · Hood: `h6` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["h6--gate [completed]"]
  n1["h6--plan [active]"]
  n0 --> n1
  n2["h6--code [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | h6--gate | completed | opus / claude | 2026-12-02T16:28:07.332282+00:00 → 2026-12-02T16:28:34.058257+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h6--gate/chat.md) |
| <a id="member-plan"></a>plan | h6--plan | active | opus / claude | 2026-12-02T14:50:10.785735+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h6--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.h6--plan/chat.md) |
| <a id="member-code"></a>code | h6--code | completed | muse-spark-1.3-contributor / muse | 2026-12-02T16:29:02.670395+00:00 → 2026-12-02T17:28:30.929491+00:00 | [1](../agents/bbugyi200.apollo.h6--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.h6--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.h6--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`1557aac`](https://github.com/bobs-org/bob-cli/commit/1557aac14a7ec6587ce8260001e8bbeb2a8c38fc) | fix(capture): resolve Work Log backslash as directive-menu alias | 2026-12-02 12:28:04 EST |
