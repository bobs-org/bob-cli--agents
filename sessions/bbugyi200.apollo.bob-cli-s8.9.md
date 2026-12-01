# Session: bob-cli-s8.9

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s8](../users/bbugyi200/machines/apollo/hoods/bob-cli-s8/README.md) / bob-cli-s8.9

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s8` · Members: 3 · Bead: [bob-cli-s8.9](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.9.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s8.9--code [completed]"]
  n1["bob-cli-s8.9--plan [completed]"]
  n0 --> n1
  n2["bob-cli-s8.9--gate [completed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-code"></a>code | bob-cli-s8.9--code | completed | grok-4.6 / grok | 2026-12-01T07:29:09.985306+00:00 → 2026-12-01T08:32:59.910890+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s8.9--code/README.md#commits) | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.9--code/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s8.9--plan | completed | gpt-6-astra / codex | 2026-12-01T07:20:14.161782+00:00 → 2026-12-01T08:32:59.910890+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.9--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.9--plan/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-s8.9--gate | completed | gpt-6-astra / codex | 2026-12-01T07:28:19.379015+00:00 → 2026-12-01T07:28:27.463673+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.9--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`010db0c`](https://github.com/bobs-org/bob-cli/commit/010db0c797d9615428c95537cf3fa50104d51ceb) | docs(stats): document Gap Time span family in Obsidian Stats | 2026-12-01 03:29:40 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| code | `artifacts` | \[{kind: image, label: Stats Gap Time span-bar preview, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261201022834/stats-span-coverage-a7c1c0860d3b.png, ref: file:explicit:765b1b14dd… |

#### artifacts

**Role:** `code`

```yaml
- kind: image
  label: Stats Gap Time span-bar preview
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261201022834/stats-span-coverage-a7c1c0860d3b.png
  ref: file:explicit:765b1b14dd6f6a5a4b0d5ee6
  source_path: /tmp/bob-stats-preview/stats-span-coverage.png
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s8.1](bbugyi200.apollo.bob-cli-s8.1.md) (session · 9) | bob-cli-s8 hood | completed 6, failed 3 |
| [bob-cli-s8.10](bbugyi200.apollo.bob-cli-s8.10.md) (session · 11) | bob-cli-s8 hood | completed 10, failed 1 |
| [bob-cli-s8.11](../agents/bbugyi200.apollo.bob-cli-s8.11/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.12](../agents/bbugyi200.apollo.bob-cli-s8.12/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.2](../agents/bbugyi200.apollo.bob-cli-s8.2/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3](bbugyi200.apollo.bob-cli-s8.3.md) (session · 3) | bob-cli-s8 hood | active 1, completed 2 |
| [bob-cli-s8.3.1.1](../agents/bbugyi200.apollo.bob-cli-s8.3.1.1/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.2](../agents/bbugyi200.apollo.bob-cli-s8.3.1.2/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.3](../agents/bbugyi200.apollo.bob-cli-s8.3.1.3/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.4](../agents/bbugyi200.apollo.bob-cli-s8.3.1.4/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.3.1.land](bbugyi200.apollo.bob-cli-s8.3.1.land.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.4](bbugyi200.apollo.bob-cli-s8.4.md) (session · 5) | bob-cli-s8 hood | completed 4, failed 1 |
| [bob-cli-s8.5](bbugyi200.apollo.bob-cli-s8.5.md) (session · 3) | bob-cli-s8 hood | completed 2, failed 1 |
| [bob-cli-s8.6](bbugyi200.apollo.bob-cli-s8.6.md) (session · 17) | bob-cli-s8 hood | completed 12, failed 5 |
| [bob-cli-s8.7](bbugyi200.apollo.bob-cli-s8.7.md) (session · 3) | bob-cli-s8 hood | completed 3 |
| [bob-cli-s8.8](bbugyi200.apollo.bob-cli-s8.8.md) (session · 17) | bob-cli-s8 hood | completed 10, failed 7 |
| [bob-cli-s8.land](bbugyi200.apollo.bob-cli-s8.land.md) (session · 2) | bob-cli-s8 hood | active 1, completed 1 |
