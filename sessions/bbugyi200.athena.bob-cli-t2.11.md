# Session: bob-cli-t2.11

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-t2](../users/bbugyi200/machines/athena/hoods/bob-cli-t2/README.md) / bob-cli-t2.11

Owner: `bbugyi200.athena` · Hood: `bob-cli-t2` · Members: 7 · Bead: [bob-cli-t2.11](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t2/bob-cli-t2.11.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-t2.11--mon [failed]"]
  n1["bob-cli-t2.11--3 [completed]"]
  n0 --> n1
  n2["bob-cli-t2.11--mon-1 [failed]"]
  n0 --> n2
  n3["bob-cli-t2.11--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-t2.11--1 [completed]"]
  n0 --> n4
  n5["bob-cli-t2.11--plan [completed]"]
  n0 --> n5
  n6["bob-cli-t2.11--2 [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-t2.11--mon | failed | gpt-6-luna / codex | 2026-12-02T20:45:16.832640+00:00 → 2026-12-02T20:47:26.107763+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--mon/chat.md) |
| <a id="member-3"></a>3 | bob-cli-t2.11--3 | completed | gpt-6-luna / codex | 2026-12-02T21:44:28.163237+00:00 → 2026-12-02T21:48:56.617710+00:00 | [1](../agents/bbugyi200.athena.bob-cli-t2.11--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.11--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--3/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-t2.11--mon-1 | failed | gpt-6-luna / codex | 2026-12-02T21:19:24.198552+00:00 → 2026-12-02T21:44:28.236948+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--mon-1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-t2.11--mon-0 | failed | gpt-6-luna / codex | 2026-12-02T20:51:03.130334+00:00 → 2026-12-02T21:15:35.310422+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--mon-0/chat.md) |
| <a id="member-1"></a>1 | bob-cli-t2.11--1 | completed | gpt-6-luna / codex | 2026-12-02T20:47:25.782493+00:00 → 2026-12-02T20:51:47.857528+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.11--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-t2.11--plan | completed | gpt-6-luna / codex | 2026-12-02T20:16:54.081378+00:00 → 2026-12-02T20:46:00.828859+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.11--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-t2.11--2 | completed | gpt-6-luna / codex | 2026-12-02T21:15:34.800331+00:00 → 2026-12-02T21:19:59.910647+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t2.11--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t2.11--2/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`855d084`](https://github.com/bobs-org/bob-cli/commit/855d084f480450b6d5d62bde47b1ace7f5eeead9) | feat(native): add shared vault cache module | 2026-12-02 16:48:22 EST |

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-t2.1](../agents/bbugyi200.athena.bob-cli-t2.1/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.10](../agents/bbugyi200.athena.bob-cli-t2.10/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.12](bbugyi200.athena.bob-cli-t2.12.md) (session · 19) | bob-cli-t2 hood | completed 14, failed 5 |
| [bob-cli-t2.13](../agents/bbugyi200.athena.bob-cli-t2.13/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.2](../agents/bbugyi200.athena.bob-cli-t2.2/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.3](../agents/bbugyi200.athena.bob-cli-t2.3/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.4](bbugyi200.athena.bob-cli-t2.4.md) (session · 3) | bob-cli-t2 hood | completed 3 |
| [bob-cli-t2.5](../agents/bbugyi200.athena.bob-cli-t2.5/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.6](../agents/bbugyi200.athena.bob-cli-t2.6/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.7](../agents/bbugyi200.athena.bob-cli-t2.7/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.8](../agents/bbugyi200.athena.bob-cli-t2.8/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.9](../agents/bbugyi200.athena.bob-cli-t2.9/README.md) | bob-cli-t2 hood | completed |
| [bob-cli-t2.land](bbugyi200.athena.bob-cli-t2.land.md) (session · 3) | bob-cli-t2 hood | completed 3 |
| [bob-cli-t2.land](../agents/bbugyi200.athena.bob-cli-t2.land/README.md) | bob-cli-t2 hood | completed |
