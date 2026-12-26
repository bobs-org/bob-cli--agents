# Session: bob-cli-17w

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-17w](../users/bbugyi200/machines/apollo/hoods/bob-cli-17w/README.md) / bob-cli-17w

Owner: `bbugyi200.apollo` · Hood: `bob-cli-17w` · Members: 4 · Bead: [bob-cli-17w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17w/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-17w--review [completed]"]
  n1["bob-cli-17w--code [completed]"]
  n0 --> n1
  n2["bob-cli-17w--plan [completed]"]
  n0 --> n2
  n3["bob-cli-17w--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-17w--review | completed | gpt-6.3-astra / codex | 2026-12-26T15:28:40.019027+00:00 → 2026-12-26T15:42:25.500401+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-17w--review/chat.md) |
| <a id="member-code"></a>code | bob-cli-17w--code | completed | opus / claude | 2026-12-26T15:44:42.889559+00:00 → 2026-12-26T16:49:45.434436+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-17w--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-17w--code/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-17w--plan | completed | opus / claude | 2026-12-26T15:15:49.059743+00:00 → 2026-12-26T15:42:25.500401+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-17w--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-17w--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-17w--gate | completed | gpt-6.3-astra / codex | 2026-12-26T15:42:55.541969+00:00 → 2026-12-26T15:44:01.298393+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-17w--gate/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Limited the new text edges to Vim task headlines and note bullets so other checkboxes, managed rows, drawer headers and non-Vim editing keep their shortcuts., Specified a per-document Markdown index… |

#### grill_notes

**Role:** `review`

```yaml
- Limited the new text edges to Vim task headlines and note bullets so other checkboxes, managed rows, drawer headers and non-Vim editing keep their shortcuts.
- Specified a per-document Markdown index with per-line checks because the typing helper blocks quoted tasks along with fenced code.
- Reused stripNoteStamp and clarified mixed leading fields and tags and repeated clocks so I reaches the first authored word.
- Specified read-only handling, whitespace-only stock I and the insertMode check because enterVimInsertMode returns nothing.
- Adopted the agent-walk mapping ownership pattern so cleanup after a reset, remap or partial registration cannot remove someone else's key.
- Kept ctrl_keys_mode with Insert as the default and made mode and Mac checks explicit so keymap order cannot decide which shortcuts change.
- Defined Normal-mode end positions by character boundaries so emoji and empty items give valid cursor positions.
- Strengthened handler and Obsidian tests to catch wrong first presses, stale line checks, repeat errors and plugin reload issues, and distinguished Mac emulation from native testing.
- Scoped deployment to the tested plugin build and clarified the coder's return evidence and verification steps so they can be followed before host finalization.
```

Values are truncated for display; see each member's agent meta.json for the full values.
