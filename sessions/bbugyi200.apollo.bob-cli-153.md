# Session: bob-cli-153

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-153](../users/bbugyi200/machines/apollo/hoods/bob-cli-153/README.md) / bob-cli-153

Owner: `bbugyi200.apollo` · Hood: `bob-cli-153` · Members: 7 · Bead: [bob-cli-153](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-153/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-153--code [completed]"]
  n1["bob-cli-153--review [completed]"]
  n0 --> n1
  n2["bob-cli-153--gate [completed]"]
  n0 --> n2
  n3["bob-cli-153--mon [completed]"]
  n0 --> n3
  n4["bob-cli-153--mon-0 [active]"]
  n0 --> n4
  n5["bob-cli-153--1 [completed]"]
  n0 --> n5
  n6["bob-cli-153--plan [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-153--code | completed | opus / claude | 2026-12-23T19:14:39.747144+00:00 → 2026-12-23T21:27:53.650634+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-153--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-153--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-153--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-153--review | completed | gpt-6.3-astra / codex | 2026-12-23T18:41:30.617522+00:00 → 2026-12-23T18:53:18.234722+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-153--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-153--gate | completed | gpt-6.3-astra / codex | 2026-12-23T19:12:11.994578+00:00 → 2026-12-23T19:13:04.199797+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-153--gate/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-153--mon | completed | opus / claude | 2026-12-23T21:25:36.823003+00:00 → 2026-12-23T22:19:38.499256+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-153--mon/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-153--mon-0 | active | opus / claude | 2026-12-23T23:06:10.562914+00:00 | 0 | — | — |
| <a id="member-1"></a>1 | bob-cli-153--1 | completed | opus / claude | 2026-12-23T22:39:52.667169+00:00 → 2026-12-23T23:09:29.940804+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-153--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-153--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-153--1/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-153--plan | completed | opus / claude | 2026-12-23T18:30:39.919766+00:00 → 2026-12-23T18:53:18.234722+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-153--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-153--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`07f8130`](https://github.com/bobs-org/bob-cli/commit/07f81305169f978f619eb85b7fd66160d6290a16) | feat(capture)!: let notes share an item with a tag or recipe edit | 2026-12-23 16:26:45 EST |
| 1 | bob-cli | [`e5b7ee5`](https://github.com/bobs-org/bob-cli/commit/e5b7ee521ebdfbbed07e9939f9b96416108a91c1) | test(docs): stub the capture page in the compatibility fixture | 2026-12-23 18:07:10 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Corrected the evidence to describe the installed Bob dry runs and editor checks, since no build, test or committed capture verified the checkout., Added a combined example and specified directive or… |

#### grill_notes

**Role:** `review`

```yaml
- Corrected the evidence to describe the installed Bob dry runs and editor checks, since no build, test or committed capture verified the checkout.
- Added a combined example and specified directive order because the inline recipe consumes the rest of its line, including anything that looks like a tag or clipboard marker.
- Covered both placeholder passes and the final relationship guard so empty children cannot hide a recipe edit or bypass marker-only restrictions.
- Kept one draft item and aligned edit roles with the final note parent because relative references depend on item order and task previews group by file and line.
- Specified clipboard conversion before early returns and preserved explicit clip sites so the planner neither drops nor duplicates clipboard notes.
- Marked the change as breaking and added migration guidance because an already successful --clip tag command would write clipboard content and change JSON kind.
- Clarified no-op edits and retained the original recipe in previews so clients can tell what was requested and what the existing task held.
- Covered tag checks in both editor and completion because note prose and opaque recipe text can otherwise cause false tag conflicts.
- Guarded direct and expanded MACHINE menus on same-line notes because suppressing the automatic lead alone still lets older Mac clients select the default.
- Added route-sensitive Mac preview tests and specified CLI-first landing to follow the thin-client decision and avoid matching a different task.
- Corrected the affected test list and caret positions and added rollback, signed-agent, TODO and latency checks to cover the existing safeguards.
```

Values are truncated for display; see each member's agent meta.json for the full values.
