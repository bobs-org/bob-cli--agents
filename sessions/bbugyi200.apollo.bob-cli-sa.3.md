# Session: bob-cli-sa.3

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-sa](../users/bbugyi200/machines/apollo/hoods/bob-cli-sa/README.md) / bob-cli-sa.3

Owner: `bbugyi200.apollo` · Hood: `bob-cli-sa` · Members: 4 · Bead: [bob-cli-sa.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sa/bob-cli-sa.3.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sa.3--plan [completed]"]
  n1["bob-cli-sa.3--mon-0 [active]"]
  n0 --> n1
  n2["bob-cli-sa.3--1 [completed]"]
  n0 --> n2
  n3["bob-cli-sa.3--mon [failed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-sa.3--plan | completed | gpt-6-luna / codex | 2026-11-30T18:26:08.213632+00:00 → 2026-11-30T19:35:29.926062+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-sa.3--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sa.3--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-sa.3--mon-0 | active | gpt-6-luna / codex | 2026-11-30T20:02:17.198734+00:00 | 0 | — | — |
| <a id="member-1"></a>1 | bob-cli-sa.3--1 | completed | gpt-6-luna / codex | 2026-11-30T19:40:45.062069+00:00 → 2026-11-30T20:04:14.807186+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-sa.3--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sa.3--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-sa.3--mon | failed | gpt-6-luna / codex | 2026-11-30T19:32:51.368476+00:00 → 2026-11-30T19:40:45.437881+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-sa.3--mon/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sa.1](../agents/bbugyi200.apollo.bob-cli-sa.1/README.md) | bob-cli-sa hood | completed |
| [bob-cli-sa.2](../agents/bbugyi200.apollo.bob-cli-sa.2/README.md) | bob-cli-sa hood | completed |
| [bob-cli-sa.4](../agents/bbugyi200.apollo.bob-cli-sa.4/README.md) | bob-cli-sa hood | waiting |
| [bob-cli-sa.5](../agents/bbugyi200.apollo.bob-cli-sa.5/README.md) | bob-cli-sa hood | waiting |
| [bob-cli-sa.land](../agents/bbugyi200.apollo.bob-cli-sa.land/README.md) | bob-cli-sa hood | waiting |
