# Session: bob-cli-sd.4.1.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-sd](../users/bbugyi200/machines/athena/hoods/bob-cli-sd/README.md) / bob-cli-sd.4.1.land

Owner: `bbugyi200.athena` · Hood: `bob-cli-sd` · Members: 5 · Bead: [bob-cli-sd.4.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.4.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sd.4.1.land--code [completed]"]
  n1["bob-cli-sd.4.1.land--gate [completed]"]
  n0 --> n1
  n2["bob-cli-sd.4.1.land--1 [completed]"]
  n0 --> n2
  n3["bob-cli-sd.4.1.land--mon [failed]"]
  n0 --> n3
  n4["bob-cli-sd.4.1.land--plan [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-sd.4.1.land--code | completed | muse-spark-1.3-contributor / muse | 2026-12-01T03:13:13.363568+00:00 → 2026-12-01T04:00:34.744327+00:00 | [1](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--code/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--code/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-sd.4.1.land--gate | completed | gpt-6-astra / codex | 2026-12-01T03:12:29.782473+00:00 → 2026-12-01T03:12:36.029614+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-sd.4.1.land--1 | completed | muse-spark-1.3-contributor / muse | 2026-12-01T04:01:49.435974+00:00 → 2026-12-01T04:17:36.779931+00:00 | [1](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--1/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-sd.4.1.land--mon | failed | muse-spark-1.3-contributor / muse | 2026-12-01T03:58:43.207632+00:00 → 2026-12-01T04:01:49.548964+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-sd.4.1.land--plan | completed | gpt-6-astra / codex | 2026-12-01T03:01:19.519402+00:00 → 2026-12-01T04:00:34.744327+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-sd.4.1.land--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`713503d`](https://github.com/bobs-org/bob-cli/commit/713503d335a3a17f161231276220ab8f67e288e9) | fix(dependent-moves): repair stayed reports, inverse mirrors, and canonical indent | 2026-11-30 22:59:40 EST |
| 1 | bob-cli | [`c207dda`](https://github.com/bobs-org/bob-cli/commit/c207dda5f5ada0225c9abc13722a2236d1634651) | fix(completion): suppress vault-cache writes during completion providers | 2026-11-30 23:17:01 EST |
| — | bob-cli | [`1d05649`](https://github.com/bobs-org/bob-cli/commit/1d05649ca98d75a6a2c6e753824dc59ef2b952a5) | test(dependent-moves): cover mirror and stayed-identity landing gaps | 2026-12-01 06:58:49 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sd.4](bbugyi200.athena.bob-cli-sd.4.md) (session · 3) | ancestor | active 1, completed 2 |
| [bob-cli-sd.4.1.1](bbugyi200.athena.bob-cli-sd.4.1.1.md) (session · 5) | bob-cli-sd.4.1 hood | completed 4, failed 1 |
| [bob-cli-sd.4.1.1](../agents/bbugyi200.athena.bob-cli-sd.4.1.1/README.md) | bob-cli-sd.4.1 hood | active |
| [bob-cli-sd.4.1.2](../agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | bob-cli-sd.4.1 hood | completed |
| [bob-cli-sd.4.1.3](bbugyi200.athena.bob-cli-sd.4.1.3.md) (session · 3) | bob-cli-sd.4.1 hood | completed 3 |
| [bob-cli-sd.1](../agents/bbugyi200.athena.bob-cli-sd.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.10](bbugyi200.athena.bob-cli-sd.10.md) (session · 2) | bob-cli-sd hood | completed 1, failed 1 |
| [bob-cli-sd.10](../agents/bbugyi200.athena.bob-cli-sd.10/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.2](../agents/bbugyi200.athena.bob-cli-sd.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.3](../agents/bbugyi200.athena.bob-cli-sd.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5](bbugyi200.athena.bob-cli-sd.5.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.5.1.1](../agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.2](../agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.3](bbugyi200.athena.bob-cli-sd.5.1.3.md) (session · 4) | bob-cli-sd hood | active 1, completed 1, failed 2 |
| [bob-cli-sd.5.1.3](../agents/bbugyi200.athena.bob-cli-sd.5.1.3/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.5.1.4](bbugyi200.athena.bob-cli-sd.5.1.4.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.5.1.land](bbugyi200.athena.bob-cli-sd.5.1.land.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.6](bbugyi200.athena.bob-cli-sd.6.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.6.1.1](bbugyi200.athena.bob-cli-sd.6.1.1.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.6.1.2](bbugyi200.athena.bob-cli-sd.6.1.2.md) (session · 7) | bob-cli-sd hood | completed 5, failed 2 |
| [bob-cli-sd.6.1.land](bbugyi200.athena.bob-cli-sd.6.1.land.md) (session · 5) | bob-cli-sd hood | completed 4, failed 1 |
| [bob-cli-sd.7](bbugyi200.athena.bob-cli-sd.7.md) (session · 5) | bob-cli-sd hood | completed 5 |
| [bob-cli-sd.8](../agents/bbugyi200.athena.bob-cli-sd.8/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9](bbugyi200.athena.bob-cli-sd.9.md) (session · 3) | bob-cli-sd hood | active 1, completed 2 |
| [bob-cli-sd.9.1.1](../agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.2](../agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.3](bbugyi200.athena.bob-cli-sd.9.1.3.md) (session · 13) | bob-cli-sd hood | completed 8, failed 5 |
| [bob-cli-sd.9.1.4](../agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md) | bob-cli-sd hood | completed |
| [bob-cli-sd.9.1.land](bbugyi200.athena.bob-cli-sd.9.1.land.md) (session · 3) | bob-cli-sd hood | completed 3 |
| [bob-cli-sd.land](bbugyi200.athena.bob-cli-sd.land.md) (session · 3) | bob-cli-sd hood | active 2, completed 1 |
