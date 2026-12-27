# Session: bob-cli-181

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-181](../users/bbugyi200/machines/apollo/hoods/bob-cli-181/README.md) / bob-cli-181

Owner: `bbugyi200.apollo` · Hood: `bob-cli-181` · Members: 5 · Bead: [bob-cli-181](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-181/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-181--gate [completed]"]
  n1["bob-cli-181--review [completed]"]
  n0 --> n1
  n2["bob-cli-181--plan [completed]"]
  n0 --> n2
  n3["bob-cli-181--code [failed]"]
  n0 --> n3
  n4["bob-cli-181--mon [active]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-181--gate | completed | gpt-6.3-astra / codex | 2026-12-26T19:14:17.827022+00:00 → 2026-12-26T19:15:49.073734+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-181--gate/chat.md) |
| <a id="member-review"></a>review | bob-cli-181--review | completed | gpt-6.3-astra / codex | 2026-12-26T18:57:15.057412+00:00 → 2026-12-26T19:12:59.743933+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-181--review/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-181--plan | completed | opus / claude | 2026-12-26T18:44:18.078904+00:00 → 2026-12-26T19:12:59.743933+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-181--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-181--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-181--code | failed | opus / claude | 2026-12-26T19:16:36.713818+00:00 → 2026-12-27T02:40:44.579077+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-181--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-181--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-181--code/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-181--mon | active | opus / claude | 2026-12-27T02:38:12.854073+00:00 | 0 | — | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`99362de`](https://github.com/bobs-org/bob-cli/commit/99362de06335b4800a438e7bdf056cb8a71af1dd) | feat(capture): confirm a task when it is pulled into Today by hand | 2026-12-26 21:39:04 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Added selected same-draft merge targets and requirement carry-and-pull choices because each suppresses freshness even after a successful link., Covered Obsidian closes on existing WIP and moves from… |

#### grill_notes

**Role:** `review`

```yaml
- Added selected same-draft merge targets and requirement carry-and-pull choices because each suppresses freshness even after a successful link.
- Covered Obsidian closes on existing WIP and moves from history into an open Pomodoro because both can bypass the direct link planner.
- Separated earlier work recorded today and link-then-close from history edits, blocked requests and deferred rows so only explicit work or pulls confirm.
- Specified keep-preserving stamps for same-lane picks and ID or type edits because rewriting a line can otherwise reset the streak.
- Kept Next and WIP snoozes stamp-only in both clients because the full link planner can remove a schedule and write a log.
- Added caller-level parity checks, mirrored requirement and snooze vectors, and Mac fixture provenance because the clients keep separate fixture copies.
- Required checking stamps before close and used x~1,2,3,4 because x* can mask a missed link stamp and bare x~ is incomplete.
- Kept the plain-capture decision intact and made a new record opt-in because unlinked captures still enter NEW. Included the conflicting Successor Offer text in the glossary correction.
- Clarified review intervals and the daily meter because a stamped Next or WIP task counts toward upkeep only after leaving those lanes.
```

Values are truncated for display; see each member's agent meta.json for the full values.
