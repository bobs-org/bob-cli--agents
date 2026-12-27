# Session: bob-cli-18t

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-18t](../users/bbugyi200/machines/athena/hoods/bob-cli-18t/README.md) / bob-cli-18t

Owner: `bbugyi200.athena` · Hood: `bob-cli-18t` · Members: 7 · Bead: [bob-cli-18t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18t/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-18t--code [completed]"]
  n1["bob-cli-18t--gate [completed]"]
  n0 --> n1
  n2["bob-cli-18t--plan [completed]"]
  n0 --> n2
  n3["bob-cli-18t--1 [completed]"]
  n0 --> n3
  n4["bob-cli-18t--mon [failed]"]
  n0 --> n4
  n5["bob-cli-18t--review [completed]"]
  n0 --> n5
  n6["bob-cli-18t--mon-0 [active]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-18t--code | completed | opus / claude | 2026-12-27T14:15:32.683993+00:00 → 2026-12-27T14:47:33.530621+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-18t--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-18t--code/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-18t--gate | completed | gpt-6.3-astra / codex | 2026-12-27T14:14:30.661558+00:00 → 2026-12-27T14:15:00.015861+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-18t--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-18t--plan | completed | opus / claude | 2026-12-27T13:56:05.011051+00:00 → 2026-12-27T14:13:31.830028+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-18t--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-18t--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-18t--1 | completed | opus / claude | 2026-12-27T15:49:41.602473+00:00 → 2026-12-27T15:53:19.881658+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-18t--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-18t--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-18t--mon | failed | opus / claude | 2026-12-27T14:46:45.008304+00:00 → 2026-12-27T15:49:41.889153+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-18t--mon/chat.md) |
| <a id="member-review"></a>review | bob-cli-18t--review | completed | gpt-6.3-astra / codex | 2026-12-27T14:04:08.344855+00:00 → 2026-12-27T14:13:31.830028+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-18t--review/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-18t--mon-0 | active | opus / claude | 2026-12-27T15:52:17.402830+00:00 | 0 | — | — |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Replaced the general retry with a caret request for empty ID placeholders to stay within one completion per keystroke and preserve the existing :dee test., Applied the decision before warm task and… |

#### grill_notes

**Role:** `review`

```yaml
- Replaced the general retry with a caret request for empty ID placeholders to stay within one completion per keystroke and preserve the existing :dee test.
- Applied the decision before warm task and Pomodoro name lookups because a different item's cached picker can otherwise intercept the ID.
- Kept scoped merge-in separate because Bob gives < @sase+ and < +abcde identical parse spans, and the proposed second call exceeds the completion budget.
- Specified a real file.md, exact UTF-8 cursors and the semicolon rewrite fixture because a missing note yields no suggestions and fake-bob leaves the full alias draft unchanged.
- Added mixed-token and warm-cache regression cases and clarified the Escape sequence to verify reopening while preserving existing picker behavior.
- Recorded read-only before-and-after CLI timings and the Mac signpost check because changing the request cursor changes completion cost even with the same Bob binary.
```

Values are truncated for display; see each member's agent meta.json for the full values.
