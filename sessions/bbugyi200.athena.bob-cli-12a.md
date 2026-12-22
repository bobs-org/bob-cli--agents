# Session: bob-cli-12a

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-12a](../users/bbugyi200/machines/athena/hoods/bob-cli-12a/README.md) / bob-cli-12a

Owner: `bbugyi200.athena` · Hood: `bob-cli-12a` · Members: 5 · Bead: [bob-cli-12a](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12a/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-12a--gate [completed]"]
  n1["bob-cli-12a--plan [completed]"]
  n0 --> n1
  n2["bob-cli-12a--review [completed]"]
  n0 --> n2
  n3["bob-cli-12a--code [completed]"]
  n0 --> n3
  n4["bob-cli-12a--mon [active]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-12a--gate | completed | gpt-6.3-astra / codex | 2026-12-22T03:20:39.514771+00:00 → 2026-12-22T03:22:55.637188+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12a--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-12a--plan | completed | opus / claude | 2026-12-22T03:00:43.326106+00:00 → 2026-12-22T03:19:02.412692+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-12a--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12a--plan/chat.md) |
| <a id="member-review"></a>review | bob-cli-12a--review | completed | gpt-6.3-astra / codex | 2026-12-22T03:11:00.878849+00:00 → 2026-12-22T03:19:02.412692+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-12a--review/chat.md) |
| <a id="member-code"></a>code | bob-cli-12a--code | completed | opus / claude | 2026-12-22T03:28:55.276868+00:00 → 2026-12-22T04:23:50.793085+00:00 | [1](../agents/bbugyi200.athena.bob-cli-12a--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-12a--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-12a--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-12a--mon | active | opus / claude | 2026-12-22T04:22:39.798691+00:00 | 0 | — | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`7195231`](https://github.com/bobs-org/bob-cli/commit/7195231df05a7171b3b90e52537e526ac7ec73a3) | feat(install): download CI-built bob on Apple silicon Macs | 2026-12-21 23:23:20 EST |
