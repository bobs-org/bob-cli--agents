# Session: bob-cli-1av

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-1av](../users/bbugyi200/machines/apollo/hoods/bob-cli-1av/README.md) / bob-cli-1av

Owner: `bbugyi200.apollo` · Hood: `bob-cli-1av` · Members: 10 · Bead: [bob-cli-1av](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1av/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1av--plan [completed]"]
  n1["bob-cli-1av--code [completed]"]
  n0 --> n1
  n2["bob-cli-1av--2 [completed]"]
  n0 --> n2
  n3["bob-cli-1av--review [completed]"]
  n0 --> n3
  n4["bob-cli-1av--gate [completed]"]
  n0 --> n4
  n5["bob-cli-1av--mon-0 [failed]"]
  n0 --> n5
  n6["bob-cli-1av--mon-1 [completed]"]
  n0 --> n6
  n7["bob-cli-1av--3 [completed]"]
  n0 --> n7
  n8["bob-cli-1av--1 [completed]"]
  n0 --> n8
  n9["bob-cli-1av--mon [failed]"]
  n0 --> n9
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | bob-cli-1av--plan | completed | opus / claude | 2026-12-30T13:50:41.916077+00:00 → 2026-12-30T14:37:49.460965+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1av--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-1av--code | completed | gemini-4-neon-xhigh / agy | 2026-12-30T15:50:37.511235+00:00 → 2026-12-30T16:14:12.968604+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1av--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--code/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1av--2 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T18:34:00.881094+00:00 → 2026-12-30T18:41:44.615479+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1av--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--2/chat.md) |
| <a id="member-review"></a>review | bob-cli-1av--review | completed | gpt-6.3-astra / codex | 2026-12-30T14:29:50.146332+00:00 → 2026-12-30T14:37:49.460965+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-1av--gate | completed | gpt-6.3-astra / codex | 2026-12-30T14:37:41.843041+00:00 → 2026-12-30T14:39:21.948058+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1av--mon-0 | failed | gemini-4-neon-xhigh / agy | 2026-12-30T16:48:38.519999+00:00 → 2026-12-30T18:17:42.985327+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--mon-0/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-1av--mon-1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T18:40:22.466516+00:00 → 2026-12-30T19:31:42.552412+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--mon-1/chat.md) |
| <a id="member-3"></a>3 | bob-cli-1av--3 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T19:45:26.941192+00:00 → 2026-12-30T19:51:16.935289+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-1av--3/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-1av--3/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--3/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1av--1 | completed | gemini-4-neon-xhigh / agy | 2026-12-30T16:43:50.562391+00:00 → 2026-12-30T16:50:09.046222+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-1av--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1av--mon | failed | gemini-4-neon-xhigh / agy | 2026-12-30T16:12:22.059730+00:00 → 2026-12-30T16:38:57.772027+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-1av--mon/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`00fa916`](https://github.com/bobs-org/bob-cli/commit/00fa9166f81220049f08bc63577330c0c9f72fc2) | fix(capture): open %sase: lead after %o:a in every bulk item | 2026-12-30 14:50:09 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Clarified both checks in the shared proof and limited the @@route diagnosis to tasks that inherit their route., Kept all pending needs together when a recipe is unfinished so a missing tag, type or… |

#### grill_notes

**Role:** `review`

```yaml
- Clarified both checks in the shared proof and limited the @@route diagnosis to tasks that inherit their route.
- Kept all pending needs together when a recipe is unfinished so a missing tag, type or relation cannot make the shortcut expand early. Standalone cases stay with bob-cli-1ay.
- Added mixed-need refusals, dependency ordering and a bare % menu check to catch regressions in both completion and rewrite.
- Added the video’s #question and @route:id menu case because the dry run uses a different task mode.
- Specified @work^id versus standalone ^id under @@work and per-item preview assertions so a misrouted task or swapped recipe fails the test.
- Clarified the Mac stored-recipe guard and added a valid %sase! case to verify that the tag can expand without inserting another recipe.
- Flagged the conflicting no-lead sentence in Tag expansion and cited the decisions governing the route, target, dependency and machine cases.
- Distinguished estimated timings from release measurements and made the benchmark command and p95 criteria explicit so the coder can verify the affected path.
```

Values are truncated for display; see each member's agent meta.json for the full values.
