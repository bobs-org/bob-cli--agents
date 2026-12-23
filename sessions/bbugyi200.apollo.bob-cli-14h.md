# Session: bob-cli-14h

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-14h](../users/bbugyi200/machines/apollo/hoods/bob-cli-14h/README.md) / bob-cli-14h

Owner: `bbugyi200.apollo` · Hood: `bob-cli-14h` · Members: 7 · Bead: [bob-cli-14h](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14h/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-14h--mon [completed]"]
  n1["bob-cli-14h--code [completed]"]
  n0 --> n1
  n2["bob-cli-14h--review [completed]"]
  n0 --> n2
  n3["bob-cli-14h--mon-0 [active]"]
  n0 --> n3
  n4["bob-cli-14h--gate [completed]"]
  n0 --> n4
  n5["bob-cli-14h--1 [completed]"]
  n0 --> n5
  n6["bob-cli-14h--plan [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-14h--mon | completed | opus / claude | 2026-12-23T15:34:04.318884+00:00 → 2026-12-23T16:16:59.922275+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--mon/chat.md) |
| <a id="member-code"></a>code | bob-cli-14h--code | completed | opus / claude | 2026-12-23T14:28:35.696292+00:00 → 2026-12-23T15:34:46.972064+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-14h--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-14h--review | completed | gpt-6.3-astra / codex | 2026-12-23T14:12:08.262649+00:00 → 2026-12-23T14:18:52.768599+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--review/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-14h--mon-0 | active | opus / claude | 2026-12-23T16:52:26.527650+00:00 | 0 | — | — |
| <a id="member-gate"></a>gate | bob-cli-14h--gate | completed | gpt-6.3-astra / codex | 2026-12-23T14:27:24.056233+00:00 → 2026-12-23T14:27:56.476908+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-14h--1 | completed | opus / claude | 2026-12-23T16:39:02.130184+00:00 → 2026-12-23T16:54:01.620345+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-14h--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-14h--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-14h--plan | completed | opus / claude | 2026-12-23T14:05:28.536799+00:00 → 2026-12-23T14:18:52.768599+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-14h--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14h--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`0ad02d1`](https://github.com/bobs-org/bob-cli/commit/0ad02d1579d435f4c48159a521b1d9ee8b423e3a) | docs(memory): name the new Go To keys in the Capture Panel strand | 2026-12-23 11:53:03 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Limited the live draft check to exact Control-F outside pickers so typing f and switching scopes avoid an unnecessary editor lookup., Corrected Notes hints and retry instructions because Go To alway… |

#### grill_notes

**Role:** `review`

```yaml
- Limited the live draft check to exact Control-F outside pickers so typing f and switching scopes avoid an unnecessary editor lookup.
- Corrected Notes hints and retry instructions because Go To always opens in Tasks and Escape clears a nonempty filter before closing.
- Specified how to deliver the returned event and check emoji, repeat, end-of-draft and similar-row behavior because router results alone cannot prove native caret movement or focus changes.
- Adjusted the whitespace and SwiftUI lag tests because blank drafts skip parsing and the typing helper syncs the model on return.
- Kept Control-F for the existing SASE scope switch so the hosted test still covers switching over a retained draft.
- Named the Go To lane and matching before-and-after Mac checks to verify the latency budget for opening search and moving the caret.
- Set BOB_CLI_DIR for the planned docs check so it tests both working trees during the overlapping alias change.
```

Values are truncated for display; see each member's agent meta.json for the full values.
