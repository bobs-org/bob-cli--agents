# Session: bob-cli-1ag

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1ag](../users/bbugyi200/machines/apollo/hoods/bob-cli-1ag/README.md) / bob-cli-1ag

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1ag` · Members: 4 · Bead: [bob-cli-1ag](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ag/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1ag--plan [completed]"]
  n1["bob-cli-1ag--code [active]"]
  n0 --> n1
  n2["bob-cli-1ag--review [completed]"]
  n0 --> n2
  n3["bob-cli-1ag--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1ag--plan | completed | opus / claude | 2026-12-29T20:42:17.220207+00:00 → 2026-12-29T20:56:00.056345+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ag--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1ag--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-1ag--code | active | opus / claude | 2026-12-29T21:05:55.682122+00:00 | [3](../agents/bbugyi200.apollo.bob-cli-1ag--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-1ag--code/prompt.md) | — |
| <a id="member-review"></a>review | bob-cli-1ag--review | completed | gpt-6.3-astra / codex | 2026-12-29T20:48:47.294289+00:00 → 2026-12-29T20:56:00.056345+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ag--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1ag--gate | completed | gpt-6.3-astra / codex | 2026-12-29T21:03:21.566453+00:00 → 2026-12-29T21:04:06.880150+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1ag--gate/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`fafcad7`](https://github.com/bobs-org/bob-cli/commit/fafcad70bd6a0afeda9576828bda7604b76d4773) | docs(memory): add Standing Task to the glossary | 2026-12-29 17:28:15 EST |
| code | bob-cli | [`6cb74a0`](https://github.com/bobs-org/bob-cli/commit/6cb74a09ab6a4644953873ea954db1c86863db2a) | feat(capture): turn a buffered task into a verified capture draft | 2026-12-29 19:06:06 EST |
| code | bob-cli | [`570151c`](https://github.com/bobs-org/bob-cli/commit/570151c02fa2c65426683dfaaaf4ed3a8c2c12cf) | feat(freshness): stop REVIEW tasks from decaying | 2026-12-29 21:17:41 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Quoted the YAML title because the parser dropped the trailing ## as a comment., Corrected the block ID explanation because only gkeep sync mints one during handoff., Distinguished typed macros from… |

#### grill_notes

**Role:** `review`

```yaml
- Quoted the YAML title because the parser dropped the trailing ## as a comment.
- Corrected the block ID explanation because only gkeep sync mints one during handoff.
- Distinguished typed macros from label deduplication because the splitter keeps repeated typed macros in order.
- Documented the +alias exceptions because an explicit +project or matching sase_project already supplies the project.
- Limited the unchanged-split claim to the example because inserting ## beside prose can change which tags count.
- Clarified both machine choices and their effect on sync because writing a default pins it even if agents.writer later changes.
- Specified writer slug normalization and a Lab.Home test because name_of can return an unmatched hostname and written_as rejects dots.
- Clarified route JSON and its tests because a draft can change the task title and report machine null even when the fence names the writer.
- Added label-only URL coverage for both choices because a tag problem can otherwise let a bare URL bypass its warning task and become a clip.
- Flagged the existing label test for the opt-in branch because its #plan label becomes a double_hash error once a recipe exists.
- Added separate-line and conflict cases because a macro on another line must not trigger a split and only an unclear ## should flag these problems for sync.
- Switched the planned nothing_is_lost guard to has_recipe because drafts also move words out of the task.
- Isolated the route test config because the host writer could change its expected bare fence.
- Specified a seeded sase.md and preview comparison because the pull fixture lacks the screenshot project and would otherwise test unknown_project.
- Added the draft List cell and apart rule to the docs checklist because an explicit machine can appear without an agent.
- Required the phone guide to mention removing the Keep label # because it can still request an agent after the typed ## is gone.
- Moved docs generation after decision edits because docs-check verifies the generated decisions page.
```

Values are truncated for display; see each member's agent meta.json for the full values.
