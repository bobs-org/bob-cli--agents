# Session: h3

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [h3](../users/bbugyi200/machines/apollo/hoods/h3/README.md) / h3

Owner: `bbugyi200.apollo` · Hood: `h3` · Members: 9

## Lineage

```mermaid
flowchart TD
  n0["h3--3 [completed]"]
  n1["h3--1 [completed]"]
  n0 --> n1
  n2["h3--mon-0 [failed]"]
  n0 --> n2
  n3["h3--gate [completed]"]
  n0 --> n3
  n4["h3--plan [completed]"]
  n0 --> n4
  n5["h3--2 [completed]"]
  n0 --> n5
  n6["h3--mon [failed]"]
  n0 --> n6
  n7["h3--mon-1 [completed]"]
  n0 --> n7
  n8["h3--code [completed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-3"></a>3 | h3--3 | completed | grok-4.6 / grok | 2026-12-02T14:22:34.380010+00:00 → 2026-12-02T14:25:48.141083+00:00 | [1](../agents/bbugyi200.apollo.h3--3/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.h3--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.h3--3/chat.md) |
| <a id="member-1"></a>1 | h3--1 | completed | grok-4.6 / grok | 2026-12-02T13:18:26.155411+00:00 → 2026-12-02T13:30:57.276335+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h3--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.h3--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | h3--mon-0 | failed | grok-4.6 / grok | 2026-12-02T13:29:18.931023+00:00 → 2026-12-02T13:45:09.577837+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h3--mon-0/chat.md) |
| <a id="member-gate"></a>gate | h3--gate | completed | opus / claude | 2026-12-02T12:34:12.932734+00:00 → 2026-12-02T12:35:18.203430+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h3--gate/chat.md) |
| <a id="member-plan"></a>plan | h3--plan | completed | opus / claude | 2026-12-02T12:19:58.281972+00:00 → 2026-12-02T12:27:29.133291+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h3--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.h3--plan/chat.md) |
| <a id="member-2"></a>2 | h3--2 | completed | grok-4.6 / grok | 2026-12-02T13:45:08.755375+00:00 → 2026-12-02T14:08:29.600607+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h3--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.h3--2/chat.md) |
| <a id="member-mon"></a>mon | h3--mon | failed | grok-4.6 / grok | 2026-12-02T13:09:23.728252+00:00 → 2026-12-02T13:18:26.352710+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h3--mon/chat.md) |
| <a id="member-mon-1"></a>mon-1 | h3--mon-1 | completed | grok-4.6 / grok | 2026-12-02T14:06:41.357740+00:00 → 2026-12-02T14:22:34.875291+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h3--mon-1/chat.md) |
| <a id="member-code"></a>code | h3--code | completed | grok-4.6 / grok | 2026-12-02T12:35:52.581087+00:00 → 2026-12-02T13:11:17.739957+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h3--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.h3--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`54a01d9`](https://github.com/bobs-org/bob-cli/commit/54a01d9b0ba58f39e0f0e7ef78598580df8ce073) | fix(tasks): stale pending reconcile at next\_boundary | 2026-12-02 09:25:31 EST |
