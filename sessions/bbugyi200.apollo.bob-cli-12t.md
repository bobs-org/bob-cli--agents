# Session: bob-cli-12t

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-12t](../users/bbugyi200/machines/apollo/hoods/bob-cli-12t/README.md) / bob-cli-12t

Owner: `bbugyi200.apollo` · Hood: `bob-cli-12t` · Members: 4 · Bead: [bob-cli-12t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12t/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-12t--code [completed]"]
  n1["bob-cli-12t--review [completed]"]
  n0 --> n1
  n2["bob-cli-12t--gate [completed]"]
  n0 --> n2
  n3["bob-cli-12t--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-12t--code | completed | opus / claude | 2026-12-22T13:38:00.424358+00:00 → 2026-12-22T15:14:52.504690+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-12t--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-12t--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-12t--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-12t--review | completed | gpt-6.3-astra / codex | 2026-12-22T13:26:04.267456+00:00 → 2026-12-22T13:33:20.402685+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-12t--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-12t--gate | completed | gpt-6.3-astra / codex | 2026-12-22T13:36:28.401343+00:00 → 2026-12-22T13:37:25.521087+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-12t--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-12t--plan | completed | opus / claude | 2026-12-22T13:12:50.019267+00:00 → 2026-12-22T13:33:20.402685+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-12t--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-12t--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`5d63499`](https://github.com/bobs-org/bob-cli/commit/5d634999a4b41312b9f454651d82b153ee85f3fe) | fix(bank): put new flag tasks below the Tasks status row | 2026-12-22 10:13:15 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| code | `artifacts` | \[{kind: image, label: Category Card after Alt+F, Enter: flagged chip and Undo (scratch vault), path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261222083725/bank-flag-after-enter-3066c… |

#### artifacts

**Role:** `code`

```yaml
- kind: image
  label: Category Card after Alt+F, Enter: flagged chip and Undo (scratch vault)
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261222083725/bank-flag-after-enter-3066c13e10bd.png
  ref: file:explicit:2e17901fe279701d954f6190
  source_path: /tmp/bob12t-shots/bank-flag-after-enter.png
- kind: file
  label: Live bank UI e2e report with the flag steps (scratch vault)
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261222083725/bank-flag-e2e-report-9c5c80babcab.json
  ref: file:explicit:8c0c03778ca2d01599233674
  source_path: /tmp/bob12t-shots/bank-flag-e2e-report.json
```

Values are truncated for display; see each member's agent meta.json for the full values.
