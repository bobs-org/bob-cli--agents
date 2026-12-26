# Session: bob-cli-17o

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-17o](../users/bbugyi200/machines/athena/hoods/bob-cli-17o/README.md) / bob-cli-17o

Owner: `bbugyi200.athena` · Hood: `bob-cli-17o` · Members: 4 · Bead: [bob-cli-17o](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17o/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-17o--review [completed]"]
  n1["bob-cli-17o--gate [completed]"]
  n0 --> n1
  n2["bob-cli-17o--plan [completed]"]
  n0 --> n2
  n3["bob-cli-17o--code [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | bob-cli-17o--review | completed | gpt-6.3-astra / codex | 2026-12-26T11:32:46.725063+00:00 → 2026-12-26T11:41:58.885469+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-17o--review/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-17o--gate | completed | gpt-6.3-astra / codex | 2026-12-26T11:59:07.322511+00:00 → 2026-12-26T11:59:37.894182+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-17o--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-17o--plan | completed | opus / claude | 2026-12-26T11:21:06.563977+00:00 → 2026-12-26T11:41:58.885469+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-17o--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-17o--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-17o--code | completed | opus / claude | 2026-12-26T12:00:08.615939+00:00 → 2026-12-26T13:07:33.863675+00:00 | [1](../agents/bbugyi200.athena.bob-cli-17o--code/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-17o--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-17o--code/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`aff9c56`](https://github.com/bobs-org/bob-cli/commit/aff9c567e51376298385924efe24baa03a98e1cf) | docs(freshness): describe when every due keep asks for its reason | 2026-12-26 08:06:21 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Required the walk resolver to confirm a moved row against the live source note at all four matcher calls because a single cached row can otherwise count two identical live lines., Kept writes on the… |

#### grill_notes

**Role:** `review`

```yaml
- Required the walk resolver to confirm a moved row against the live source note at all four matcher calls because a single cached row can otherwise count two identical live lines.
- Kept writes on the live editor line and guarded card reopen because a different task can move into the original position while the card is open.
- Added duplicate-line and repeated Task Link cases to distinguish unique moves from ambiguous matches and prevent double counting.
- Specified the reported Ctrl+Alt+F regression with a shifted Next task at two keeps so the test must open the card and commit Step or Stay exactly once with stale and refreshed queues.
- Kept first_keep defaulted to count and clarified its cost, exclusions and quiet branch because the walk treats unstamped lane tasks as due and they account for 32 of 40 silent keeps outside NEW.
- Clarified how unreadable dates, same-day repeats and Today links affect first keeps, and added gesture coverage for both WIP and Next because the helper alone cannot prove a prompt opened.
- Separated JavaScript-only examples from shared vectors and pointed the docs check at the edited CLI checkout so it verifies the proposed contract with the plugin docs.
```

Values are truncated for display; see each member's agent meta.json for the full values.
