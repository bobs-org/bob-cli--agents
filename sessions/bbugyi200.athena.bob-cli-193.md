# Session: bob-cli-193

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-193](../users/bbugyi200/machines/athena/hoods/bob-cli-193/README.md) / bob-cli-193

Owner: `bbugyi200.athena` · Hood: `bob-cli-193` · Members: 6 · Bead: [bob-cli-193](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-193/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-193--review [completed]"]
  n1["bob-cli-193--mon [failed]"]
  n0 --> n1
  n2["bob-cli-193--plan [completed]"]
  n0 --> n2
  n3["bob-cli-193--code [completed]"]
  n0 --> n3
  n4["bob-cli-193--gate [completed]"]
  n0 --> n4
  n5["bob-cli-193--1 [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-193--review | completed | gpt-6.3-astra / codex | 2026-12-28T02:36:46.479392+00:00 → 2026-12-28T02:41:27.628841+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-193--review/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-193--mon | failed | gpt-6.3-astra / codex | 2026-12-28T03:03:29.437544+00:00 → 2026-12-28T03:15:33.138640+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-193--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-193--plan | completed | opus / claude | 2026-12-28T02:20:50.786551+00:00 → 2026-12-28T02:41:27.628841+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-193--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-193--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-193--code | completed | gpt-6.3-astra / codex | 2026-12-28T02:56:12.932092+00:00 → 2026-12-28T03:04:09.450451+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-193--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-193--code/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-193--gate | completed | gpt-6.3-astra / codex | 2026-12-28T02:41:20.297802+00:00 → 2026-12-28T02:48:47.439564+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-193--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-193--1 | completed | gpt-6.3-astra / codex | 2026-12-28T03:18:52.654593+00:00 → 2026-12-28T03:26:58.966979+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-193--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-193--1/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `artifacts` | \[{kind: file, label: bob-cli-193 npm test excerpts for template watcher and #agent fallback, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261227221432/npm-failures-90c05f69a356.txt… |
| review | `grill_notes` | \[Added a Live Preview A then Backspace check without a block ID to catch the exact date damage shown in the video., Clarified that the label changes after midnight and asked the test to find the requ… |

#### artifacts

**Role:** `1`

```yaml
- kind: file
  label: bob-cli-193 npm test excerpts for template watcher and #agent fallback
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261227221432/npm-failures-90c05f69a356.txt
  ref: file:explicit:7f3cb74bf9b96063580f80f9
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/sase/repos/linked/bob-plugins/tmp/bob-cli-193.kCVuc9/npm-failures.txt
```

#### grill_notes

**Role:** `review`

```yaml
- Added a Live Preview A then Backspace check without a block ID to catch the exact date damage shown in the video.
- Clarified that the label changes after midnight and asked the test to find the requirement’s date mark so a missing mark cannot pass.
- Added a hand-ticked [x] row to test the promised behavior and cited decisions:task-block-anatomy for the plain checklist cases.
- Separated screenshots by row and reports by platform so later checks cannot overwrite earlier evidence.
- Attributed the scratch results to the planner so they do not imply the new review cases already passed.
```

Values are truncated for display; see each member's agent meta.json for the full values.
