# Session: bob-cli-1br

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1br](../users/bbugyi200/machines/apollo/hoods/bob-cli-1br/README.md) / bob-cli-1br

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1br` · Members: 8 · Bead: [bob-cli-1br](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1br/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1br--plan [completed]"]
  n1["bob-cli-1br--gate [completed]"]
  n0 --> n1
  n2["bob-cli-1br--mon-0 [completed]"]
  n0 --> n2
  n3["bob-cli-1br--mon [completed]"]
  n0 --> n3
  n4["bob-cli-1br--code [completed]"]
  n0 --> n4
  n5["bob-cli-1br--2 [completed]"]
  n0 --> n5
  n6["bob-cli-1br--review [completed]"]
  n0 --> n6
  n7["bob-cli-1br--1 [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1br--plan | completed | opus / claude | 2026-12-31T17:22:30.846821+00:00 → 2026-12-31T17:46:13.235718+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1br--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1br--gate | completed | gpt-6.3-astra / codex | 2026-12-31T17:47:32.472473+00:00 → 2026-12-31T17:48:12.399935+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1br--mon-0 | completed | opus / claude | 2026-12-31T19:25:08.938937+00:00 → 2026-12-31T19:28:04.318729+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--mon-0/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1br--mon | completed | opus / claude | 2026-12-31T18:16:40.808743+00:00 → 2026-12-31T19:06:52.286512+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--mon/chat.md) |
| <a id="member-code"></a>code | bob-cli-1br--code | completed | opus / claude | 2026-12-31T17:48:23.968142+00:00 → 2026-12-31T18:17:36.040838+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1br--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--code/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1br--2 | completed | opus / claude | 2026-12-31T19:28:03.869483+00:00 → 2026-12-31T19:32:32.290820+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1br--2/prompt.md) | — |
| <a id="member-review"></a>review | bob-cli-1br--review | completed | gpt-6.3-astra / codex | 2026-12-31T17:39:31.708961+00:00 → 2026-12-31T17:46:13.235718+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--review/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1br--1 | completed | opus / claude | 2026-12-31T19:19:08.479523+00:00 → 2026-12-31T19:26:46.743247+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1br--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1br--1/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Added a 40-character hash test and a middle ellipsis for unusually long versions so they cannot overlap the gauge or hide the warning suffix., Made spacing checks depend on available room at both wi… |

#### grill_notes

**Role:** `review`

```yaml
- Added a 40-character hash test and a middle ellipsis for unusually long versions so they cannot overlap the gauge or hide the warning suffix.
- Made spacing checks depend on available room at both widths and on whether a load exists, since some title fixtures have no badge.
- Updated the shared fixture plan to follow fittingNote when the view splits and to hide both AppKit anchors so they do not obscure the rendered title.
- Added empty and over-limit renders to distinguish zero from unknown and show that a full gauge can still read 104%.
- Replaced the incorrect opacity cutoff with the measured contrast and switched light-mode colors together at full load so the digits stay legible.
- Set Increase Contrast explicitly in the render test so it exercises the outline, and preserved the missing-machine and queue details in VoiceOver.
- Clarified the pending menu bar decision, docs checkout and required bead return arguments so the follow-up matches the current project and CLI.
```

Values are truncated for display; see each member's agent meta.json for the full values.
