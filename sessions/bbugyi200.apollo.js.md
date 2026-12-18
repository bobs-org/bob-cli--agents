# Session: js

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [js](../users/bbugyi200/machines/apollo/hoods/js/README.md) / js

Owner: `bbugyi200.apollo` · Hood: `js` · Members: 4

## Lineage

```mermaid
flowchart TD
  n0["js--plan [completed]"]
  n1["js--code [completed]"]
  n0 --> n1
  n2["js--gate [completed]"]
  n0 --> n2
  n3["js--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | js--plan | completed | gemini-4-neon-xhigh / agy | 2026-12-18T17:13:39.736355+00:00 → 2026-12-18T17:35:02.282198+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.js--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.js--plan/chat.md) |
| <a id="member-code"></a>code | js--code | completed | gpt-6-luna / codex | 2026-12-18T17:36:38.610936+00:00 → 2026-12-18T19:24:04.026780+00:00 | [1](../agents/bbugyi200.apollo.js--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.js--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.js--code/chat.md) |
| <a id="member-gate"></a>gate | js--gate | completed | gpt-6.3-astra / codex | 2026-12-18T17:35:15.180945+00:00 → 2026-12-18T17:36:06.372091+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.js--gate/chat.md) |
| <a id="member-review"></a>review | js--review | completed | gpt-6.3-astra / codex | 2026-12-18T17:25:59.559557+00:00 → 2026-12-18T17:35:02.282198+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.js--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`cc3a8b0`](https://github.com/bobs-org/bob-cli/commit/cc3a8b0799f5439b84f08d9c68739e85037b07cc) | fix(task-layout): canonicalize authored notes before drawers | 2026-12-18 14:23:35 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| code | `artifacts` | \[{kind: file, label: Repeated taskLinks plugin performance gate failures, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261218123606/bob-task-anatomy-plugin-perf-00ef9018d71d.log, r… |

#### artifacts

**Role:** `code`

```yaml
- kind: file
  label: Repeated taskLinks plugin performance gate failures
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261218123606/bob-task-anatomy-plugin-perf-00ef9018d71d.log
  ref: file:explicit:df5dd9e50dfff1b99b22bdc7
  source_path: /tmp/bob-task-anatomy-plugin-perf.log
```

Values are truncated for display; see each member's agent meta.json for the full values.
