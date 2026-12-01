# Session: bob-cli-s8.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s8](../users/bbugyi200/machines/apollo/hoods/bob-cli-s8/README.md) / bob-cli-s8.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s8` · Members: 9 · Bead: [bob-cli-s8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s8.1--3 [completed]"]
  n1["bob-cli-s8.1--code [completed]"]
  n0 --> n1
  n2["bob-cli-s8.1--mon-0 [failed]"]
  n0 --> n2
  n3["bob-cli-s8.1--plan [completed]"]
  n0 --> n3
  n4["bob-cli-s8.1--mon [failed]"]
  n0 --> n4
  n5["bob-cli-s8.1--2 [completed]"]
  n0 --> n5
  n6["bob-cli-s8.1--1 [completed]"]
  n0 --> n6
  n7["bob-cli-s8.1--gate [completed]"]
  n0 --> n7
  n8["bob-cli-s8.1--mon-1 [failed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-3"></a>3 | bob-cli-s8.1--3 | completed | muse-spark-1.3-contributor / muse | 2026-11-30T11:18:09.576410+00:00 → 2026-11-30T11:30:56.038301+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s8.1--3/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.1--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--3/chat.md) |
| <a id="member-code"></a>code | bob-cli-s8.1--code | completed | muse-spark-1.3-contributor / muse | 2026-11-30T09:18:44.700995+00:00 → 2026-11-30T10:37:07.198957+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s8.1--code/README.md#commits) | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--code/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-s8.1--mon-0 | failed | muse-spark-1.3-contributor / muse | 2026-11-30T10:51:45.015388+00:00 → 2026-11-30T10:54:34.926385+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s8.1--plan | completed | gpt-6-astra / codex | 2026-11-30T09:08:42.139049+00:00 → 2026-11-30T10:37:07.198957+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-s8.1--mon | failed | muse-spark-1.3-contributor / muse | 2026-11-30T10:35:03.893580+00:00 → 2026-11-30T10:42:32.634210+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-s8.1--2 | completed | muse-spark-1.3-contributor / muse | 2026-11-30T10:54:34.500058+00:00 → 2026-11-30T11:11:21.489881+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.1--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-s8.1--1 | completed | muse-spark-1.3-contributor / muse | 2026-11-30T10:42:32.200720+00:00 → 2026-11-30T10:53:17.291373+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--1/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-s8.1--gate | completed | gpt-6-astra / codex | 2026-11-30T09:17:57.709002+00:00 → 2026-11-30T09:18:06.123764+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--gate/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-s8.1--mon-1 | failed | muse-spark-1.3-contributor / muse | 2026-11-30T11:09:03.926583+00:00 → 2026-11-30T11:18:10.030629+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.1--mon-1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`56e7e16`](https://github.com/bobs-org/bob-cli/commit/56e7e161261d0cde8296e49690c86b09e4fe8c54) | feat(day-span): add pure Gap Time engine, conformance vectors, and contract | 2026-11-30 05:36:03 EST |
| 3 | bob-cli | [`308a71e`](https://github.com/bobs-org/bob-cli/commit/308a71e9d9297b8dcd960425798b15a74a23dfca) | fix(day-span): collapse let-chains for fmt and collapsible-if gates | 2026-11-30 06:30:04 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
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
| [bob-cli-s8.4](bbugyi200.apollo.bob-cli-s8.4.md) (session · 5) | bob-cli-s8 hood | completed 4, failed 1 |
| [bob-cli-s8.5](bbugyi200.apollo.bob-cli-s8.5.md) (session · 3) | bob-cli-s8 hood | completed 2, failed 1 |
| [bob-cli-s8.6](bbugyi200.apollo.bob-cli-s8.6.md) (session · 17) | bob-cli-s8 hood | completed 12, failed 5 |
| [bob-cli-s8.7](bbugyi200.apollo.bob-cli-s8.7.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.8](bbugyi200.apollo.bob-cli-s8.8.md) (session · 17) | bob-cli-s8 hood | completed 10, failed 7 |
| [bob-cli-s8.9](bbugyi200.apollo.bob-cli-s8.9.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.land](bbugyi200.apollo.bob-cli-s8.land.md) (session · 2) | bob-cli-s8 hood | active 1, completed 1 |
