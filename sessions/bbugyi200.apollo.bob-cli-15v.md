# Session: bob-cli-15v

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-15v](../users/bbugyi200/machines/apollo/hoods/bob-cli-15v/README.md) / bob-cli-15v

Owner: `bbugyi200.apollo` · Hood: `bob-cli-15v` · Members: 6 · Bead: [bob-cli-15v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15v/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-15v--gate [completed]"]
  n1["bob-cli-15v--mon [completed]"]
  n0 --> n1
  n2["bob-cli-15v--plan [completed]"]
  n0 --> n2
  n3["bob-cli-15v--review [completed]"]
  n0 --> n3
  n4["bob-cli-15v--code [completed]"]
  n0 --> n4
  n5["bob-cli-15v--1 [completed]"]
  n0 --> n5
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-15v--gate | completed | gpt-6.3-astra / codex | 2026-12-24T17:52:04.984934+00:00 → 2026-12-24T17:52:40.652654+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-15v--gate/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-15v--mon | completed | opus / claude | 2026-12-24T18:38:41.301678+00:00 → 2026-12-24T18:43:20.701487+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-15v--mon/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-15v--plan | completed | opus / claude | 2026-12-24T16:45:53.041152+00:00 → 2026-12-24T17:10:54.725264+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-15v--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-15v--plan/chat.md) |
| <a id="member-review"></a>review | bob-cli-15v--review | completed | gpt-6.3-astra / codex | 2026-12-24T17:04:03.885485+00:00 → 2026-12-24T17:10:54.725264+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-15v--review/chat.md) |
| <a id="member-code"></a>code | bob-cli-15v--code | completed | opus / claude | 2026-12-24T17:53:45.412786+00:00 → 2026-12-24T18:40:12.716131+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-15v--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-15v--code/chat.md) |
| <a id="member-1"></a>1 | bob-cli-15v--1 | completed | opus / claude | 2026-12-24T18:43:52.419526+00:00 → 2026-12-24T18:45:38.834705+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-15v--1/prompt.md) | — |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Specified the source path on the settle cursor and isolated callback failures because navigation needs both paths and a throw could repeat an applied edit., Required the real inbox commit in the reg… |

#### grill_notes

**Role:** `review`

```yaml
- Specified the source path on the settle cursor and isolated callback failures because navigation needs both paths and a throw could repeat an applied edit.
- Required the real inbox commit in the regression test and the post-move cursor with a zero-based destination because the move shifted the cursor and can succeed without a task edit.
- Covered failed daily writes explicitly because they bypass the route finish and must retain the settled inbox jump without moving or advancing.
- Kept the PRE/POST fix with a PRE-to-PENDING regression because Ctrl+O returned to the old line when the next row landed elsewhere.
- Accounted for the original walk landing in history and added a Ctrl+O/Ctrl+I round trip because dropping the stay cursor alone leaves a second stale entry.
- Pointed the hook at the existing recordJump and registered the export fragment in the plan because duplicate mixin methods fail and unlisted files are omitted.
- Clarified that Ctrl+Shift+M follows the moved task and Ctrl+O returns to the source, preserving the existing move behavior.
```

Values are truncated for display; see each member's agent meta.json for the full values.
