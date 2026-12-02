# Session: bob-cli-t2.12

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-t2](../users/bbugyi200/machines/athena/hoods/bob-cli-t2/README.md) / bob-cli-t2.12

Owner: `bbugyi200.athena` · Hood: `bob-cli-t2` · Members: 7 · Bead: [bob-cli-t2.12](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t2/bob-cli-t2.12.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-t2.12--mon [failed]"]
  n1["bob-cli-t2.12--plan [completed]"]
  n0 --> n1
  n2["bob-cli-t2.12--mon-1 [failed]"]
  n0 --> n2
  n3["bob-cli-t2.12--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-t2.12--2 [completed]"]
  n0 --> n4
  n5["bob-cli-t2.12--1 [completed]"]
  n0 --> n5
  n6["bob-cli-t2.12--3 [active]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-t2.12--mon | failed | gpt-6-luna / codex | 2026-12-02T23:25:20.970670+00:00 → 2026-12-02T23:28:12.733015+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-t2.12--plan | completed | gpt-6-luna / codex | 2026-12-02T22:51:49.499724+00:00 → 2026-12-02T23:27:14.170892+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.12--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--plan/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-t2.12--mon-1 | failed | gpt-6-luna / codex | 2026-12-02T23:35:18.813343+00:00 → 2026-12-02T23:39:20.612695+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--mon-1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-t2.12--mon-0 | failed | gpt-6-luna / codex | 2026-12-02T23:29:54.980853+00:00 → 2026-12-02T23:34:28.398127+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--mon-0/chat.md) |
| <a id="member-2"></a>2 | bob-cli-t2.12--2 | completed | gpt-6-luna / codex | 2026-12-02T23:34:28.027697+00:00 → 2026-12-02T23:36:20.351448+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.12--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--2/chat.md) |
| <a id="member-1"></a>1 | bob-cli-t2.12--1 | completed | gpt-6-luna / codex | 2026-12-02T23:28:12.272684+00:00 → 2026-12-02T23:32:33.032963+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.12--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.12--1/chat.md) |
| <a id="member-3"></a>3 | bob-cli-t2.12--3 | active | gpt-6-luna / codex | 2026-12-02T23:39:20.433301+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.12--3/prompt.md) | — |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-t2.1](../agents/bbugyi200.athena.bob-cli-t2.1/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.10](../agents/bbugyi200.athena.bob-cli-t2.10/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.11](bbugyi200.athena.bob-cli-t2.11.md) (session · 7) | bob-cli-t2 hood | completed 4, failed 3 |
| [bob-cli-t2.11](../agents/bbugyi200.athena.bob-cli-t2.11/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.13](../agents/bbugyi200.athena.bob-cli-t2.13/README.md) | bob-cli-t2 hood | waiting |
| [bob-cli-t2.2](../agents/bbugyi200.athena.bob-cli-t2.2/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.3](../agents/bbugyi200.athena.bob-cli-t2.3/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.4](bbugyi200.athena.bob-cli-t2.4.md) (session · 3) | bob-cli-t2 hood | completed 3 |
| [bob-cli-t2.5](../agents/bbugyi200.athena.bob-cli-t2.5/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.6](../agents/bbugyi200.athena.bob-cli-t2.6/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.7](../agents/bbugyi200.athena.bob-cli-t2.7/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.8](../agents/bbugyi200.athena.bob-cli-t2.8/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.9](../agents/bbugyi200.athena.bob-cli-t2.9/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.land](../agents/bbugyi200.athena.bob-cli-t2.land/README.md) | bob-cli-t2 hood | waiting |
