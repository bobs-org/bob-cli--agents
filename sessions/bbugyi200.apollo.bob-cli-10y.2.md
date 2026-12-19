# Session: bob-cli-10y.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-10y](../users/bbugyi200/machines/apollo/hoods/bob-cli-10y/README.md) / bob-cli-10y.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-10y` · Members: 9 · Bead: [bob-cli-10y.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10y/bob-cli-10y.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-10y.2--mon-1 [failed]"]
  n1["bob-cli-10y.2--mon-2 [completed]"]
  n0 --> n1
  n2["bob-cli-10y.2--mon-0 [failed]"]
  n0 --> n2
  n3["bob-cli-10y.2--plan [completed]"]
  n0 --> n3
  n4["bob-cli-10y.2--3 [completed]"]
  n0 --> n4
  n5["bob-cli-10y.2--4 [completed]"]
  n0 --> n5
  n6["bob-cli-10y.2--1 [completed]"]
  n0 --> n6
  n7["bob-cli-10y.2--mon [failed]"]
  n0 --> n7
  n8["bob-cli-10y.2--2 [completed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-1"></a>mon-1 | bob-cli-10y.2--mon-1 | failed | gpt-6-luna / codex | 2026-12-19T05:43:23.768747+00:00 → 2026-12-19T06:06:38.922805+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--mon-1/chat.md) |
| <a id="member-mon-2"></a>mon-2 | bob-cli-10y.2--mon-2 | completed | gpt-6-luna / codex | 2026-12-19T06:09:40.927272+00:00 → 2026-12-19T06:33:27.905196+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--mon-2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-10y.2--mon-0 | failed | gpt-6-luna / codex | 2026-12-19T05:07:52.957740+00:00 → 2026-12-19T05:26:35.568925+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-10y.2--plan | completed | gpt-6-luna / codex | 2026-12-19T03:57:26.293540+00:00 → 2026-12-19T04:45:55.692517+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--plan/chat.md) |
| <a id="member-3"></a>3 | bob-cli-10y.2--3 | completed | gpt-6-luna / codex | 2026-12-19T06:06:54.855867+00:00 → 2026-12-19T06:11:13.575740+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10y.2--3/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--3/chat.md) |
| <a id="member-4"></a>4 | bob-cli-10y.2--4 | completed | gpt-6-luna / codex | 2026-12-19T06:33:45.184139+00:00 → 2026-12-19T06:36:59.002284+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--4/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--4/chat.md) |
| <a id="member-1"></a>1 | bob-cli-10y.2--1 | completed | gpt-6-luna / codex | 2026-12-19T04:50:55.229627+00:00 → 2026-12-19T05:10:06.831728+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10y.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-10y.2--mon | failed | gpt-6-luna / codex | 2026-12-19T04:44:59.368118+00:00 → 2026-12-19T04:50:55.313632+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-10y.2--2 | completed | gpt-6-luna / codex | 2026-12-19T05:26:35.448628+00:00 → 2026-12-19T05:45:33.713396+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10y.2--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10y.2--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10y.2--2/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`e66c779`](https://github.com/bobs-org/bob-cli/commit/e66c7791314d4921b3487e3fdb28cc6fb8f7dded) | fix(bank): correct flag planning error handling | 2026-12-19 00:09:24 EST |
| 2 | bob-cli | [`ba7af26`](https://github.com/bobs-org/bob-cli/commit/ba7af26860a1e54c1126d2a476dbbbaed92ac03a) | fix(bank): correct flag row rendering and catalog | 2026-12-19 00:44:43 EST |
| 3 | bob-cli | [`b729099`](https://github.com/bobs-org/bob-cli/commit/b72909997d2e13fa817b7635b6a09d35d9faf0e5) | test(catalog): update command count assertions | 2026-12-19 01:10:34 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-10y.1](../agents/bbugyi200.apollo.bob-cli-10y.1/README.md) | bob-cli-10y hood | completed |
| [bob-cli-10y.3](../agents/bbugyi200.apollo.bob-cli-10y.3/README.md) | bob-cli-10y hood | completed |
| [bob-cli-10y.4](../agents/bbugyi200.apollo.bob-cli-10y.4/README.md) | bob-cli-10y hood | completed |
| [bob-cli-10y.5](../agents/bbugyi200.apollo.bob-cli-10y.5/README.md) | bob-cli-10y hood | completed |
| [bob-cli-10y.land](bbugyi200.apollo.bob-cli-10y.land.md) (session · 3) | bob-cli-10y hood | active 2, completed 1 |
