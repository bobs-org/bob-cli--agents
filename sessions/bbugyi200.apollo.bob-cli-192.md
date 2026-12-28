# Session: bob-cli-192

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-192](../users/bbugyi200/machines/apollo/hoods/bob-cli-192/README.md) / bob-cli-192

Owner: `bbugyi200.apollo` · Hood: `bob-cli-192` · Members: 8 · Bead: [bob-cli-192](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-192/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-192--review [completed]"]
  n1["bob-cli-192--plan [completed]"]
  n0 --> n1
  n2["bob-cli-192--1 [completed]"]
  n0 --> n2
  n3["bob-cli-192--mon-0 [failed]"]
  n0 --> n3
  n4["bob-cli-192--gate [completed]"]
  n0 --> n4
  n5["bob-cli-192--mon [failed]"]
  n0 --> n5
  n6["bob-cli-192--code [completed]"]
  n0 --> n6
  n7["bob-cli-192--2 [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-192--review | completed | gpt-6.3-astra / codex | 2026-12-28T02:12:05.651809+00:00 → 2026-12-28T02:16:36.443275+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-192--review/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-192--plan | completed | opus / claude | 2026-12-28T02:05:56.546391+00:00 → 2026-12-28T02:16:36.443275+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-192--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-192--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-192--1 | completed | gpt-6.3-astra / codex | 2026-12-28T03:06:44.787446+00:00 → 2026-12-28T03:16:00.218502+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-192--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-192--1/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-192--mon-0 | failed | gpt-6.3-astra / codex | 2026-12-28T03:15:03.913625+00:00 → 2026-12-28T03:33:57.830501+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-192--mon-0/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-192--gate | completed | gpt-6.3-astra / codex | 2026-12-28T02:27:47.778686+00:00 → 2026-12-28T02:30:05.800675+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-192--gate/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-192--mon | failed | gpt-6.3-astra / codex | 2026-12-28T02:40:17.245238+00:00 → 2026-12-28T02:54:17.191033+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-192--mon/chat.md) |
| <a id="member-code"></a>code | bob-cli-192--code | completed | gpt-6.3-astra / codex | 2026-12-28T02:30:53.745849+00:00 → 2026-12-28T02:41:02.253237+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-192--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-192--code/chat.md) |
| <a id="member-2"></a>2 | bob-cli-192--2 | completed | gpt-6.3-astra / codex | 2026-12-28T03:34:18.354974+00:00 → 2026-12-28T03:40:01.573536+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-192--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-192--2/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Distinguished the request before insert mode from the next-frame scroll because later Obsidian scrolls could still override it., Accounted for document edges because the editor cannot scroll past it… |

#### grill_notes

**Role:** `review`

```yaml
- Distinguished the request before insert mode from the next-frame scroll because later Obsidian scrolls could still override it.
- Accounted for document edges because the editor cannot scroll past its limits to center every line.
- Corrected the empty-note cursor rule because openLinePrunedCursor preserves a cursor moved elsewhere.
- Set the unit test's Vim insert state directly because emitting vim-mode-change does not update the mode that the command reads.
- Specified mode setup and individual keystrokes because runCase infers Vim from case names and can inherit the previous mode.
- Added a caret check before typing alongside the final check because measuring only after foo could miss a covered note on opening.
- Set BOB_CLI_DIR for docs:check to reuse the host checkout and avoid an unnecessary cache clone.
```

Values are truncated for display; see each member's agent meta.json for the full values.
