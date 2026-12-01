# Session: bob-cli-s8.8

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-s8](../users/bbugyi200/machines/apollo/hoods/bob-cli-s8/README.md) / bob-cli-s8.8

Owner: `bbugyi200.apollo` · Hood: `bob-cli-s8` · Members: 4 · Bead: [bob-cli-s8.8](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.8.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-s8.8--mon [active]"]
  n1["bob-cli-s8.8--code [completed]"]
  n0 --> n1
  n2["bob-cli-s8.8--gate [completed]"]
  n0 --> n2
  n3["bob-cli-s8.8--plan [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-s8.8--mon | active | gpt-6-luna / codex | 2026-12-01T04:03:13.100615+00:00 | 0 | — | — |
| <a id="member-code"></a>code | bob-cli-s8.8--code | completed | gpt-6-luna / codex | 2026-12-01T02:59:52.226395+00:00 → 2026-12-01T04:07:21.475455+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-s8.8--code/README.md#commits) | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.8--code/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-s8.8--gate | completed | gpt-6-astra / codex | 2026-12-01T02:59:08.416702+00:00 → 2026-12-01T02:59:15.627447+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.8--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-s8.8--plan | completed | gpt-6-astra / codex | 2026-12-01T02:53:04.375125+00:00 → 2026-12-01T04:07:21.475455+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-s8.8--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-s8.8--plan/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`eee521e`](https://github.com/bobs-org/bob-cli/commit/eee521e100369dd52541ef30a546b9b716b02736) | docs(periods): describe When chart rendering | 2026-11-30 23:05:11 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| code | `artifacts` | \[{kind: image, label: Period stats When: aligned week ribbons, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261130215924/period-strip-when-week-decd2ef4445c.png, ref: file:explicit… |

#### artifacts

**Role:** `code`

```yaml
- kind: image
  label: Period stats When: aligned week ribbons
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130215924/period-strip-when-week-decd2ef4445c.png
  ref: file:explicit:28b9ef15da9ca245ed58fd49
- kind: image
  label: Period stats When: quarter spans
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130215924/period-strip-when-quarter-f6f1314dc3f8.png
  ref: file:explicit:b22f270d6b193d52e9c2e151
- kind: image
  label: Period stats When: ISO-year spans
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130215924/period-strip-when-year-da6660fd022a.png
  ref: file:explicit:26d1f9cca91cfc5b48228632
- kind: image
  label: Period stats When: all-time spans
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130215924/period-strip-when-all-53e384e26298.png
  ref: file:explicit:3c555dc8eba0126d4ef45cea
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-s8.1](bbugyi200.apollo.bob-cli-s8.1.md) (session · 9) | bob-cli-s8 hood | completed 6, failed 3 |
| [bob-cli-s8.10](bbugyi200.apollo.bob-cli-s8.10.md) (session · 11) | bob-cli-s8 hood | completed 10, failed 1 |
| [bob-cli-s8.11](../agents/bbugyi200.apollo.bob-cli-s8.11/README.md) | bob-cli-s8 hood | completed |
| [bob-cli-s8.12](../agents/bbugyi200.apollo.bob-cli-s8.12/README.md) | bob-cli-s8 hood | waiting |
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
| [bob-cli-s8.9](../agents/bbugyi200.apollo.bob-cli-s8.9/README.md) | bob-cli-s8 hood | waiting |
| [bob-cli-s8.land](../agents/bbugyi200.apollo.bob-cli-s8.land/README.md) | bob-cli-s8 hood | waiting |
