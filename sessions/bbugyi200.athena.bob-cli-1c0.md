# Session: bob-cli-1c0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-1c0](../users/bbugyi200/machines/athena/hoods/bob-cli-1c0/README.md) / bob-cli-1c0

Owner: `bbugyi200.athena` · Hood: `bob-cli-1c0` · Members: 7 · Bead: [bob-cli-1c0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c0/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1c0--mon-0 [active]"]
  n1["bob-cli-1c0--code [completed]"]
  n0 --> n1
  n2["bob-cli-1c0--1 [completed]"]
  n0 --> n2
  n3["bob-cli-1c0--gate [completed]"]
  n0 --> n3
  n4["bob-cli-1c0--review [completed]"]
  n0 --> n4
  n5["bob-cli-1c0--plan [completed]"]
  n0 --> n5
  n6["bob-cli-1c0--mon [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-1c0--mon-0 | active | gemini-4-neon-xhigh / agy | 2027-01-02T02:11:42.256599+00:00 | 0 | — | — |
| <a id="member-code"></a>code | bob-cli-1c0--code | completed | gemini-4-neon-xhigh / agy | 2027-01-02T00:55:39.810809+00:00 → 2027-01-02T01:20:39.854541+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1c0--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--code/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1c0--1 | completed | gemini-4-neon-xhigh / agy | 2027-01-02T02:08:39.709938+00:00 → 2027-01-02T02:13:10.479549+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1c0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--1/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1c0--gate | completed | gpt-6.3-astra / codex | 2027-01-02T00:54:50.199215+00:00 → 2027-01-02T00:55:29.667869+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--gate/chat.md) |
| <a id="member-review"></a>review | bob-cli-1c0--review | completed | gpt-6.3-astra / codex | 2027-01-02T00:44:52.464902+00:00 → 2027-01-02T00:51:14.704471+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--review/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1c0--plan | completed | opus / claude | 2027-01-02T00:39:00.705230+00:00 → 2027-01-02T00:51:14.704471+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1c0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1c0--mon | completed | gemini-4-neon-xhigh / agy | 2027-01-02T01:18:53.669493+00:00 → 2027-01-02T02:08:39.703429+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1c0--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Separated the scratch CLI result from unverified Mac behavior because the existing tests exercise routing and deletion separately., Specified repeat protection on both presses and a last-row test be… |

#### grill_notes

**Role:** `review`

```yaml
- Separated the scratch CLI result from unverified Mac behavior because the existing tests exercise routing and deletion separately.
- Specified repeat protection on both presses and a last-row test because repeats can disarm the row or edit the draft once the shelf closes.
- Clarified cancellation and stash feedback because Backspace disarms a pending delete and switching to the stash has its own notices.
- Added refresh tests and prompt cleanup because an armed ID can disappear or change number while the old instruction stays visible.
- Made the armed VoiceOver hints ask for one more press and spell out Control-D because repeating the idle hint would give the wrong count.
- Required explicit event-consumption checks, raw fake-bob log counts and a completed refresh because the hosted helper filters calls and local removal is optimistic.
- Clarified empty-shelf recovery and documented the delete command because rollback restores the cache without reopening the shelf.
- Cited the client, latency and Escape decisions and flagged the existing Q shortcut conflict separately to keep other row keys unchanged.
- Specified the host docs checkout and both CI passes because the docs wrapper can fall back to a clone and Linux cannot compile the app.
```

Values are truncated for display; see each member's agent meta.json for the full values.
