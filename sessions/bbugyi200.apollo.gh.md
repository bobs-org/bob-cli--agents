# Session: gh

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [gh](../users/bbugyi200/machines/apollo/hoods/gh/README.md) / gh

Owner: `bbugyi200.apollo` · Hood: `gh` · Members: 8

## Lineage

```mermaid
flowchart TD
  n0["gh--code [completed]"]
  n1["gh--plan [completed]"]
  n0 --> n1
  n2["gh--mon-0 [failed]"]
  n0 --> n2
  n3["gh--2 [completed]"]
  n0 --> n3
  n4["gh--gate [completed]"]
  n0 --> n4
  n5["gh--mon [failed]"]
  n0 --> n5
  n6["gh--mon-1 [active]"]
  n0 --> n6
  n7["gh--1 [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | gh--code | completed | gpt-6-luna / codex | 2026-11-29T21:29:25.321607+00:00 → 2026-11-29T21:53:11.844577+00:00 | [1](../agents/bbugyi200.apollo.gh--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gh--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--code/chat.md) |
| <a id="member-plan"></a>plan | gh--plan | completed | opus / claude | 2026-11-29T21:06:39.732042+00:00 → 2026-11-29T21:21:27.021143+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gh--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--plan/chat.md) |
| <a id="member-mon-0"></a>mon-0 | gh--mon-0 | failed | gpt-6-luna / codex | 2026-11-29T22:27:01.730938+00:00 → 2026-11-29T22:44:17.149669+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gh--mon-0/chat.md) |
| <a id="member-2"></a>2 | gh--2 | completed | grok-4.6 / grok | 2026-11-29T22:44:16.826149+00:00 → 2026-11-29T22:50:27.541062+00:00 | [1](../agents/bbugyi200.apollo.gh--2/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.gh--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--2/chat.md) |
| <a id="member-gate"></a>gate | gh--gate | completed | opus / claude | 2026-11-29T21:23:00.719306+00:00 → 2026-11-29T21:26:37.906038+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gh--gate/chat.md) |
| <a id="member-mon"></a>mon | gh--mon | failed | gpt-6-luna / codex | 2026-11-29T21:51:44.057202+00:00 → 2026-11-29T22:10:43.938937+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.gh--mon/chat.md) |
| <a id="member-mon-1"></a>mon-1 | gh--mon-1 | active | grok-4.6 / grok | 2026-11-29T22:48:46.764576+00:00 | 0 | — | — |
| <a id="member-1"></a>1 | gh--1 | completed | gpt-6-luna / codex | 2026-11-29T22:18:43.399243+00:00 → 2026-11-29T22:28:02.800374+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.gh--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.gh--1/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`af3ba67`](https://github.com/bobs-org/bob-cli/commit/af3ba67a4ed88e2b09273e7f780b9c0804eb056a) | feat(tick): add settled task tidy step | 2026-11-29 16:52:44 EST |
| 2 | bob-cli | [`f8538fe`](https://github.com/bobs-org/bob-cli/commit/f8538fee273fb877885ca029de41f57d1209834c) | fix(tick): cover --settle completion and refresh tick snapshots | 2026-11-29 17:50:08 EST |
