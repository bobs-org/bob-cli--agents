# Session: h0.f0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [h0](../users/bbugyi200/machines/apollo/hoods/h0/README.md) / h0.f0

Owner: `bbugyi200.apollo` · Hood: `h0` · Members: 6

## Lineage

```mermaid
flowchart TD
  n0["h0.f0--1 [completed]"]
  n1["h0.f0--gate [completed]"]
  n0 --> n1
  n2["h0.f0--mon-0 [active]"]
  n0 --> n2
  n3["h0.f0--code [completed]"]
  n0 --> n3
  n4["h0.f0--plan [completed]"]
  n0 --> n4
  n5["h0.f0--mon [failed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | h0.f0--1 | completed | gpt-6-luna / codex | 2026-12-01T19:06:41.166794+00:00 → 2026-12-01T19:13:13.083300+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h0.f0--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.h0.f0--1/chat.md) |
| <a id="member-gate"></a>gate | h0.f0--gate | completed | opus / claude | 2026-12-01T18:10:31.634334+00:00 → 2026-12-01T18:11:37.622754+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h0.f0--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | h0.f0--mon-0 | active | gpt-6-luna / codex | 2026-12-01T19:11:22.510371+00:00 | 0 | — | — |
| <a id="member-code"></a>code | h0.f0--code | completed | gpt-6-luna / codex | 2026-12-01T18:12:06.989330+00:00 → 2026-12-01T18:37:50.366158+00:00 | [1](../agents/bbugyi200.apollo.h0.f0--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.h0.f0--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.h0.f0--code/chat.md) |
| <a id="member-plan"></a>plan | h0.f0--plan | completed | opus / claude | 2026-12-01T18:01:16.014076+00:00 → 2026-12-01T18:10:05.285342+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.h0.f0--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.h0.f0--plan/chat.md) |
| <a id="member-mon"></a>mon | h0.f0--mon | failed | gpt-6-luna / codex | 2026-12-01T18:35:17.297666+00:00 → 2026-12-01T19:06:14.881127+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.h0.f0--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`d96ba06`](https://github.com/bobs-org/bob-cli/commit/d96ba06afab161874fa2a1d78699cc7e76ec9d59) | fix(refs): explain off-PATH xelatex | 2026-12-01 13:37:11 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| code | `artifacts` | \[{kind: markdown, label: bob-cli clippy failure during TeX path work, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261201131137/tmp-clippy-failure-report-a3d99945031c.md, ref: file… |

#### artifacts

**Role:** `code`

```yaml
- kind: markdown
  label: bob-cli clippy failure during TeX path work
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261201131137/tmp-clippy-failure-report-a3d99945031c.md
  ref: file:explicit:0f2dc43effedfc99c0d1b740
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/.tmp-clippy-failure-report.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [h0](../agents/bbugyi200.apollo.h0/README.md) | ancestor | completed |
