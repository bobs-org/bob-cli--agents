# Session: bob-cli-12c.1.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-12c](../users/bbugyi200/machines/athena/hoods/bob-cli-12c/README.md) / bob-cli-12c.1.land

Owner: `bbugyi200.athena` · Hood: `bob-cli-12c` · Members: 3 · Bead: [bob-cli-12c.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12c/bob-cli-12c.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-12c.1.land--plan [completed]"]
  n1["bob-cli-12c.1.land--gate [completed]"]
  n0 --> n1
  n2["bob-cli-12c.1.land--code [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-12c.1.land--plan | completed | gpt-6.3-astra / codex | 2026-12-24T01:24:36.867521+00:00 → 2026-12-24T02:32:47.541227+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12c.1.land--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.land--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-12c.1.land--gate | completed | gpt-6.3-astra / codex | 2026-12-24T01:45:26.679239+00:00 → 2026-12-24T01:45:36.221677+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.land--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-12c.1.land--code | completed | opus / claude | 2026-12-24T01:46:38.882839+00:00 → 2026-12-24T02:32:47.541227+00:00 | [1](../agents/bbugyi200.athena.bob-cli-12c.1.land--code/README.md#commits) | — | [Chat](../agents/bbugyi200.athena.bob-cli-12c.1.land--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`5148ca1`](https://github.com/bobs-org/bob-cli/commit/5148ca1cc9a7ed0b40c2b6e186c2fc84e6dbe2e0) | fix(capture): keep single-slash words as text in record notes | 2026-12-23 21:31:08 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-12c](bbugyi200.athena.bob-cli-12c.md) (session · 3) | ancestor | completed 3 |
| [bob-cli-12c.1.1](../agents/bbugyi200.athena.bob-cli-12c.1.1/README.md) | bob-cli-12c.1 hood | completed |
| [bob-cli-12c.1.2](bbugyi200.athena.bob-cli-12c.1.2.md) (session · 27) | bob-cli-12c.1 hood | completed 20, failed 7 |
| [bob-cli-12c.1.3](bbugyi200.athena.bob-cli-12c.1.3.md) (session · 11) | bob-cli-12c.1 hood | completed 8, failed 2, stopped 1 |
| [bob-cli-12c.](../users/bbugyi200/machines/athena/hoods/bob-cli-12c/README.md) | ancestor hood | — |
