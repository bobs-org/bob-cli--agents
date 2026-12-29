# Session: bob-cli-19p

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-19p](../users/bbugyi200/machines/athena/hoods/bob-cli-19p/README.md) / bob-cli-19p

Owner: `bbugyi200.athena` · Hood: `bob-cli-19p` · Members: 7 · Bead: [bob-cli-19p](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19p/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-19p--mon [completed]"]
  n1["bob-cli-19p--plan [completed]"]
  n0 --> n1
  n2["bob-cli-19p--1 [completed]"]
  n0 --> n2
  n3["bob-cli-19p--review [completed]"]
  n0 --> n3
  n4["bob-cli-19p--gate [completed]"]
  n0 --> n4
  n5["bob-cli-19p--mon-0 [active]"]
  n0 --> n5
  n6["bob-cli-19p--code [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-19p--mon | completed | opus / claude | 2026-12-29T14:24:34.881301+00:00 → 2026-12-29T15:16:01.769692+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19p--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-19p--plan | completed | opus / claude | 2026-12-29T03:48:21.899515+00:00 → 2026-12-29T04:08:04.889979+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19p--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19p--plan/chat.md) |
| <a id="member-1"></a>1 | bob-cli-19p--1 | completed | opus / claude | 2026-12-29T15:23:49.466174+00:00 → 2026-12-29T15:31:08.593178+00:00 | [1](../agents/bbugyi200.athena.bob-cli-19p--1/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-19p--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19p--1/chat.md) |
| <a id="member-review"></a>review | bob-cli-19p--review | completed | gpt-6.3-astra / codex | 2026-12-29T03:56:32.575835+00:00 → 2026-12-29T04:08:04.889979+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19p--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-19p--gate | completed | gpt-6.3-astra / codex | 2026-12-29T11:23:25.607846+00:00 → 2026-12-29T11:29:24.833462+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-19p--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-19p--mon-0 | active | opus / claude | 2026-12-29T15:29:26.677290+00:00 | 0 | — | — |
| <a id="member-code"></a>code | bob-cli-19p--code | completed | opus / claude | 2026-12-29T11:40:50.739399+00:00 → 2026-12-29T14:25:32.104793+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-19p--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-19p--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 1 | bob-cli | [`24a0c6e`](https://github.com/bobs-org/bob-cli/commit/24a0c6e2bac7a19976c157cfffb36d20f4842359) | fix(capture): complete markers before an inline recipe | 2026-12-29 10:29:58 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Kept draft splitting, row and drawer ownership, colon intent and whole-item checks aware of recipes because blanking first can invent a list header, misroute a row ID or disable a later task pick.,… |

#### grill_notes

**Role:** `review`

```yaml
- Kept draft splitting, row and drawer ownership, colon intent and whole-item checks aware of recipes because blanking first can invent a list header, misroute a row ID or disable a later task pick.
- Required drawer and section continuations to use the bounded token end because an unfinished quote can move the recipe onto a new nested line even when the replacement is capped.
- Extended range checks to early answer and record menus because they bypass the marker path and a record field edit can consume a recipe on another line.
- Specified selectable task, type and record fixtures and positive controls so empty menus cannot pass the acceptance and duplicate-recipe tests.
- Added route checks, quoted label and nested ID cases, and both Mac task-link cursor positions to catch incorrect destinations, polluted suggestions and recipe changes after acceptance.
- Cited the governing bullet, directive and tag decisions and added relation-label, field-key and tag-chain benchmarks to cover those completion paths.
```

Values are truncated for display; see each member's agent meta.json for the full values.
