# Session: bob-cli-1aq

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1aq](../users/bbugyi200/machines/apollo/hoods/bob-cli-1aq/README.md) / bob-cli-1aq

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1aq` · Members: 4 · Bead: [bob-cli-1aq](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1aq/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1aq--plan [completed]"]
  n1["bob-cli-1aq--review [completed]"]
  n0 --> n1
  n2["bob-cli-1aq--gate [completed]"]
  n0 --> n2
  n3["bob-cli-1aq--mon [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1aq--plan | completed | opus / claude | 2026-12-30T05:28:50.868989+00:00 → 2026-12-30T05:58:36.263559+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1aq--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1aq--plan/chat.md) |
| <a id="member-review"></a>review | bob-cli-1aq--review | completed | gpt-6.3-astra / codex | 2026-12-30T05:46:48.196192+00:00 → 2026-12-30T05:58:36.263559+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1aq--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1aq--gate | completed | gpt-6.3-astra / codex | 2026-12-30T06:11:44.169348+00:00 → 2026-12-30T06:12:35.678030+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1aq--gate/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1aq--mon | completed | gpt-6.3-astra / codex | 2026-12-30T06:12:20.431115+00:00 → 2026-12-30T06:18:05.091865+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1aq--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Made the strongest ID tier sort before summed scores so an exact bead plus a weak term beats two ordinary prefixes or a partial ID., Specified suffix typing, number boundaries and tie handling so al… |

#### grill_notes

**Role:** `review`

```yaml
- Made the strongest ID tier sort before summed scores so an exact bead plus a weak term beats two ordinary prefixes or a partial ID.
- Specified suffix typing, number boundaries and tie handling so all three engines highlight the same winning ID through a --review query.
- Kept Open and Closed separate, preserved draft-only filters and exact block-ID shortcuts, and tested Complete’s displayed order so Return targets the intended row.
- Clarified path resolution and run counts to avoid linking the same agent note to both a live task and an archive with the same basename.
- Required one fingerprinted agent cache and a fresh join before ranking so either task-marks landing order preserves historical IDs and agent-only edits.
- Corrected the JSON paths and tests for scoped Go To, Move, Pull-In offers and reason links because those searches do not all use ordinary completion candidates.
- Removed impossible task-row assertions for New ID and directed contract updates to the capture JSON and task picker references.
- Covered Obsidian’s separate prose term cache, successor row normalization, configured agent folder and metadata refresh to avoid stale or missing matches.
- Scoped the longer legacy title search to task fields so Refs and other fuzzy searches retain their existing limit.
- Added before-and-after checks for Closed and Open-first payloads, first paint, local filtering and previews because host estimates alone cannot establish Mac acceptance.
- Made Closed counts cache-only and session-bound, with an in-flight toggle test and a reusable index, so a miss cannot switch scope, publish stale counts or fetch twice.
- Raised closed_count to medium for the asynchronous cache, cancellation, toggle coordination and four-picker tests.
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-1aq.1.1](../agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md) | descendant | completed |
| [bob-cli-1aq.1.2](../agents/bbugyi200.apollo.bob-cli-1aq.1.2/README.md) | descendant | completed |
| [bob-cli-1aq.1.3](bbugyi200.apollo.bob-cli-1aq.1.3.md) (session · 5) | descendant | completed 5 |
| [bob-cli-1aq.1.4](bbugyi200.apollo.bob-cli-1aq.1.4.md) (session · 7) | descendant | completed 6, failed 1 |
| [bob-cli-1aq.1.land](../agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) | descendant | completed |
