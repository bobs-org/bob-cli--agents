# Session: bob-cli-13o.2

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-13o](../users/bbugyi200/machines/athena/hoods/bob-cli-13o/README.md) / bob-cli-13o.2

Owner: `bbugyi200.athena` · Hood: `bob-cli-13o` · Members: 5 · Bead: [bob-cli-13o.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13o/bob-cli-13o.2.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-13o.2--plan [completed]"]
  n1["bob-cli-13o.2--1 [completed]"]
  n0 --> n1
  n2["bob-cli-13o.2--mon-0 [completed]"]
  n0 --> n2
  n3["bob-cli-13o.2--mon [failed]"]
  n0 --> n3
  n4["bob-cli-13o.2--2 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-13o.2--plan | completed | opus / claude | 2026-12-22T21:10:35.133273+00:00 → 2026-12-22T21:30:26.769747+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-13o.2--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-13o.2--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-13o.2--1 | completed | opus / claude | 2026-12-22T21:33:55.620121+00:00 → 2026-12-22T21:40:41.463914+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-13o.2--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-13o.2--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-13o.2--mon-0 | completed | opus / claude | 2026-12-22T21:39:19.259968+00:00 → 2026-12-22T21:43:45.764239+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-13o.2--mon-0/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-13o.2--mon | failed | opus / claude | 2026-12-22T21:29:12.179700+00:00 → 2026-12-22T21:33:55.835779+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-13o.2--mon/chat.md) |
| <a id="member-2"></a>2 | bob-cli-13o.2--2 | completed | opus / claude | 2026-12-22T21:43:48.538189+00:00 → 2026-12-22T21:46:10.019230+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-13o.2--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-13o.2--2/chat.md) |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-13o.1](bbugyi200.athena.bob-cli-13o.1.md) (session · 3) | bob-cli-13o hood | completed 3 |
| [bob-cli-13o.3](../agents/bbugyi200.athena.bob-cli-13o.3/README.md) | bob-cli-13o hood | completed |
| [bob-cli-13o.4](bbugyi200.athena.bob-cli-13o.4.md) (session · 9) | bob-cli-13o hood | completed 6, failed 3 |
| [bob-cli-13o.5](bbugyi200.athena.bob-cli-13o.5.md) (session · 7) | bob-cli-13o hood | completed 7 |
| [bob-cli-13o.6](bbugyi200.athena.bob-cli-13o.6.md) (session · 7) | bob-cli-13o hood | completed 7 |
| [bob-cli-13o.6](../agents/bbugyi200.athena.bob-cli-13o.6/README.md) | bob-cli-13o hood | waiting |
| [bob-cli-13o.land](bbugyi200.athena.bob-cli-13o.land.md) (session · 7) | bob-cli-13o hood | active 2, completed 5 |
