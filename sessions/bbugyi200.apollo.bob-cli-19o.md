# Session: bob-cli-19o

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-19o](../users/bbugyi200/machines/apollo/hoods/bob-cli-19o/README.md) / bob-cli-19o

Owner: `bbugyi200.apollo` · Hood: `bob-cli-19o` · Members: 4 · Bead: [bob-cli-19o](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19o/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19o--mon [completed]"]
  n1["bob-cli-19o--review [completed]"]
  n0 --> n1
  n2["bob-cli-19o--gate [completed]"]
  n0 --> n2
  n3["bob-cli-19o--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-19o--mon | completed | gpt-6.3-astra / codex | 2026-12-28T21:17:50.750431+00:00 → 2026-12-28T21:28:23.816576+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19o--mon/chat.md) |
| <a id="member-review"></a>review | bob-cli-19o--review | completed | gpt-6.3-astra / codex | 2026-12-28T20:54:16.638782+00:00 → 2026-12-28T21:13:42.927338+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19o--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-19o--gate | completed | gpt-6.3-astra / codex | 2026-12-28T21:13:30.893355+00:00 → 2026-12-28T21:18:06.425779+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-19o--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19o--plan | completed | opus / claude | 2026-12-28T20:37:45.874616+00:00 → 2026-12-28T21:13:42.927338+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-19o--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-19o--plan/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Added missed album registry, CLI help, card, badge and export references so paths and labels change together., Specified shared config lookup and reserved inbox names to prevent the taskless hub fro… |

#### grill_notes

**Role:** `review`

```yaml
- Added missed album registry, CLI help, card, badge and export references so paths and labels change together.
- Specified shared config lookup and reserved inbox names to prevent the taskless hub from becoming a default write destination.
- Separated configured paths, parents and owners from stable JSON roles, IDs and codes used by Obsidian and Bob Mac Capture.
- Covered the separate shell completion entry point and named the three cache inputs so config-only changes cannot reuse stale facts.
- Corrected the old @root check because a routed task can recreate root.md, and kept album refusals from suggesting the taskless hub.
- Made plugin fixtures independent of the new CLI and kept live plugin deployment with Bryan under the vault restriction.
- Added mismatch rehearsals for both album schemas, track pages, record walks and capture because an invalid index can still leave walk edits.
- Delayed publishing chezmoi until the move syncs, with writer pauses, per-host checks and rollback to protect all three hosts.
- Extended the existing memory decision to route scopes because it explicitly excludes root.md, and identified stale glossary labels.
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-19o.1.1](bbugyi200.apollo.bob-cli-19o.1.1.md) (session · 6) | descendant | completed 4, failed 2 |
| [bob-cli-19o.1.2](../agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md) | descendant | completed |
| [bob-cli-19o.1.3](bbugyi200.apollo.bob-cli-19o.1.3.md) (session · 5) | descendant | completed 4, waiting 1 |
| [bob-cli-19o.1.land](../agents/bbugyi200.apollo.bob-cli-19o.1.land/README.md) | descendant | waiting |
