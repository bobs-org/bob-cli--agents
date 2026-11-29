# Session: gh

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [gh](../users/bbugyi200/machines/apollo/hoods/gh/README.md) / gh

Owner: `bbugyi200.apollo` · Hood: `gh` · Members: 4

## Lineage

```mermaid
flowchart TD
  n0["gh--code [completed]"]
  n1["gh--plan [completed]"]
  n0 --> n1
  n2["gh--gate [completed]"]
  n0 --> n2
  n3["gh--mon [active]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | gh--code | completed | gpt-6-luna / codex | 2026-11-29T21:29:25.321607+00:00 → 2026-11-29T21:53:11.844577+00:00 | [1](../agents/bbugyi200.apollo.gh--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gh--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--code/chat.md) |
| <a id="member-plan"></a>plan | gh--plan | completed | opus / claude | 2026-11-29T21:06:39.732042+00:00 → 2026-11-29T21:21:27.021143+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gh--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--plan/chat.md) |
| <a id="member-gate"></a>gate | gh--gate | completed | opus / claude | 2026-11-29T21:23:00.719306+00:00 → 2026-11-29T21:26:37.906038+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gh--gate/chat.md) |
| <a id="member-mon"></a>mon | gh--mon | active | gpt-6-luna / codex | 2026-11-29T21:51:44.057202+00:00 | 0 | — | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`af3ba67`](https://github.com/bobs-org/bob-cli/commit/af3ba67a4ed88e2b09273e7f780b9c0804eb056a) | feat(tick): add settled task tidy step | 2026-11-29 16:52:44 EST |
