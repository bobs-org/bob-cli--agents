# Session: bob-cli-1b0

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [bob-cli-1b0](../users/bbugyi200/machines/athena/hoods/bob-cli-1b0/README.md) / bob-cli-1b0

Owner: `bbugyi200.athena` · Hood: `bob-cli-1b0` · Members: 11 · Bead: [bob-cli-1b0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b0/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-1b0--gate [completed]"]
  n1["bob-cli-1b0--2 [completed]"]
  n0 --> n1
  n2["bob-cli-1b0--plan [completed]"]
  n0 --> n2
  n3["bob-cli-1b0--3 [completed]"]
  n0 --> n3
  n4["bob-cli-1b0--1 [completed]"]
  n0 --> n4
  n5["bob-cli-1b0--mon [completed]"]
  n0 --> n5
  n6["bob-cli-1b0--mon-1 [completed]"]
  n0 --> n6
  n7["bob-cli-1b0--review [completed]"]
  n0 --> n7
  n8["bob-cli-1b0--mon-0 [failed]"]
  n0 --> n8
  n9["bob-cli-1b0--code [completed]"]
  n0 --> n9
  n10["bob-cli-1b0--mon-2 [active]"]
  n0 --> n10
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-1b0--gate | completed | gpt-6.3-astra / codex | 2026-12-31T01:15:10.473718+00:00 → 2026-12-31T01:15:51.860660+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--gate/chat.md) |
| <a id="member-2"></a>2 | bob-cli-1b0--2 | completed | opus / claude | 2026-12-31T08:09:18.106283+00:00 → 2026-12-31T08:29:27.226516+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1b0--2/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--2/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-1b0--plan | completed | opus / claude | 2026-12-31T00:51:53.432176+00:00 → 2026-12-31T01:14:25.174144+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1b0--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--plan/chat.md) |
| <a id="member-3"></a>3 | bob-cli-1b0--3 | completed | opus / claude | 2026-12-31T09:55:50.006254+00:00 → 2026-12-31T09:59:52.699337+00:00 | [1](../agents/bbugyi200.athena.bob-cli-1b0--3/README.md#commits) | [Prompt](../agents/bbugyi200.athena.bob-cli-1b0--3/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--3/chat.md) |
| <a id="member-1"></a>1 | bob-cli-1b0--1 | completed | opus / claude | 2026-12-31T06:02:57.605793+00:00 → 2026-12-31T06:15:53.852607+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1b0--1/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--1/chat.md) |
| <a id="member-mon"></a>mon | bob-cli-1b0--mon | completed | opus / claude | 2026-12-31T03:06:13.614404+00:00 → 2026-12-31T04:34:47.296389+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--mon/chat.md) |
| <a id="member-mon-1"></a>mon-1 | bob-cli-1b0--mon-1 | completed | opus / claude | 2026-12-31T08:28:42.082800+00:00 → 2026-12-31T09:55:41.465091+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--mon-1/chat.md) |
| <a id="member-review"></a>review | bob-cli-1b0--review | completed | gpt-6.3-astra / codex | 2026-12-31T01:03:48.054315+00:00 → 2026-12-31T01:14:25.174144+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--review/chat.md) |
| <a id="member-mon-0"></a>mon-0 | bob-cli-1b0--mon-0 | failed | opus / claude | 2026-12-31T06:15:14.783380+00:00 → 2026-12-31T07:20:51.613506+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--mon-0/chat.md) |
| <a id="member-code"></a>code | bob-cli-1b0--code | completed | opus / claude | 2026-12-31T01:17:01.903422+00:00 → 2026-12-31T03:06:54.610425+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.bob-cli-1b0--code/prompt.md) | [Chat](../agents/bbugyi200.athena.bob-cli-1b0--code/chat.md) |
| <a id="member-mon-2"></a>mon-2 | bob-cli-1b0--mon-2 | active | opus / claude | 2026-12-31T09:58:33.212477+00:00 | 0 | — | — |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| 3 | bob-cli | [`b36131f`](https://github.com/bobs-org/bob-cli/commit/b36131f9d2cca28b0c5f2cf19ab0c6c2b3a18cce) | feat(plan): list today's PDFs in bob plan -f json | 2026-12-31 04:59:01 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Planned support for schemas 2 and 3 in the Refs plan fetcher because it currently rejects bob’s schema 3. Schema 4 will test rejection., Specified direct child links, live snoozes and legacy tracker… |

#### grill_notes

**Role:** `review`

```yaml
- Planned support for schemas 2 and 3 in the Refs plan fetcher because it currently rejects bob’s schema 3. Schema 4 will test rejection.
- Specified direct child links, live snoozes and legacy trackers so nested notes, blocked snoozes and missing #task tags are handled correctly.
- Kept the reports choice and required checking reverse links against authored links because stale LINKED FROM or BLOCKS lines can point to unrelated PDFs.
- Defined time formats, ordering and duplicate winners so each PDF has a consistent position, caption and inspector explanation.
- Confined Daily to plan JSON and specified scan reuse to avoid extra work in capture and hooks.
- Added Bob’s configured time zone and separate loading, failure and unsupported states so the cache expires at the right midnight and an old cache cannot imply an old bob.
- Covered plan-only updates, scans, renames and both fetch orders so eligible rows appear without Return opening a neighbour after selection loss.
- Specified where to swallow repeat events and how to test the key window and Edit menu so Daily and Duplicate can safely share Command-D.
- Specified the refs-rank inputs, note paths and documentation so the result can be checked against the daily note even when titles repeat.
```

Values are truncated for display; see each member's agent meta.json for the full values.
