# Session: 1i0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [1i0](../users/bbugyi200/machines/athena/hoods/1i0/README.md) / 1i0

Owner: `bbugyi200.athena` · Hood: `1i0` · Members: 4

## Lineage

```mermaid
flowchart TD
  n0["1i0--plan [completed]"]
  n1["1i0--mon [active]"]
  n0 --> n1
  n2["1i0--code [active]"]
  n0 --> n2
  n3["1i0--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | 1i0--plan | completed | opus / claude | 2026-11-29T16:10:29.019668+00:00 → 2026-11-29T16:20:26.214636+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.1i0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.1i0--plan/chat.md) |
| <a id="member-mon"></a>mon | 1i0--mon | active | gpt-6-luna / codex | 2026-11-29T17:21:33.657016+00:00 | 0 | — | — |
| <a id="member-code"></a>code | 1i0--code | active | gpt-6-luna / codex | 2026-11-29T16:22:47.119311+00:00 | [1](../agents/bbugyi200.athena.1i0--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.1i0--code/prompt.md) | — |
| <a id="member-gate"></a>gate | 1i0--gate | completed | opus / claude | 2026-11-29T16:21:40.054084+00:00 → 2026-11-29T16:22:23.653145+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.1i0--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`5614bc7`](https://github.com/bobs-org/bob-cli/commit/5614bc7e3e5f84eff38ad6f3df5d895bb19e363a) | docs(glossary): document cabinet keymaps | 2026-11-29 12:22:50 EST |
