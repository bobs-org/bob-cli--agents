# Session: bob-cli-1ap

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-1ap](../users/bbugyi200/machines/athena/hoods/bob-cli-1ap/README.md) / bob-cli-1ap

Owner: `bbugyi200.athena` · Hood: `bob-cli-1ap` · Members: 5 · Bead: [bob-cli-1ap](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ap/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1ap--code [completed]"]
  n1["bob-cli-1ap--mon [active]"]
  n0 --> n1
  n2["bob-cli-1ap--review [completed]"]
  n0 --> n2
  n3["bob-cli-1ap--gate [completed]"]
  n0 --> n3
  n4["bob-cli-1ap--plan [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-1ap--code | completed | gpt-6.3-astra / codex | 2026-12-29T23:13:11.227995+00:00 → 2026-12-30T00:07:11.068653+00:00 | [1](../agents/bbugyi200.athena.bob-cli-1ap--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-1ap--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1ap--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1ap--mon | active | gpt-6.3-astra / codex | 2026-12-30T00:05:17.313965+00:00 | 0 | — | — |
| <a id="member-review"></a>review | bob-cli-1ap--review | completed | gpt-6.3-astra / codex | 2026-12-29T23:01:19.337080+00:00 → 2026-12-29T23:09:46.744287+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1ap--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1ap--gate | completed | gpt-6.3-astra / codex | 2026-12-29T23:11:18.945038+00:00 → 2026-12-29T23:12:31.070997+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1ap--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1ap--plan | completed | opus / claude | 2026-12-29T22:51:27.437274+00:00 → 2026-12-29T23:09:46.744287+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1ap--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1ap--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`6cb74a0`](https://github.com/bobs-org/bob-cli/commit/6cb74a09ab6a4644953873ea954db1c86863db2a) | feat(capture): turn a buffered task into a verified capture draft | 2026-12-29 19:06:06 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Replaced the mockup with a dry-run-tested drawer example so the preview, indentation and line count match the clipboard., Clarified that dropping a note stamp also removes its signer because strip\_n… |

#### grill_notes

**Role:** `review`

```yaml
- Replaced the mockup with a dry-run-tested drawer example so the preview, indentation and line count match the clipboard.
- Clarified that dropping a note stamp also removes its signer because strip_note_stamp handles both together.
- Corrected the nesting limits so valid chains of up to 16 requirements and two note levels beneath them stay intact.
- Required checking the final task layout because Capture files loose notes into Notes and combines drawer names that match ignoring case.
- Added checks for agent tags and Gmail URLs because a clean editor parse can still arm a request or change a link.
- Protected links and code during escape retries and narrowed the URL refusal because a URL with children can parse as a task.
- Specified the editor-to-CLI line conversion, original linked buffer and response checks to avoid copying the wrong task.
- Kept loading separate from clipboard writes so closing, switching rows or reopening the card cancels any queued copy.
- Named the plugin registration points and enabled Ledger Tools in the proposed Obsidian test because the current fixture omits it.
- Added the governing decisions and replaced unverified timing and vault counts with concrete checks for the implementation.
```

Values are truncated for display; see each member's agent meta.json for the full values.
