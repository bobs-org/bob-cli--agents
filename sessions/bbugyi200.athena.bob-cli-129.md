# Session: bob-cli-129

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-129](../users/bbugyi200/machines/athena/hoods/bob-cli-129/README.md) / bob-cli-129

Owner: `bbugyi200.athena` · Hood: `bob-cli-129` · Members: 3 · Bead: [bob-cli-129](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-129/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-129--gate [completed]"]
  n1["bob-cli-129--plan [completed]"]
  n0 --> n1
  n2["bob-cli-129--mon [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-129--gate | completed | gpt-6.3-astra / codex | 2026-12-22T02:57:08.820874+00:00 → 2026-12-22T02:58:30.658474+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-129--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-129--plan | completed | gpt-6.3-astra / codex | 2026-12-22T02:43:50.518276+00:00 → 2026-12-22T02:57:17.155637+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-129--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-129--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-129--mon | completed | gpt-6.3-astra / codex | 2026-12-22T02:58:21.990880+00:00 → 2026-12-22T03:02:09.637162+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-129--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: markdown, label: Review attention described as commitments-only in the freshness contract at line 644, found during bob-cli-129, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/… |

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: Review attention described as commitments-only in the freshness contract at line 644, found during bob-cli-129
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261221211204/freshness-377718d28865.md
  ref: file:explicit:43ea28382d9b4ecc9afe3aa1
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/docs/freshness.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-129.1.1](../agents/bbugyi200.athena.bob-cli-129.1.1/README.md) | descendant | completed |
| [bob-cli-129.1.2](../agents/bbugyi200.athena.bob-cli-129.1.2/README.md) | descendant | completed |
| [bob-cli-129.1.3](bbugyi200.athena.bob-cli-129.1.3.md) (session · 15) | descendant | completed 10, failed 5 |
| [bob-cli-129.1.4](../agents/bbugyi200.athena.bob-cli-129.1.4/README.md) | descendant | completed |
| [bob-cli-129.1.land](bbugyi200.athena.bob-cli-129.1.land.md) (session · 12) | descendant | completed 9, dismissed 1, failed 2 |
