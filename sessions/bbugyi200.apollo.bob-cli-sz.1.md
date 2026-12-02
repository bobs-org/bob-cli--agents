# Session: bob-cli-sz.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-sz](../users/bbugyi200/machines/apollo/hoods/bob-cli-sz/README.md) / bob-cli-sz.1

Owner: `bbugyi200.apollo` · Hood: `bob-cli-sz` · Members: 4 · Bead: [bob-cli-sz.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sz/bob-cli-sz.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-sz.1--plan [completed]"]
  n1["bob-cli-sz.1--mon [completed]"]
  n0 --> n1
  n2["bob-cli-sz.1--1 [completed]"]
  n0 --> n2
  n3["bob-cli-sz.1--mon-0 [active]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-sz.1--plan | completed | gpt-6-luna / codex | 2026-12-02T12:36:41.732708+00:00 → 2026-12-02T13:30:27.850907+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-sz.1--plan/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-sz.1--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sz.1--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-sz.1--mon | completed | gpt-6-luna / codex | 2026-12-02T13:28:34.085223+00:00 → 2026-12-02T13:37:14.532058+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-sz.1--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-sz.1--1 | completed | gpt-6-luna / codex | 2026-12-02T13:37:23.341542+00:00 → 2026-12-02T14:31:37.243283+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-sz.1--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-sz.1--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-sz.1--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-sz.1--mon-0 | active | gpt-6-luna / codex | 2026-12-02T14:28:29.290073+00:00 | 0 | — | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| plan | bob-cli | [`a5d1823`](https://github.com/bobs-org/bob-cli/commit/a5d1823bba564352f33ca4586ebe328fd2011e07) | feat(capture)!: move Go To to backslash sigils | 2026-12-02 08:29:53 EST |
| 1 | bob-cli | [`c4ae66b`](https://github.com/bobs-org/bob-cli/commit/c4ae66b4ccc72e1de3ddcb6767e18731aa652e51) | feat(capture): adopt backslash Go To syntax | 2026-12-02 09:30:46 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-sz.2](../agents/bbugyi200.apollo.bob-cli-sz.2/README.md) | bob-cli-sz hood | waiting |
| [bob-cli-sz.land](../agents/bbugyi200.apollo.bob-cli-sz.land/README.md) | bob-cli-sz hood | waiting |
