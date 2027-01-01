# Session: bob-cli-1b7

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1b7](../users/bbugyi200/machines/apollo/hoods/bob-cli-1b7/README.md) / bob-cli-1b7

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1b7` · Members: 7 · Bead: [bob-cli-1b7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b7/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1b7--review [completed]"]
  n1["bob-cli-1b7--gate [completed]"]
  n0 --> n1
  n2["bob-cli-1b7--code [completed]"]
  n0 --> n2
  n3["bob-cli-1b7--1 [completed]"]
  n0 --> n3
  n4["bob-cli-1b7--plan [completed]"]
  n0 --> n4
  n5["bob-cli-1b7--mon [completed]"]
  n0 --> n5
  n6["bob-cli-1b7--mon-0 [failed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-1b7--review | completed | gpt-6.3-astra / codex | 2026-12-31T01:00:52.695310+00:00 → 2026-12-31T01:06:37.935386+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1b7--gate | completed | gpt-6.3-astra / codex | 2026-12-31T01:08:30.721294+00:00 → 2026-12-31T01:09:14.956409+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-1b7--code | completed | gemini-4-neon-xhigh / agy | 2026-12-31T01:10:29.902597+00:00 → 2026-12-31T01:42:56.742797+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1b7--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--code/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1b7--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-31T02:35:38.220422+00:00 → 2026-12-31T02:40:28.441212+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1b7--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1b7--plan | completed | opus / claude | 2026-12-31T00:54:52.255120+00:00 → 2026-12-31T01:06:37.935386+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1b7--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1b7--mon | completed | gemini-4-neon-xhigh / agy | 2026-12-31T01:40:54.097957+00:00 → 2026-12-31T02:35:11.679585+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1b7--mon/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1b7--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-31T02:38:37.577195+00:00 → 2026-12-31T03:53:42.541258+00:00 | 0 | — | — |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Scoped the fix to CapturePickerCard and corrected which fields share its coordinator because other capture cards use separate controls., Replaced the preview-only ^ setup with fake-bob’s existing id… |

#### grill_notes

**Role:** `review`

```yaml
- Scoped the fix to CapturePickerCard and corrected which fields share its coordinator because other capture cards use separate controls.
- Replaced the preview-only ^ setup with fake-bob’s existing idea @mac_inbox^new-id response so the test covers automatic opening, focus, and Space committing the edited ID.
- Required both panel tests to type at the live selection and fail with only the picker factory removed, so manual positioning or a broken snippet build cannot mask the regression.
- Added a first-Backspace check because a selected q- would be erased instead of leaving q.
- Limited the Command-X toggle claim to eligible task pickers because the Block ID picker keeps native Cut.
- Added the required before-and-after Mac picker timing check because bench_capture cannot measure AppKit focus.
```

Values are truncated for display; see each member's agent meta.json for the full values.
