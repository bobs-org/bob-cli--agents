# Session: bob-cli-1ax.1.6

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1ax](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) / bob-cli-1ax.1.6

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1ax` · Members: 8 · Bead: [bob-cli-1ax.1.6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ax/bob-cli-1ax.1.6.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1ax.1.6--mon-2 [active]"]
  n1["bob-cli-1ax.1.6--mon-1 [completed]"]
  n0 --> n1
  n2["bob-cli-1ax.1.6--1 [completed]"]
  n0 --> n2
  n3["bob-cli-1ax.1.6--mon [failed]"]
  n0 --> n3
  n4["bob-cli-1ax.1.6--plan [completed]"]
  n0 --> n4
  n5["bob-cli-1ax.1.6--3 [completed]"]
  n0 --> n5
  n6["bob-cli-1ax.1.6--mon-0 [failed]"]
  n0 --> n6
  n7["bob-cli-1ax.1.6--2 [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-2"></a>mon-2 | bob-cli-1ax.1.6--mon-2 | active | gemini-4-neon-xhigh / agy | 2026-12-31T01:14:15.519711+00:00 | 0 | — | — |
| <a id="member-mon-1"></a>mon-1 | bob-cli-1ax.1.6--mon-1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T23:48:31.066651+00:00 → 2026-12-31T00:57:56.947795+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--mon-1/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1ax.1.6--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T22:41:53.916542+00:00 → 2026-12-30T23:04:00.657457+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1ax.1.6--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-30T21:16:28.763798+00:00 → 2026-12-30T22:41:39.297411+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1ax.1.6--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-30T20:31:58.888228+00:00 → 2026-12-30T21:17:32.754512+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--plan/chat.md) |
| <a id="member-3"></a>3 | bob-cli-1ax.1.6--3 | completed | gemini-4-neon-xhigh / agy | 2026-12-31T00:58:35.625512+00:00 → 2026-12-31T01:16:27.557323+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--3/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1ax.1.6--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T23:02:39.925619+00:00 → 2026-12-30T23:43:30.789746+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--mon-0/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1ax.1.6--2 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T23:43:53.295305+00:00 → 2026-12-30T23:49:40.473844+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ax.1.6--2/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1ax](../agents/bbugyi200.apollo.bob-cli-1ax/README.md) | ancestor | active |
| [bob-cli-1ax.1.1](../agents/bbugyi200.apollo.bob-cli-1ax.1.1/README.md) | bob-cli-1ax.1 hood | completed |
| [bob-cli-1ax.1.2](bbugyi200.apollo.bob-cli-1ax.1.2.md) (session · 5) | bob-cli-1ax.1 hood | completed 4, failed 1 |
| [bob-cli-1ax.1.3](bbugyi200.apollo.bob-cli-1ax.1.3.md) (session · 9) | bob-cli-1ax.1 hood | completed 4, failed 4, waiting 1 |
| [bob-cli-1ax.1.3](../agents/bbugyi200.apollo.bob-cli-1ax.1.3/README.md) | bob-cli-1ax.1 hood | completed |
| [bob-cli-1ax.1.4](bbugyi200.apollo.bob-cli-1ax.1.4.md) (session · 7) | bob-cli-1ax.1 hood | completed 6, failed 1 |
| [bob-cli-1ax.1.5](bbugyi200.apollo.bob-cli-1ax.1.5.md) (session · 3) | bob-cli-1ax.1 hood | completed 2, failed 1 |
| [bob-cli-1ax.1.7](bbugyi200.apollo.bob-cli-1ax.1.7.md) (session · 11) | bob-cli-1ax.1 hood | completed 9, failed 2 |
| [bob-cli-1ax.1.8](../agents/bbugyi200.apollo.bob-cli-1ax.1.8/README.md) | bob-cli-1ax.1 hood | completed |
| [bob-cli-1ax.1.9](bbugyi200.apollo.bob-cli-1ax.1.9.md) (session · 5) | bob-cli-1ax.1 hood | completed 5 |
| [bob-cli-1ax.1.land](../agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) | bob-cli-1ax.1 hood | waiting |
| [bob-cli-1ax.](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ax/README.md) | ancestor hood | — |
