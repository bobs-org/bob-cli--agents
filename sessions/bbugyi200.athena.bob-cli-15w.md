# Session: bob-cli-15w

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-15w](../users/bbugyi200/machines/athena/hoods/bob-cli-15w/README.md) / bob-cli-15w

Owner: `bbugyi200.athena` · Hood: `bob-cli-15w` · Members: 10 · Bead: [bob-cli-15w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15w/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-15w--mon [completed]"]
  n1["bob-cli-15w--1 [completed]"]
  n0 --> n1
  n2["bob-cli-15w--3 [active]"]
  n0 --> n2
  n3["bob-cli-15w--plan [completed]"]
  n0 --> n3
  n4["bob-cli-15w--gate-0 [completed]"]
  n0 --> n4
  n5["bob-cli-15w--gate [completed]"]
  n0 --> n5
  n6["bob-cli-15w--2 [completed]"]
  n0 --> n6
  n7["bob-cli-15w--mon-0 [completed]"]
  n0 --> n7
  n8["bob-cli-15w--code [completed]"]
  n0 --> n8
  n9["bob-cli-15w--review [completed]"]
  n0 --> n9
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-mon"></a>mon | bob-cli-15w--mon | completed | opus / claude | 2026-12-24T17:59:35.389187+00:00 → 2026-12-25T01:51:51.019007+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-15w--mon/chat.md) |
| <a id="member-1"></a>1 | bob-cli-15w--1 | completed | opus / claude | 2026-12-25T01:51:50.556465+00:00 → 2026-12-25T01:57:48.996508+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-15w--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-15w--1/chat.md) |
| <a id="member-3"></a>3 | bob-cli-15w--3 | active | opus / claude | 2026-12-25T13:54:25.390233+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-15w--3/prompt.md) | — |
| <a id="member-plan"></a>plan | bob-cli-15w--plan | completed | opus / claude | 2026-12-24T16:56:03.479531+00:00 → 2026-12-24T17:19:17.375414+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-15w--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-15w--plan/chat.md) |
| <a id="member-gate-0"></a>gate-0 | bob-cli-15w--gate-0 | completed | opus / claude | 2026-12-25T12:24:32.251436+00:00 → 2026-12-25T12:24:57.378319+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-15w--gate-0/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-15w--gate | completed | gpt-6.3-astra / codex | 2026-12-24T17:51:43.986321+00:00 → 2026-12-24T17:52:18.774893+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-15w--gate/chat.md) |
| <a id="member-2"></a>2 | bob-cli-15w--2 | completed | opus / claude | 2026-12-25T12:26:06.354253+00:00 → 2026-12-25T13:52:35.882672+00:00 | [1](../agents/bbugyi200.athena.bob-cli-15w--2/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-15w--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-15w--2/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-15w--mon-0 | completed | opus / claude | 2026-12-25T13:48:04.038923+00:00 → 2026-12-25T13:54:00.666683+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-15w--mon-0/chat.md) |
| <a id="member-code"></a>code | bob-cli-15w--code | completed | opus / claude | 2026-12-24T17:54:54.559179+00:00 → 2026-12-24T18:00:15.618211+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-15w--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-15w--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-15w--review | completed | gpt-6.3-astra / codex | 2026-12-24T17:07:23.879082+00:00 → 2026-12-24T17:19:17.375414+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-15w--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 2 | bob-cli | [`dee17a7`](https://github.com/bobs-org/bob-cli/commit/dee17a707b2cce4fad728f58cbb4639bb18b2d08) | docs(gkeep): use fleet in the Keep agent examples | 2026-12-25 08:48:44 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Kept the new Fleet registration and cited the scheduler code that builds GitHub targets from the project key., Moved publication before disable because agent sync skips disabled projects, and requir… |

#### grill_notes

**Role:** `review`

```yaml
- Kept the new Fleet registration and cited the scheduler code that builds GitHub targets from the project key.
- Moved publication before disable because agent sync skips disabled projects, and required both hosts to drain before any rename.
- Added the required --stale cleanup flag and protected remaining Git borrowers so moving the primary cannot break them.
- Included the two sidecars outside each checkout, checked all six GitHub IDs and added recovery steps for partial renames.
- Moved the apollo collision check ahead of registration and included the optional alias in both project previews.
- Scoped the prefix change to one locked Fleet store and verified its publication on both hosts because bead sync only stages files.
- Added missed host and chezmoi references and corrected Keep recipe examples because a note stem and an alias route differently.
- Deferred edits until after cutover and required landed revisions on both hosts before deployment to avoid stale alert plans.
- Kept vault writes behind a human decision and moved the paste-ready draft to the final reply because the bead return has short fields.
```

Values are truncated for display; see each member's agent meta.json for the full values.
