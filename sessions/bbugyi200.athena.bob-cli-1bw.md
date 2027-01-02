# Session: bob-cli-1bw

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-1bw](../users/bbugyi200/machines/athena/hoods/bob-cli-1bw/README.md) / bob-cli-1bw

Owner: `bbugyi200.athena` · Hood: `bob-cli-1bw` · Members: 10 · Bead: [bob-cli-1bw](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bw/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1bw--mon-1 [active]"]
  n1["bob-cli-1bw--mon-0 [completed]"]
  n0 --> n1
  n2["bob-cli-1bw--plan [completed]"]
  n0 --> n2
  n3["bob-cli-1bw--gate [completed]"]
  n0 --> n3
  n4["bob-cli-1bw--code [completed]"]
  n0 --> n4
  n5["bob-cli-1bw--mon [failed]"]
  n0 --> n5
  n6["bob-cli-1bw--review [completed]"]
  n0 --> n6
  n7["bob-cli-1bw--1 [completed]"]
  n0 --> n7
  n8["bob-cli-1bw--2 [completed]"]
  n0 --> n8
  n9["bob-cli-1bw--3 [active]"]
  n0 --> n9
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-1"></a>mon-1 | bob-cli-1bw--mon-1 | active | opus / claude | 2027-01-02T01:14:59.739379+00:00 | 0 | — | — |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1bw--mon-0 | completed | opus / claude | 2027-01-02T00:00:44.770241+00:00 → 2027-01-02T00:56:23.170997+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--mon-0/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1bw--plan | completed | opus / claude | 2027-01-01T22:17:21.085289+00:00 → 2027-01-01T22:38:05.003073+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bw--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1bw--gate | completed | gpt-6.3-astra / codex | 2027-01-01T22:39:45.494415+00:00 → 2027-01-01T22:40:19.605761+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-1bw--code | completed | opus / claude | 2027-01-01T22:45:08.168483+00:00 → 2027-01-01T23:13:39.594307+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bw--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1bw--mon | failed | opus / claude | 2027-01-01T23:12:56.446453+00:00 → 2027-01-01T23:59:07.002401+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--mon/chat.md) |
| <a id="member-review"></a>review | bob-cli-1bw--review | completed | gpt-6.3-astra / codex | 2027-01-01T22:30:03.624706+00:00 → 2027-01-01T22:38:05.003073+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--review/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1bw--1 | completed | opus / claude | 2027-01-01T23:59:06.640740+00:00 → 2027-01-02T00:01:20.741496+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bw--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--1/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1bw--2 | completed | opus / claude | 2027-01-02T01:09:58.795904+00:00 → 2027-01-02T01:17:44.372581+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bw--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1bw--2/chat.md) |
| <a id="member-3"></a>3 | bob-cli-1bw--3 | active | opus / claude | 20270101201848 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1bw--3/prompt.md) | — |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified the replay setup and separated the planner’s four reproduced failures from the three findings that still need hosted tests., Moved the leave check past type-ahead buffering so queued keys,… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified the replay setup and separated the planner’s four reproduced failures from the three findings that still need hosted tests.
- Moved the leave check past type-ahead buffering so queued keys, picker interaction and panel shortcuts cannot end a session prematurely.
- Covered both directions of SwiftUI lag so a quick Tab uses the accepted text and a late callback cannot shift the fields twice.
- Specified which Bob edits preserve a snippet and how to map separate picker edits so untouched fields between them survive.
- Restored the scratch harness’s suffix adjustment so overlapping matches in repeated text cannot give negative edit lengths.
- Added checks for each first-field choice and a distinct backward move because the existing nested test selects the same text twice.
- Preserved recipe menu and preload priority and added a scoped expansion test so the Tab order change stays within the completion contract.
- Clarified latency checks and the order of the two macOS monitors so the landed check runs after the host commits and before the bead closes.
```

Values are truncated for display; see each member's agent meta.json for the full values.
