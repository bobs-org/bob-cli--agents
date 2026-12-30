# Session: bob-cli-1al

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1al](../users/bbugyi200/machines/apollo/hoods/bob-cli-1al/README.md) / bob-cli-1al

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1al` · Members: 4 · Bead: [bob-cli-1al](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1al/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1al--plan [completed]"]
  n1["bob-cli-1al--gate [completed]"]
  n0 --> n1
  n2["bob-cli-1al--code [completed]"]
  n0 --> n2
  n3["bob-cli-1al--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1al--plan | completed | opus / claude | 2026-12-29T22:28:15.773820+00:00 → 2026-12-29T22:49:03.949765+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1al--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1al--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1al--gate | completed | gpt-6.3-astra / codex | 2026-12-29T22:49:47.836338+00:00 → 2026-12-29T22:50:56.123721+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1al--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-1al--code | completed | opus / claude | 2026-12-29T22:51:59.125945+00:00 → 2026-12-30T02:19:05.552755+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-1al--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-1al--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1al--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-1al--review | completed | gpt-6.3-astra / codex | 2026-12-29T22:37:18.626110+00:00 → 2026-12-29T22:49:03.949765+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1al--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`570151c`](https://github.com/bobs-org/bob-cli/commit/570151c02fa2c65426683dfaaaf4ed3a8c2c12cf) | feat(freshness): stop REVIEW tasks from decaying | 2026-12-29 21:17:41 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified hold, restart and count with next-day checks because the card returns only when the limit is met., Specified the pre-mail agent lookup and IR17 totals so waiting GMAIL tasks keep their gro… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified hold, restart and count with next-day checks because the card returns only when the limit is met.
- Specified the pre-mail agent lookup and IR17 totals so waiting GMAIL tasks keep their group and lose only the decay decision.
- Separated tooltip and mark refresh from queue changes because a below-limit or just-stamped task can still promise a card.
- Traced held targets through single, batch and Task Link keeps because stale decisions can skip them and the stamp planner drops extra fields.
- Added live lane, prompt, cancellation and stamp checks because a mocked tier or supplied reason can bypass the behavior under test.
- Included minute-stamped log entries in the planned Obsidian check so it can detect unintended writes.
- Expanded the documentation and inventory checks to cover stale version and behavior claims against both edited checkouts.
- Made the glossary link conditional so it remains valid if Bryan declines the new decision record.
- Spelled out partial returns and closure ownership so unfinished work stays visible on bob-cli-1al.
```

Values are truncated for display; see each member's agent meta.json for the full values.
