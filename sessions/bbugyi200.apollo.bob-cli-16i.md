# Session: bob-cli-16i

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-16i](../users/bbugyi200/machines/apollo/hoods/bob-cli-16i/README.md) / bob-cli-16i

Owner: `bbugyi200.apollo` · Hood: `bob-cli-16i` · Members: 5 · Bead: [bob-cli-16i](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16i/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-16i--plan [completed]"]
  n1["bob-cli-16i--gate [completed]"]
  n0 --> n1
  n2["bob-cli-16i--mon [active]"]
  n0 --> n2
  n3["bob-cli-16i--code [completed]"]
  n0 --> n3
  n4["bob-cli-16i--review [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-16i--plan | completed | opus / claude | 2026-12-25T12:48:04.675492+00:00 → 2026-12-25T13:05:05.894434+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-16i--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-16i--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-16i--gate | completed | gpt-6.3-astra / codex | 2026-12-25T13:05:31.218188+00:00 → 2026-12-25T13:06:29.407790+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-16i--gate/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-16i--mon | active | gpt-6-luna / codex | 2026-12-25T13:44:41.530952+00:00 | 0 | — | — |
| <a id="member-code"></a>code | bob-cli-16i--code | completed | gpt-6-luna / codex | 2026-12-25T13:07:04.072534+00:00 → 2026-12-25T13:47:34.387486+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-16i--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-16i--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-16i--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-16i--review | completed | gpt-6.3-astra / codex | 2026-12-25T12:56:20.517865+00:00 → 2026-12-25T13:05:05.894434+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-16i--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`919c2e0`](https://github.com/bobs-org/bob-cli/commit/919c2e0fb1e0732cafa54fba759e9487f1a08bd4) | docs(conflicts): specify task link copy behavior | 2026-12-25 08:46:02 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Recorded synthetic reproductions of extra relation, mention and Blocks CURRENT rows and a copy winning an ID lookup, distinct from the real BLOCKS example., Kept task objects and cached both filter… |

#### grill_notes

**Role:** `review`

```yaml
- Recorded synthetic reproductions of extra relation, mention and Blocks CURRENT rows and a copy winning an ID lookup, distinct from the real BLOCKS example.
- Kept task objects and cached both filter outcomes for fast repeated reads, with cache-update invalidation because Tasks can refill the same array without changing its length.
- Added relation checks for queued renames, direct mention scans and metadata-only targets because all three can bypass the initial file filter.
- Added the Reading view Depends-On guard and tests for intact labels and links because that renderer bypasses the Live Preview line model.
- Required the real freshness memo in the frees-mark regression because the existing test helper bypasses the shared task filter.
- Clarified navigation tests for CURRENT, RESULTS, empty Warm caches and fallback scans because excluding every copy buffer would lose the latest owner text during refresh.
- Added npm run docs:gen after version bumps because test and validation check the generated plugin inventory.
- Flagged a separate block-id-prompt write risk for follow-up because a read-only fixture planned a prerequisite promotion in a saved copy.
```

Values are truncated for display; see each member's agent meta.json for the full values.
