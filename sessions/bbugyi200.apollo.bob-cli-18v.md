# Session: bob-cli-18v

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-18v](../users/bbugyi200/machines/apollo/hoods/bob-cli-18v/README.md) / bob-cli-18v

Owner: `bbugyi200.apollo` · Hood: `bob-cli-18v` · Members: 6 · Bead: [bob-cli-18v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18v/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-18v--plan [completed]"]
  n1["bob-cli-18v--review [completed]"]
  n0 --> n1
  n2["bob-cli-18v--gate [completed]"]
  n0 --> n2
  n3["bob-cli-18v--1 [completed]"]
  n0 --> n3
  n4["bob-cli-18v--gate-0 [completed]"]
  n0 --> n4
  n5["bob-cli-18v--code [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-18v--plan | completed | opus / claude | 2026-12-27T16:33:58.204076+00:00 → 2026-12-27T16:54:15.366264+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-18v--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--plan/chat.md) |
| <a id="member-review"></a>review | bob-cli-18v--review | completed | gpt-6.3-astra / codex | 2026-12-27T16:45:46.583423+00:00 → 2026-12-27T16:54:15.366264+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-18v--gate | completed | gpt-6.3-astra / codex | 2026-12-27T16:58:01.532731+00:00 → 2026-12-27T16:59:38.620730+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--gate/chat.md) |
| <a id="member-1"></a>1 | bob-cli-18v--1 | completed | opus / claude | 2026-12-27T18:09:34.479996+00:00 → 2026-12-27T18:12:26.160582+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-18v--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--1/chat.md) |
| <a id="member-gate-0"></a>gate-0 | bob-cli-18v--gate-0 | completed | opus / claude | 2026-12-27T18:04:25.821666+00:00 → 2026-12-27T18:05:20.941630+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--gate-0/chat.md) |
| <a id="member-code"></a>code | bob-cli-18v--code | completed | opus / claude | 2026-12-27T17:06:25.463169+00:00 → 2026-12-27T18:00:52.497361+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-18v--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-18v--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-18v--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`6233c56`](https://github.com/bobs-org/bob-cli/commit/6233c56ed5dc5b1afc756d132ae102ad6e4520f3) | docs(dashboard): describe the Active projects view and Excluded files | 2026-12-27 12:59:25 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Corrected the cause of the 61 vs 50 mismatch because changing only the name still fails the filter guard, and cited the project contract for retiring waiting., Required a single raw view clause and… |

#### grill_notes

**Role:** `review`

```yaml
- Corrected the cause of the 61 vs 50 mismatch because changing only the name still fails the filter guard, and cited the project contract for retiring waiting.
- Required a single raw view clause and separate name, filter and nested-clause tests because the filter helper silently discards nested conditions.
- Kept positive alias coverage and expanded status, tooltip, cache and exclusion tests so a conflict-only fix cannot pass for either badge.
- Specified the fallback in both contracts because an unavailable Obsidian exclusion API can only be replaced by the existing conflict-path check.
- Added npm ci and pointed the plugin docs check at the edited bob-cli tree so it validates both changes together.
- Made the scratch test click the rendered badge and check the corrected embed because native bob query does not apply every Obsidian exclusion.
- Added the required startup smoke checks and pinned sync previews to guard against stale deployments and unrelated plugin removals.
- Clarified commit timing, failed and declined page outcomes, and partial-return evidence so the Mac can pull the fix and the coder reports only verified work.
```

Values are truncated for display; see each member's agent meta.json for the full values.
