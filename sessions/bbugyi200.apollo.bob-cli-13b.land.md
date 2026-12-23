# Session: bob-cli-13b.land

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-13b](../users/bbugyi200/machines/apollo/hoods/bob-cli-13b/README.md) / bob-cli-13b.land

Owner: `bbugyi200.apollo` · Hood: `bob-cli-13b` · Members: 6 · Bead: [bob-cli-13b](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-13b.land--mon-0 [active]"]
  n1["bob-cli-13b.land--plan [completed]"]
  n0 --> n1
  n2["bob-cli-13b.land--mon [completed]"]
  n0 --> n2
  n3["bob-cli-13b.land--1 [completed]"]
  n0 --> n3
  n4["bob-cli-13b.land--gate [completed]"]
  n0 --> n4
  n5["bob-cli-13b.land--code [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon-0"></a>mon-0 | bob-cli-13b.land--mon-0 | active | opus / claude | 2026-12-23T15:52:28.913326+00:00 | 0 | — | — |
| <a id="member-plan"></a>plan | bob-cli-13b.land--plan | completed | gpt-6.3-astra / codex | 2026-12-23T12:22:05.194728+00:00 → 2026-12-23T13:52:05.668779+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.land--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.land--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-13b.land--mon | completed | opus / claude | 2026-12-23T13:51:23.222294+00:00 → 2026-12-23T15:51:51.092522+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.land--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-13b.land--1 | completed | opus / claude | 2026-12-23T15:51:50.591682+00:00 → 2026-12-23T15:54:46.088831+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-13b.land--1/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-13b.land--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.land--1/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-13b.land--gate | completed | gpt-6.3-astra / codex | 2026-12-23T13:01:36.782475+00:00 → 2026-12-23T13:01:48.308888+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.land--gate/chat.md) |
| <a id="member-code"></a>code | bob-cli-13b.land--code | completed | opus / claude | 2026-12-23T13:02:53.619419+00:00 → 2026-12-23T13:52:05.668779+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-13b.land--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`b4d68bf`](https://github.com/bobs-org/bob-cli/commit/b4d68bf2f2d0985c9271df6cb67113a7080a7055) | fix(ci): keep looking for a new Mac check's runs before deleting its branch | 2026-12-23 10:53:04 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: markdown, label: Mac gate cleanup reproduction and Mac test failures, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261222132653/verification-7958f36e155c.md, ref: file:expl… |

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: Mac gate cleanup reproduction and Mac test failures
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261222132653/verification-7958f36e155c.md
  ref: file:explicit:002e2194a767bd5691760aa7
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/.git/land13b/verification.md
- kind: markdown
  label: Mac Capture CI waits for all 20 landings during bob-cli-13b
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261222132653/landings-232810b2436e.md
  ref: file:explicit:b135701da5158b0409352cb2
  source_path: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/.git/land13b/landings.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [bob-cli-13b.1](bbugyi200.apollo.bob-cli-13b.1.md) (session · 7) | bob-cli-13b hood | completed 5, failed 2 |
| [bob-cli-13b.2](bbugyi200.apollo.bob-cli-13b.2.md) (session · 5) | bob-cli-13b hood | completed 3, failed 2 |
| [bob-cli-13b.3](bbugyi200.apollo.bob-cli-13b.3.md) (session · 5) | bob-cli-13b hood | completed 5 |
| [bob-cli-13b.4](bbugyi200.apollo.bob-cli-13b.4.md) (session · 5) | bob-cli-13b hood | completed 4, failed 1 |
