# Session: bob-cli-12c.1.3

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-12c](../users/bbugyi200/machines/athena/hoods/bob-cli-12c/README.md) / bob-cli-12c.1.3

Owner: `bbugyi200.athena` · Hood: `bob-cli-12c` · Members: 11 · Bead: [bob-cli-12c.1.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12c/bob-cli-12c.1.3.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-12c.1.3--plan [completed]"]
  n1["bob-cli-12c.1.3--mon [failed]"]
  n0 --> n1
  n2["bob-cli-12c.1.3--1 [completed]"]
  n0 --> n2
  n3["bob-cli-12c.1.3--5 [completed]"]
  n0 --> n3
  n4["bob-cli-12c.1.3--mon-2 [completed]"]
  n0 --> n4
  n5["bob-cli-12c.1.3--mon-3 [completed]"]
  n0 --> n5
  n6["bob-cli-12c.1.3--4 [completed]"]
  n0 --> n6
  n7["bob-cli-12c.1.3--3 [completed]"]
  n0 --> n7
  n8["bob-cli-12c.1.3--mon-1 [stopped]"]
  n0 --> n8
  n9["bob-cli-12c.1.3--mon-0 [failed]"]
  n0 --> n9
  n10["bob-cli-12c.1.3--2 [completed]"]
  n0 --> n10
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-12c.1.3--plan | completed | opus / claude | 2026-12-23T11:59:24.802540+00:00 → 2026-12-23T13:39:25.553119+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-12c.1.3--mon | failed | opus / claude | 2026-12-23T13:38:28.902767+00:00 → 2026-12-23T15:14:08.559608+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-12c.1.3--1 | completed | opus / claude | 2026-12-23T15:14:08.150459+00:00 → 2026-12-23T16:35:45.941198+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--1/chat.md) |
| <a id="member-5"></a>5 | bob-cli-12c.1.3--5 | completed | opus / claude | 2026-12-24T01:21:40.523677+00:00 → 2026-12-24T01:24:01.815227+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--5/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--5/chat.md) |
| <a id="member-mon-2"></a>mon-2 | bob-cli-12c.1.3--mon-2 | completed | opus / claude | 2026-12-23T23:37:02.345016+00:00 → 2026-12-24T00:36:23.123054+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--mon-2/chat.md) |
| <a id="member-mon-3"></a>mon-3 | bob-cli-12c.1.3--mon-3 | completed | opus / claude | 2026-12-24T01:13:50.757490+00:00 → 2026-12-24T01:21:40.859105+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--mon-3/chat.md) |
| <a id="member-4"></a>4 | bob-cli-12c.1.3--4 | completed | opus / claude | 2026-12-24T00:36:22.920569+00:00 → 2026-12-24T01:15:28.876298+00:00 | [1](../agents/bbugyi200.athena.bob-cli-12c.1.3--4/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--4/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--4/chat.md) |
| <a id="member-3"></a>3 | bob-cli-12c.1.3--3 | completed | opus / claude | 2026-12-23T19:53:45.221865+00:00 → 2026-12-23T23:37:46.117191+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--3/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-12c.1.3--mon-1 | stopped | opus / claude | 2026-12-23T19:42:19.296601+00:00 → 2026-12-23T19:51:26.507974+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--mon-1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-12c.1.3--mon-0 | failed | opus / claude | 2026-12-23T16:34:58.552767+00:00 → 2026-12-23T18:47:59.855815+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--mon-0/chat.md) |
| <a id="member-2"></a>2 | bob-cli-12c.1.3--2 | completed | opus / claude | 2026-12-23T18:48:03.610373+00:00 → 2026-12-23T19:43:12.322618+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.3--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.3--2/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 4 | bob-cli | [`ee4d21a`](https://github.com/bobs-org/bob-cli/commit/ee4d21a071ea2c8e735dbe9dedd5289951509cf3) | feat(capture)!: make slash always type hash and backslash always type percent | 2026-12-23 20:14:24 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-12c](bbugyi200.athena.bob-cli-12c.md) (session · 3) | ancestor | completed 3 |
| [bob-cli-12c.1.1](../agents/bbugyi200.athena.bob-cli-12c.1.1/README.md) | bob-cli-12c.1 hood | completed |
| [bob-cli-12c.1.2](bbugyi200.athena.bob-cli-12c.1.2.md) (session · 27) | bob-cli-12c.1 hood | completed 20, failed 7 |
| [bob-cli-12c.1.land](bbugyi200.athena.bob-cli-12c.1.land.md) (session · 3) | bob-cli-12c.1 hood | active 2, completed 1 |
| [bob-cli-12c.](../users/bbugyi200/machines/athena/hoods/bob-cli-12c/README.md) | ancestor hood | — |
