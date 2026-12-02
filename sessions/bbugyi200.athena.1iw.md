# Session: 1iw

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1iw](../users/bbugyi200/machines/athena/hoods/1iw/README.md) / 1iw

Owner: `bbugyi200.athena` · Hood: `1iw` · Members: 5

## Lineage

```mermaid
flowchart TD
  n0["1iw--1 [active]"]
  n1["1iw--gate [completed]"]
  n0 --> n1
  n2["1iw--plan [completed]"]
  n0 --> n2
  n3["1iw--mon [failed]"]
  n0 --> n3
  n4["1iw--code [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | 1iw--1 | active | gpt-6-luna / codex | 2026-12-02T12:16:06.772709+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1iw--1/prompt.md) | — |
| <a id="member-gate"></a>gate | 1iw--gate | completed | opus / claude | 2026-12-02T11:32:19.726176+00:00 → 2026-12-02T11:33:21.434127+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1iw--gate/chat.md) |
| <a id="member-plan"></a>plan | 1iw--plan | completed | opus / claude | 2026-12-02T11:18:01.773129+00:00 → 2026-12-02T11:31:26.463578+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1iw--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1iw--plan/chat.md) |
| <a id="member-mon"></a>mon | 1iw--mon | failed | gpt-6-luna / codex | 2026-12-02T12:12:57.746525+00:00 → 2026-12-02T12:16:07.243729+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1iw--mon/chat.md) |
| <a id="member-code"></a>code | 1iw--code | completed | gpt-6-luna / codex | 2026-12-02T11:33:47.579203+00:00 → 2026-12-02T12:14:50.792854+00:00 | [1](../agents/bbugyi200.athena.1iw--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.1iw--code/prompt.md) | [Chat](../agents/bbugyi200.athena.1iw--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`3acab48`](https://github.com/bobs-org/bob-cli/commit/3acab4852dde5c79362981ae0155e64c85c8d087) | feat(capture): expand unique type prefixes with configured leads | 2026-12-02 07:14:28 EST |
