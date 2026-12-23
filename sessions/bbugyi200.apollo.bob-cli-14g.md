# Session: bob-cli-14g

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-14g](../users/bbugyi200/machines/apollo/hoods/bob-cli-14g/README.md) / bob-cli-14g

Owner: `bbugyi200.apollo` · Hood: `bob-cli-14g` · Members: 9 · Bead: [bob-cli-14g](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14g/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-14g--1 [completed]"]
  n1["bob-cli-14g--code [completed]"]
  n0 --> n1
  n2["bob-cli-14g--2 [completed]"]
  n0 --> n2
  n3["bob-cli-14g--plan [completed]"]
  n0 --> n3
  n4["bob-cli-14g--mon [failed]"]
  n0 --> n4
  n5["bob-cli-14g--mon-1 [active]"]
  n0 --> n5
  n6["bob-cli-14g--mon-0 [completed]"]
  n0 --> n6
  n7["bob-cli-14g--gate [completed]"]
  n0 --> n7
  n8["bob-cli-14g--review [completed]"]
  n0 --> n8
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | bob-cli-14g--1 | completed | opus / claude | 2026-12-23T16:22:15.518492+00:00 → 2026-12-23T16:39:01.738743+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-14g--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--1/chat.md) |
| <a id="member-code"></a>code | bob-cli-14g--code | completed | opus / claude | 2026-12-23T14:07:12.948850+00:00 → 2026-12-23T15:27:13.587723+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-14g--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-14g--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--code/chat.md) |
| <a id="member-2"></a>2 | bob-cli-14g--2 | completed | opus / claude | 2026-12-23T18:07:18.151302+00:00 → 2026-12-23T18:28:05.849684+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-14g--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--2/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-14g--plan | completed | opus / claude | 2026-12-23T13:49:50.466589+00:00 → 2026-12-23T14:05:21.044802+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-14g--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--plan/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-14g--mon | failed | opus / claude | 2026-12-23T15:25:03.527366+00:00 → 2026-12-23T16:16:19.385087+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--mon/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-14g--mon-1 | active | opus / claude | 2026-12-23T18:26:24.924691+00:00 | 0 | — | — |
| <a id="member-mon-0"></a>mon-0 | bob-cli-14g--mon-0 | completed | opus / claude | 2026-12-23T16:38:20.886147+00:00 → 2026-12-23T18:07:18.129257+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--mon-0/chat.md) |
| <a id="member-gate"></a>gate | bob-cli-14g--gate | completed | gpt-6.3-astra / codex | 2026-12-23T14:06:03.172761+00:00 → 2026-12-23T14:06:37.169012+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--gate/chat.md) |
| <a id="member-review"></a>review | bob-cli-14g--review | completed | gpt-6.3-astra / codex | 2026-12-23T13:55:58.724959+00:00 → 2026-12-23T14:05:21.044802+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-14g--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`ef2a412`](https://github.com/bobs-org/bob-cli/commit/ef2a412b5c0d2673197acb732f5813fed5fcee47) | feat(walks): report the Gmail envelope counts Obsidian shows | 2026-12-23 10:26:00 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Distinguished failed requests from successful reports with unavailable Gmail data because only a request failure preserves the last good same-day pills., Specified the raw #task token and case-insen… |

#### grill_notes

**Role:** `review`

```yaml
- Distinguished failed requests from successful reports with unavailable Gmail data because only a request failure preserves the last good same-day pills.
- Specified the raw #task token and case-insensitive #hide substring checks because the index strips the global filter and Obsidian also excludes hidden subtags on replies.
- Added read-only coverage for alternate task markers and numbered link-only children because Obsidian counts them and the sync parser misses them.
- Passed the classified RowMail to the wording helper because the review evaluator leaves mail empty for replies outside GMAIL.
- Used final review ranks for due lines and a fresh Obsidian memo for comparison because grouping and remembered note positions affect order.
- Documented the nested daily-note path discrepancy because the plugin matches a suffix and Rust requires a root-level year folder.
- Pinned the GI test clock and specified the mock mail, frontmatter, Today and Snoozed inputs because the existing harness does not populate them from vault Markdown.
- Updated the human line-order check and both legacy golden comparison sites because the new output would fail exact comparisons.
- Moved the plugin comparison before bob-cli lands and kept the plugin tests-only because the original mismatch instruction could change the live pill.
- Removed the planned group-header copy change because the fit planner preserves the title row directly.
- Reused the busiest-row test at 704 and 564 usable points because panel widths include outer and inner padding.
- Added npm ci and the Mac docs check because the linked repositories require them.
```

Values are truncated for display; see each member's agent meta.json for the full values.
