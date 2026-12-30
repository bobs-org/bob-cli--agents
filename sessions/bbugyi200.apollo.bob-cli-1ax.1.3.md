# Session: bob-cli-1ax.1.3

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1ax](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) / bob-cli-1ax.1.3

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1ax` · Members: 9 · Bead: [bob-cli-1ax.1.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ax/bob-cli-1ax.1.3.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1ax.1.3--3 [completed]"]
  n1["bob-cli-1ax.1.3--mon-2 [failed]"]
  n0 --> n1
  n2["bob-cli-1ax.1.3--4 [waiting]"]
  n0 --> n2
  n3["bob-cli-1ax.1.3--1 [completed]"]
  n0 --> n3
  n4["bob-cli-1ax.1.3--plan [completed]"]
  n0 --> n4
  n5["bob-cli-1ax.1.3--mon-1 [failed]"]
  n0 --> n5
  n6["bob-cli-1ax.1.3--mon [failed]"]
  n0 --> n6
  n7["bob-cli-1ax.1.3--2 [completed]"]
  n0 --> n7
  n8["bob-cli-1ax.1.3--mon-0 [failed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-3"></a>3 | bob-cli-1ax.1.3--3 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T10:03:42.598862+00:00 → 2026-12-30T10:16:19.572505+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--3/chat.md) |
| <a id="member-mon-2"></a>mon-2 | bob-cli-1ax.1.3--mon-2 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T10:15:07.887264+00:00 → 2026-12-30T10:26:57.403033+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--mon-2/chat.md) |
| <a id="member-4"></a>4 | bob-cli-1ax.1.3--4 | waiting | gemini-4-neon-xhigh / agy | 20261230051717 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--4/prompt.md) | — |
| <a id="member-1"></a>1 | bob-cli-1ax.1.3--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T08:15:39.884709+00:00 → 2026-12-30T08:21:18.828229+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1ax.1.3--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-30T06:24:30.006459+00:00 → 2026-12-30T07:20:06.640949+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--plan/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-1ax.1.3--mon-1 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T09:18:37.221401+00:00 → 2026-12-30T09:47:24.550969+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--mon-1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1ax.1.3--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-30T07:18:08.755734+00:00 → 2026-12-30T07:37:10.115303+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1ax.1.3--2 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T09:09:12.188950+00:00 → 2026-12-30T09:19:52.252281+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1ax.1.3--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T08:20:13.645366+00:00 → 2026-12-30T08:50:52.326131+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.3--mon-0/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1ax](../agents/bbugyi200.apollo.bob-cli-1ax/README.md) | ancestor | active |
| [bob-cli-1ax.1.1](../agents/bbugyi200.apollo.bob-cli-1ax.1.1/README.md) | bob-cli-1ax.1 hood | completed |
| [bob-cli-1ax.1.2](bbugyi200.apollo.bob-cli-1ax.1.2.md) (session · 4) | bob-cli-1ax.1 hood | active 1, completed 2, failed 1 |
| [bob-cli-1ax.1.2](../agents/bbugyi200.apollo.bob-cli-1ax.1.2/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.1.4](bbugyi200.apollo.bob-cli-1ax.1.4.md) (session · 7) | bob-cli-1ax.1 hood | completed 6, failed 1 |
| [bob-cli-1ax.1.5](bbugyi200.apollo.bob-cli-1ax.1.5.md) (session · 3) | bob-cli-1ax.1 hood | completed 2, failed 1 |
| [bob-cli-1ax.1.6](../agents/bbugyi200.apollo.bob-cli-1ax.1.6/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.1.7](../agents/bbugyi200.apollo.bob-cli-1ax.1.7/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.1.8](../agents/bbugyi200.apollo.bob-cli-1ax.1.8/README.md) | bob-cli-1ax.1 hood | completed |
| [bob-cli-1ax.1.9](../agents/bbugyi200.apollo.bob-cli-1ax.1.9/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.1.land](../agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) | ancestor hood | — |
