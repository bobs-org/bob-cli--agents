# Session: bob-cli-1bc

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-1bc](../users/bbugyi200/machines/athena/hoods/bob-cli-1bc/README.md) / bob-cli-1bc

Owner: `bbugyi200.athena` · Hood: `bob-cli-1bc` · Members: 4 · Bead: [bob-cli-1bc](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bc/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1bc--plan [completed]"]
  n1["bob-cli-1bc--gate [completed]"]
  n0 --> n1
  n2["bob-cli-1bc--code [completed]"]
  n0 --> n2
  n3["bob-cli-1bc--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1bc--plan | completed | opus / claude | 2026-12-31T01:41:01.079884+00:00 → 2026-12-31T02:02:49.845606+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bc--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bc--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1bc--gate | completed | gpt-6.3-astra / codex | 2026-12-31T02:03:29.948461+00:00 → 2026-12-31T02:05:38.802181+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bc--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-1bc--code | completed | opus / claude | 2026-12-31T03:24:38.071508+00:00 → 2026-12-31T04:09:55.276494+00:00 | [1](../agents/bbugyi200.athena.bob-cli-1bc--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-1bc--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bc--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-1bc--review | completed | gpt-6.3-astra / codex | 2026-12-31T01:56:20.262593+00:00 → 2026-12-31T02:02:49.845606+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bc--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`345b0b7`](https://github.com/bobs-org/bob-cli/commit/345b0b733ba7fde4e2028f9b3fa848aceb3de0f3) | docs(memory): record that task jumps put the headline on top | 2026-12-30 23:09:22 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Added bullet and requirement splits in both the same and another note because Ctrl+Shift+T sets the cursor directly and records its own Vim jump., Covered linked pickers, mention sources and the age… |

#### grill_notes

**Role:** `review`

```yaml
- Added bullet and requirement splits in both the same and another note because Ctrl+Shift+T sets the cursor directly and records its own Vim jump.
- Covered linked pickers, mention sources and the agent recipe fallback because each can move the cursor to a task after opening the note.
- Added bank flag task jumps through Ledger Tools because they share a cursor helper with ordinary bank rows, whose scroll and column must stay unchanged.
- Kept each non-task path intact and added rapid task/Pomodoro tests because a queued center can override a newer task jump.
- Added per-editor handling and a two-tab capture test because new tabs can get two landing requests and hidden tabs cannot be measured reliably.
- Specified hook registration, error handling and reload tests so a failed scroll cannot change Obsidian’s own result or break other wrappers.
- Distinguished Enter from Go To on reused Reading tabs and added a stale-line URL test because Go To explicitly switches to editing and re-finds the task.
- Added same-note walk and no-extra-room checks and an explicit real Obsidian test run so both walk paths and either review choice are covered.
- Fixed the profiler command to supply the required --vault and compare both median and worst times against the walk decision.
```

Values are truncated for display; see each member's agent meta.json for the full values.
