# Session: bob-cli-s3.4

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s3](../users/bbugyi200/machines/apollo/hoods/bob-cli-s3/README.md) / bob-cli-s3.4

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s3` · Members: 7 · Bead: [bob-cli-s3.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.4.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s3.4--mon [failed]"]
  n1["bob-cli-s3.4--plan [completed]"]
  n0 --> n1
  n2["bob-cli-s3.4--2 [completed]"]
  n0 --> n2
  n3["bob-cli-s3.4--code [completed]"]
  n0 --> n3
  n4["bob-cli-s3.4--mon-0 [completed]"]
  n0 --> n4
  n5["bob-cli-s3.4--1 [completed]"]
  n0 --> n5
  n6["bob-cli-s3.4--gate [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-s3.4--mon | failed | gpt-6-luna / codex | 2026-11-30T03:09:09.940189+00:00 → 2026-11-30T03:26:04.802624+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s3.4--plan | completed | gpt-6-astra / codex | 2026-11-30T01:42:48.161417+00:00 → 2026-11-30T03:11:31.596882+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.4--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-s3.4--2 | completed | gpt-6-luna / codex | 2026-11-30T03:51:34.302668+00:00 → 2026-11-30T04:10:42.415671+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s3.4--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.4--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--2/chat.md) |
| <a id="member-code"></a>code | bob-cli-s3.4--code | completed | gpt-6-luna / codex | 2026-11-30T01:49:49.245914+00:00 → 2026-11-30T03:11:31.596882+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--code/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-s3.4--mon-0 | completed | gpt-6-luna / codex | 2026-11-30T03:35:32.251845+00:00 → 2026-11-30T03:51:34.548108+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--mon-0/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s3.4--1 | completed | gpt-6-luna / codex | 2026-11-30T03:26:04.533225+00:00 → 2026-11-30T03:37:15.962070+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s3.4--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--1/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-s3.4--gate | completed | gpt-6-astra / codex | 2026-11-30T01:48:58.814965+00:00 → 2026-11-30T01:49:06.134543+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s3.4--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`6ddb94c`](https://github.com/bobs-org/bob-cli/commit/6ddb94c90c6cbba3d5c0a265614a1a7e99ca1c17) | feat(capture): add directive completion menus | 2026-11-29 23:09:57 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s3.1](../agents/bbugyi200.apollo.bob-cli-s3.1/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.2](bbugyi200.apollo.bob-cli-s3.2.md) (session · 7) | bob-cli-s3 hood | completed 6, failed 1 |
| [bob-cli-s3.3](bbugyi200.apollo.bob-cli-s3.3.md) (session · 3) | bob-cli-s3 hood | completed 3 |
| [bob-cli-s3.5](../agents/bbugyi200.apollo.bob-cli-s3.5/README.md) | bob-cli-s3 hood | completed |
| [bob-cli-s3.6](bbugyi200.apollo.bob-cli-s3.6.md) (session · 5) | bob-cli-s3 hood | completed 4, failed 1 |
| [bob-cli-s3.land](bbugyi200.apollo.bob-cli-s3.land.md) (session · 3) | bob-cli-s3 hood | active 2, completed 1 |
