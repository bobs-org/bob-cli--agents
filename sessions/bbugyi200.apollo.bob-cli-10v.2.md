# Session: bob-cli-10v.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-10v](../users/bbugyi200/machines/apollo/hoods/bob-cli-10v/README.md) / bob-cli-10v.2

Owner: `bbugyi200.apollo` · Hood: `bob-cli-10v` · Members: 6 · Bead: [bob-cli-10v.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10v/bob-cli-10v.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-10v.2--2 [completed]"]
  n1["bob-cli-10v.2--plan [completed]"]
  n0 --> n1
  n2["bob-cli-10v.2--mon-0 [failed]"]
  n0 --> n2
  n3["bob-cli-10v.2--1 [completed]"]
  n0 --> n3
  n4["bob-cli-10v.2--mon-1 [active]"]
  n0 --> n4
  n5["bob-cli-10v.2--mon [failed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-2"></a>2 | bob-cli-10v.2--2 | completed | gpt-6-luna / codex | 2026-12-19T00:50:54.948233+00:00 → 2026-12-19T00:58:56.435176+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10v.2--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10v.2--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10v.2--2/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-10v.2--plan | completed | gpt-6-luna / codex | 2026-12-18T23:39:37.875511+00:00 → 2026-12-19T00:18:03.865404+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10v.2--plan/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10v.2--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10v.2--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-10v.2--mon-0 | failed | gpt-6-luna / codex | 2026-12-19T00:26:49.311445+00:00 → 2026-12-19T00:50:44.012727+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10v.2--mon-0/chat.md) |
| <a id="member-1"></a>1 | bob-cli-10v.2--1 | completed | gpt-6-luna / codex | 2026-12-19T00:24:06.347962+00:00 → 2026-12-19T00:28:23.800246+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-10v.2--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-10v.2--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-10v.2--1/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-10v.2--mon-1 | active | gpt-6-luna / codex | 2026-12-19T00:56:57.538292+00:00 | 0 | — | — |
| <a id="member-mon"></a>mon | bob-cli-10v.2--mon | failed | gpt-6-luna / codex | 2026-12-19T00:16:10.999993+00:00 → 2026-12-19T00:24:06.671696+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-10v.2--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| plan | bob-cli | [`1e6abe9`](https://github.com/bobs-org/bob-cli/commit/1e6abe9120242a958ba87bc576529f91b4cdca69) | feat(records): wire choice rules through capture and album updates | 2026-12-18 19:17:14 EST |
| 1 | bob-cli | [`7ad6be7`](https://github.com/bobs-org/bob-cli/commit/7ad6be7d2d3550ad41b2c003a0e779dd2fab87b8) | fix(albums): remove duplicate rule inverse field | 2026-12-18 19:27:40 EST |
| 2 | bob-cli | [`771b861`](https://github.com/bobs-org/bob-cli/commit/771b86107705c82cac685d662cca71d815f13493) | fix(albums): restore choice rule unset parsing | 2026-12-18 19:57:56 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-10v.1](../agents/bbugyi200.apollo.bob-cli-10v.1/README.md) | bob-cli-10v hood | completed |
| [bob-cli-10v.3](../agents/bbugyi200.apollo.bob-cli-10v.3/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.4](../agents/bbugyi200.apollo.bob-cli-10v.4/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.5](../agents/bbugyi200.apollo.bob-cli-10v.5/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.6](../agents/bbugyi200.apollo.bob-cli-10v.6/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.7](../agents/bbugyi200.apollo.bob-cli-10v.7/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.8](../agents/bbugyi200.apollo.bob-cli-10v.8/README.md) | bob-cli-10v hood | waiting |
| [bob-cli-10v.land](../agents/bbugyi200.apollo.bob-cli-10v.land/README.md) | bob-cli-10v hood | waiting |
