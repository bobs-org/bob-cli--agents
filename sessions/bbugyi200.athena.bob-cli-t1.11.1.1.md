# Session: bob-cli-t1.11.1.1

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-t1](../users/bbugyi200/machines/athena/hoods/bob-cli-t1/README.md) / bob-cli-t1.11.1.1

Owner: `bbugyi200.athena` · Hood: `bob-cli-t1` · Members: 7 · Bead: [bob-cli-t1.11.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.11.1.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-t1.11.1.1--mon-0 [failed]"]
  n1["bob-cli-t1.11.1.1--plan [completed]"]
  n0 --> n1
  n2["bob-cli-t1.11.1.1--2 [completed]"]
  n0 --> n2
  n3["bob-cli-t1.11.1.1--mon-1 [failed]"]
  n0 --> n3
  n4["bob-cli-t1.11.1.1--1 [completed]"]
  n0 --> n4
  n5["bob-cli-t1.11.1.1--3 [completed]"]
  n0 --> n5
  n6["bob-cli-t1.11.1.1--mon [failed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-t1.11.1.1--mon-0 | failed | grok-4.6 / grok | 2026-12-02T20:02:43.473339+00:00 → 2026-12-02T20:10:43.246628+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-t1.11.1.1--plan | completed | grok-4.6 / grok | 2026-12-02T19:08:10.008044+00:00 → 2026-12-02T19:36:59.287016+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--plan/chat.md) |
| <a id="member-2"></a>2 | bob-cli-t1.11.1.1--2 | completed | grok-4.6 / grok | 2026-12-02T20:10:43.087516+00:00 → 2026-12-02T20:15:30.729634+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--2/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-t1.11.1.1--mon-1 | failed | grok-4.6 / grok | 2026-12-02T20:14:27.358351+00:00 → 2026-12-02T20:32:45.361277+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--mon-1/chat.md) |
| <a id="member-1"></a>1 | bob-cli-t1.11.1.1--1 | completed | grok-4.6 / grok | 2026-12-02T19:57:27.285282+00:00 → 2026-12-02T20:03:41.641712+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--1/chat.md) |
| <a id="member-3"></a>3 | bob-cli-t1.11.1.1--3 | completed | grok-4.6 / grok | 2026-12-02T20:32:45.283710+00:00 → 2026-12-02T20:36:57.621176+00:00 | [1](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--3/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-t1.11.1.1--mon | failed | grok-4.6 / grok | 2026-12-02T19:34:05.360894+00:00 → 2026-12-02T19:57:27.730638+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-t1.11.1.1--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`e85a726`](https://github.com/bobs-org/bob-cli/commit/e85a7268c7763e08eb69dd31bc83e5b731634f73) | docs(capture): register editor\_state observation and plainDraft cache guards | 2026-12-02 15:35:41 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{bead: bob-cli-t1.11.1.1, kind: markdown, label: editor\_state phase evidence, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261202140724/bob-cli-t1.11.1.1-evidence-f9a903bda5dc.md,… |

#### artifacts

**Role:** `plan`

```yaml
- bead: bob-cli-t1.11.1.1
  kind: markdown
  label: editor_state phase evidence
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261202140724/bob-cli-t1.11.1.1-evidence-f9a903bda5dc.md
  ref: file:explicit:731ec12cb0441e6eb1bec419
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-t1.11](bbugyi200.athena.bob-cli-t1.11.md) (session · 3) | ancestor | active 1, completed 2 |
| [bob-cli-t1.11.1.2](bbugyi200.athena.bob-cli-t1.11.1.2.md) (session · 3) | bob-cli-t1.11.1 hood | completed 3 |
| [bob-cli-t1.11.1.3](../agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md) | bob-cli-t1.11.1 hood | completed |
| [bob-cli-t1.11.1.4](bbugyi200.athena.bob-cli-t1.11.1.4.md) (session · 21) | bob-cli-t1.11.1 hood | completed 12, failed 9 |
| [bob-cli-t1.11.1.land](bbugyi200.athena.bob-cli-t1.11.1.land.md) (session · 13) | bob-cli-t1.11.1 hood | completed 9, failed 4 |
| [bob-cli-t1.1](../agents/bbugyi200.athena.bob-cli-t1.1/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.10](../agents/bbugyi200.athena.bob-cli-t1.10/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.12](bbugyi200.athena.bob-cli-t1.12.md) (session · 5) | bob-cli-t1 hood | completed 4, failed 1 |
| [bob-cli-t1.13](../agents/bbugyi200.athena.bob-cli-t1.13/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.14](../agents/bbugyi200.athena.bob-cli-t1.14/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.1](../agents/bbugyi200.athena.bob-cli-t1.15.1/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.2](bbugyi200.athena.bob-cli-t1.15.2.md) (session · 17) | bob-cli-t1 hood | completed 11, failed 6 |
| [bob-cli-t1.15.3](../agents/bbugyi200.athena.bob-cli-t1.15.3/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.15.land](bbugyi200.athena.bob-cli-t1.15.land.md) (session · 3) | bob-cli-t1 hood | active 2, completed 1 |
| [bob-cli-t1.2](../agents/bbugyi200.athena.bob-cli-t1.2/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.3](../agents/bbugyi200.athena.bob-cli-t1.3/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.4](../agents/bbugyi200.athena.bob-cli-t1.4/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.5](../agents/bbugyi200.athena.bob-cli-t1.5/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.6](bbugyi200.athena.bob-cli-t1.6.md) (session · 9) | bob-cli-t1 hood | completed 6, failed 3 |
| [bob-cli-t1.7](../agents/bbugyi200.athena.bob-cli-t1.7/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.8](../agents/bbugyi200.athena.bob-cli-t1.8/README.md) | bob-cli-t1 hood | completed |
| [bob-cli-t1.9](bbugyi200.athena.bob-cli-t1.9.md) (session · 9) | bob-cli-t1 hood | completed 6, failed 3 |
| [bob-cli-t1.land](bbugyi200.athena.bob-cli-t1.land.md) (session · 3) | bob-cli-t1 hood | active 1, completed 2 |
