# Session: gp

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [gp](../users/bbugyi200/machines/apollo/hoods/gp/README.md) / gp

Owner: `bbugyi200.apollo` · Hood: `gp` · Members: 5

## Lineage

```mermaid
flowchart TD
  n0["gp--mon [completed]"]
  n1["gp--code [completed]"]
  n0 --> n1
  n2["gp--gate [completed]"]
  n0 --> n2
  n3["gp--1 [completed]"]
  n0 --> n3
  n4["gp--plan [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | gp--mon | completed | gpt-6-luna / codex | 2026-11-30T17:54:06.740412+00:00 → 2026-11-30T18:10:22.011646+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gp--mon/chat.md) |
| <a id="member-code"></a>code | gp--code | completed | gpt-6-luna / codex | 2026-11-30T17:07:10.585591+00:00 → 2026-11-30T17:57:07.559206+00:00 | [1](../agents/bbugyi200.apollo.gp--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gp--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.gp--code/chat.md) |
| <a id="member-gate"></a>gate | gp--gate | completed | opus / claude | 2026-11-30T17:05:37.695376+00:00 → 2026-11-30T17:06:26.505552+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gp--gate/chat.md) |
| <a id="member-1"></a>1 | gp--1 | completed | gpt-6-luna / codex | 2026-11-30T18:10:21.945726+00:00 → 2026-11-30T18:12:21.153117+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gp--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.gp--1/chat.md) |
| <a id="member-plan"></a>plan | gp--plan | completed | opus / claude | 2026-11-30T16:53:50.778906+00:00 → 2026-11-30T17:04:32.598059+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gp--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.gp--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`e5cffa4`](https://github.com/bobs-org/bob-cli/commit/e5cffa4048b1c1dc33a1f1c93dc511a7e018a790) | feat(capture): expand dot to Work Log star | 2026-11-30 12:55:44 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [gp.f0](bbugyi200.apollo.gp.f0.md) (session · 3) | descendant | completed 3 |
| [gp.f0.f0](../agents/bbugyi200.apollo.gp.f0.f0/README.md) | descendant | active |
