# Session: bob-cli-1bp

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1bp](../users/bbugyi200/machines/apollo/hoods/bob-cli-1bp/README.md) / bob-cli-1bp

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1bp` · Members: 6 · Bead: [bob-cli-1bp](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bp/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1bp--gate [completed]"]
  n1["bob-cli-1bp--review [completed]"]
  n0 --> n1
  n2["bob-cli-1bp--code [completed]"]
  n0 --> n2
  n3["bob-cli-1bp--mon [completed]"]
  n0 --> n3
  n4["bob-cli-1bp--1 [completed]"]
  n0 --> n4
  n5["bob-cli-1bp--plan [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-1bp--gate | completed | gpt-6.3-astra / codex | 2026-12-31T16:14:41.516517+00:00 → 2026-12-31T16:15:22.081821+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--gate/chat.md) |
| <a id="member-review"></a>review | bob-cli-1bp--review | completed | gpt-6.3-astra / codex | 2026-12-31T15:56:36.028412+00:00 → 2026-12-31T16:10:15.058805+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--review/chat.md) |
| <a id="member-code"></a>code | bob-cli-1bp--code | completed | opus / claude | 2026-12-31T16:15:32.521493+00:00 → 2026-12-31T16:57:58.176018+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bp--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1bp--mon | completed | opus / claude | 2026-12-31T16:56:51.637503+00:00 → 2026-12-31T17:37:47.736070+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1bp--1 | completed | opus / claude | 2026-12-31T17:37:47.485058+00:00 → 2026-12-31T17:42:38.791195+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-1bp--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bp--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1bp--plan | completed | opus / claude | 2026-12-31T15:43:46.082886+00:00 → 2026-12-31T16:10:15.058805+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bp--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bp--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`ed78195`](https://github.com/bobs-org/bob-cli/commit/ed781958d7c2aaacfeb868e51cbbb46d09affa17) | fix(capture-split): let captures that only add to today leave in any order | 2026-12-31 12:41:20 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Kept existing-task links and snoozes ordered because they can drop prerequisites, remove a live link or delete the session it empties., Distinguished named destinations from new-task type markers be… |

#### grill_notes

**Role:** `review`

```yaml
- Kept existing-task links and snoozes ordered because they can drop prerequisites, remove a live link or delete the session it empties.
- Distinguished named destinations from new-task type markers because creating a named Pomodoro can retype a different task in each order.
- Guarded type and prerequisite edits on existing-task notes because they can move or consume live links even when the note has prose.
- Separated new project child links from move bullets and checked operator spans before unfinished prose because forms like x * and =fix~ already have bodies.
- Guarded swaps before later commands that use link or session order because x!1 can complete a different task and = can start a different session.
- Clarified send-time placement and automatic naming because %n and untyped new links use different fallbacks and a typed link can narrow a merged name.
- Preserved refusal precedence because two existing-task links hit the Pomodoro check while a link and a plain note can still report the shared task.
- Replaced the full pair matrix with two-way success and refusal controls plus multi-item regressions to catch both missed and overbroad classifications.
- Required CLI assertions on split text, task fields, session headers and link counts within each entry because sorting whole blocks misses some ordering errors.
- Added separate placement cases because comparing both vaults for equality would reject valid changes of implicit destination.
- Separated successful baseline timing from the newly allowed split because the old early refusal skips the two-draft proof.
```

Values are truncated for display; see each member's agent meta.json for the full values.
