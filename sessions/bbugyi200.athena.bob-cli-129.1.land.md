# Session: bob-cli-129.1.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-129](../users/bbugyi200/machines/athena/hoods/bob-cli-129/README.md) / bob-cli-129.1.land

Owner: `bbugyi200.athena` · Hood: `bob-cli-129` · Members: 3 · Bead: [bob-cli-129.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-129/bob-cli-129.1.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-129.1.land--gate [completed]"]
  n1["bob-cli-129.1.land--code [active]"]
  n0 --> n1
  n2["bob-cli-129.1.land--plan [active]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-129.1.land--gate | completed | gpt-6.3-astra / codex | 2026-12-22T12:59:07.555947+00:00 → 2026-12-22T12:59:16.943843+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-129.1.land--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-129.1.land--code | active | opus / claude | 2026-12-22T13:00:01.042460+00:00 | 0 | — | — |
| <a id="member-plan"></a>plan | bob-cli-129.1.land--plan | active | gpt-6.3-astra / codex | 2026-12-22T12:46:59.299407+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-129.1.land--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-129.1.land--plan/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: file, label: Unmodified T5 reproducer for the Obsidian TODAY list-item fence overcount (bob-cli-129.1.2 #2), path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261221220051/today… |

#### artifacts

**Role:** `plan`

```yaml
- kind: file
  label: Unmodified T5 reproducer for the Obsidian TODAY list-item fence overcount (bob-cli-129.1.2 #2)
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261221220051/today-attention-ebe8f8d10d51.json
  ref: file:explicit:84c0dee63482fb1458e9b76a
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/tests/fixtures/walks/today-attention.json
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-129](bbugyi200.athena.bob-cli-129.md) (session · 3) | ancestor | completed 3 |
| [bob-cli-129.1.1](../agents/bbugyi200.athena.bob-cli-129.1.1/README.md) | bob-cli-129.1 hood | completed |
| [bob-cli-129.1.2](../agents/bbugyi200.athena.bob-cli-129.1.2/README.md) | bob-cli-129.1 hood | completed |
| [bob-cli-129.1.3](bbugyi200.athena.bob-cli-129.1.3.md) (session · 15) | bob-cli-129.1 hood | completed 10, failed 5 |
| [bob-cli-129.1.4](../agents/bbugyi200.athena.bob-cli-129.1.4/README.md) | bob-cli-129.1 hood | completed |
| [bob-cli-129.](../users/bbugyi200/machines/athena/hoods/bob-cli-129/README.md) | ancestor hood | — |
