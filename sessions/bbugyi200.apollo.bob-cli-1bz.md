# Session: bob-cli-1bz

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1bz](../users/bbugyi200/machines/apollo/hoods/bob-cli-1bz/README.md) / bob-cli-1bz

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1bz` · Members: 7 · Bead: [bob-cli-1bz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bz/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1bz--plan [completed]"]
  n1["bob-cli-1bz--mon [completed]"]
  n0 --> n1
  n2["bob-cli-1bz--gate [completed]"]
  n0 --> n2
  n3["bob-cli-1bz--mon-0 [active]"]
  n0 --> n3
  n4["bob-cli-1bz--1 [completed]"]
  n0 --> n4
  n5["bob-cli-1bz--code [completed]"]
  n0 --> n5
  n6["bob-cli-1bz--review [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1bz--plan | completed | opus / claude | 2027-01-01T22:44:52.891505+00:00 → 2027-01-01T23:06:32.976318+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bz--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1bz--mon | completed | opus / claude | 2027-01-02T01:48:14.135740+00:00 → 2027-01-02T02:42:33.672609+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--mon/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1bz--gate | completed | gpt-6.3-astra / codex | 2027-01-01T23:07:07.003804+00:00 → 2027-01-01T23:08:23.825749+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1bz--mon-0 | active | opus / claude | 2027-01-02T03:31:39.088483+00:00 | 0 | — | — |
| <a id="member-1"></a>1 | bob-cli-1bz--1 | completed | opus / claude | 2027-01-02T03:26:49.054077+00:00 → 2027-01-02T03:33:36.819746+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-1bz--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bz--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--1/chat.md) |
| <a id="member-code"></a>code | bob-cli-1bz--code | completed | opus / claude | 2027-01-01T23:08:42.658564+00:00 → 2027-01-02T01:52:39.143027+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1bz--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-1bz--review | completed | gpt-6.3-astra / codex | 2027-01-01T22:58:44.541385+00:00 → 2027-01-01T23:06:32.976318+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1bz--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`2848d9f`](https://github.com/bobs-org/bob-cli/commit/2848d9f113887be4661a00cd19a9b12af5e72547) | feat(capacity): send the free percentage and the auto pick's note and deadline | 2027-01-01 22:32:17 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified that room for a whole agent comes first, since 0 free can still mean 15% free and a zero limit yields no percentage., Specified rounding checks at 12.5% and 99.7% so the row and pick summa… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified that room for a whole agent comes first, since 0 free can still mean 15% free and a zero limit yields no percentage.
- Specified rounding checks at 12.5% and 99.7% so the row and pick summary agree without changing how Bob ranks machines.
- Kept pacing separate from the presence of a pick because excluding every machine still calls for exclusion labels.
- Added stale.auto_note so exclusions survive expiry and failed-check labels leave with the cached reading without Swift interpreting the words.
- Reused Bob’s pick detail and made unchecked picks expire three minutes after report time because a fallback can outlast its cached reading.
- Covered missing deadlines, malformed fields, independent expiries and two notes on one row so older reports stay usable and marks disappear on time.
- Qualified the tooltip by the menu bar setting and limited gap removal to new columns to preserve the existing layout.
- Isolated fixture config and cache per case and seeded a successful fetch before failure to reproduce a live cached reading safely.
- Specified one heavy compile at a time on 16 GB hosts because concurrent compiles can exhaust memory.
```

Values are truncated for display; see each member's agent meta.json for the full values.
