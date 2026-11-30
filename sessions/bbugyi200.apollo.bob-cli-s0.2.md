# Session: bob-cli-s0.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s0](../users/bbugyi200/machines/apollo/hoods/bob-cli-s0/README.md) / bob-cli-s0.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s0` · Members: 9 · Bead: [bob-cli-s0.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s0/bob-cli-s0.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s0.2--mon [failed]"]
  n1["bob-cli-s0.2--mon-1 [failed]"]
  n0 --> n1
  n2["bob-cli-s0.2--mon-2 [completed]"]
  n0 --> n2
  n3["bob-cli-s0.2--2 [completed]"]
  n0 --> n3
  n4["bob-cli-s0.2--1 [completed]"]
  n0 --> n4
  n5["bob-cli-s0.2--4 [completed]"]
  n0 --> n5
  n6["bob-cli-s0.2--mon-0 [failed]"]
  n0 --> n6
  n7["bob-cli-s0.2--plan [completed]"]
  n0 --> n7
  n8["bob-cli-s0.2--3 [completed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-s0.2--mon | failed | gpt-6-luna / codex | 2026-11-29T18:23:19.720315+00:00 → 2026-11-29T18:58:28.851759+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--mon/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-s0.2--mon-1 | failed | gpt-6-luna / codex | 2026-11-29T19:20:41.693968+00:00 → 2026-11-29T19:25:42.793986+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--mon-1/chat.md) |
| <a id="member-mon-2"></a>mon-2 | bob-cli-s0.2--mon-2 | completed | gpt-6-luna / codex | 2026-11-29T19:27:41.895759+00:00 → 2026-11-29T19:59:13.375186+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--mon-2/chat.md) |
| <a id="member-2"></a>2 | bob-cli-s0.2--2 | completed | gpt-6-luna / codex | 2026-11-29T19:15:49.493741+00:00 → 2026-11-29T19:21:24.421845+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.2--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s0.2--1 | completed | gpt-6-luna / codex | 2026-11-29T18:58:28.655562+00:00 → 2026-11-29T19:14:18.649856+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s0.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--1/chat.md) |
| <a id="member-4"></a>4 | bob-cli-s0.2--4 | completed | gpt-6-luna / codex | 2026-11-29T19:59:49.399538+00:00 → 2026-11-29T20:03:15.124854+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.2--4/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--4/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-s0.2--mon-0 | failed | gpt-6-luna / codex | 2026-11-29T19:10:35.950779+00:00 → 2026-11-29T19:15:49.962847+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s0.2--plan | completed | gpt-6-luna / codex | 2026-11-29T17:48:57.324650+00:00 → 2026-11-29T18:25:13.207657+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--plan/chat.md) |
| <a id="member-3"></a>3 | bob-cli-s0.2--3 | completed | gpt-6-luna / codex | 2026-11-29T19:25:42.370210+00:00 → 2026-11-29T19:28:28.139228+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s0.2--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s0.2--3/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`5858e60`](https://github.com/bobs-org/bob-cli/commit/5858e607e01f86d0fcec86b714ab87558149f04b) | docs(capture): describe item-start backslash hash alias | 2026-11-29 14:13:10 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s0.1](bbugyi200.apollo.bob-cli-s0.1.md) (session · 5) | bob-cli-s0 hood | completed 4, failed 1 |
| [bob-cli-s0.land](bbugyi200.apollo.bob-cli-s0.land.md) (session · 16) | bob-cli-s0 hood | active 1, completed 10, failed 5 |
