# Session: bob-cli-s8.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s8](../users/bbugyi200/machines/apollo/hoods/bob-cli-s8/README.md) / bob-cli-s8.4

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s8` · Members: 5 · Bead: [bob-cli-s8.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s8.4--code [completed]"]
  n1["bob-cli-s8.4--plan [completed]"]
  n0 --> n1
  n2["bob-cli-s8.4--mon [failed]"]
  n0 --> n2
  n3["bob-cli-s8.4--gate [completed]"]
  n0 --> n3
  n4["bob-cli-s8.4--1 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-s8.4--code | completed | grok-4.6 / grok | 2026-11-30T21:27:32.478124+00:00 → 2026-11-30T23:06:10.451299+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s8.4--code/README.md#commits) | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.4--code/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s8.4--plan | completed | gpt-6-astra / codex | 2026-11-30T21:19:49.801164+00:00 → 2026-11-30T23:06:10.451299+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.4--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.4--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-s8.4--mon | failed | grok-4.6 / grok | 2026-11-30T23:03:27.620562+00:00 → 2026-11-30T23:11:24.738339+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.4--mon/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-s8.4--gate | completed | gpt-6-astra / codex | 2026-11-30T21:26:45.744381+00:00 → 2026-11-30T21:26:52.869443+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.4--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s8.4--1 | completed | grok-4.6 / grok | 2026-11-30T23:11:24.572574+00:00 → 2026-11-30T23:14:48.632220+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.4--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.4--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`0eef605`](https://github.com/bobs-org/bob-cli/commit/0eef6055f3509e2c5e01e0e105d5db8681e06df8) | feat(stats): report Gap Time, day spans, and open-past health | 2026-11-30 18:04:58 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s8.1](bbugyi200.apollo.bob-cli-s8.1.md) (session · 9) | bob-cli-s8 hood | completed 6, failed 3 |
| [bob-cli-s8.10](bbugyi200.apollo.bob-cli-s8.10.md) (session · 11) | bob-cli-s8 hood | completed 10, failed 1 |
| [bob-cli-s8.11](../agents/bbugyi200.apollo.bob-cli-s8.11/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.12](../agents/bbugyi200.apollo.bob-cli-s8.12/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.2](../agents/bbugyi200.apollo.bob-cli-s8.2/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3](bbugyi200.apollo.bob-cli-s8.3.md) (session · 3) | bob-cli-s8 hood | active 1, completed 2 |
| [bob-cli-s8.3.1.1](../agents/bbugyi200.apollo.bob-cli-s8.3.1.1/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.2](../agents/bbugyi200.apollo.bob-cli-s8.3.1.2/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.3](../agents/bbugyi200.apollo.bob-cli-s8.3.1.3/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.4](../agents/bbugyi200.apollo.bob-cli-s8.3.1.4/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.land](bbugyi200.apollo.bob-cli-s8.3.1.land.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.5](bbugyi200.apollo.bob-cli-s8.5.md) (session · 3) | bob-cli-s8 hood | completed 2, failed 1 |
| [bob-cli-s8.6](bbugyi200.apollo.bob-cli-s8.6.md) (session · 17) | bob-cli-s8 hood | completed 12, failed 5 |
| [bob-cli-s8.7](bbugyi200.apollo.bob-cli-s8.7.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.8](bbugyi200.apollo.bob-cli-s8.8.md) (session · 17) | bob-cli-s8 hood | completed 10, failed 7 |
| [bob-cli-s8.9](bbugyi200.apollo.bob-cli-s8.9.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.land](bbugyi200.apollo.bob-cli-s8.land.md) (session · 2) | bob-cli-s8 hood | active 1, completed 1 |
