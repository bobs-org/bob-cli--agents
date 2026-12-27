# Session: bob-cli-189

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [bob-cli-189](../users/bbugyi200/machines/apollo/hoods/bob-cli-189/README.md) / bob-cli-189

Owner: `bbugyi200.apollo` · Hood: `bob-cli-189` · Members: 4 · Bead: [bob-cli-189](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-189/README.md)

## Lineage

```mermaid
flowchart TD
  n0["bob-cli-189--gate [completed]"]
  n1["bob-cli-189--plan [completed]"]
  n0 --> n1
  n2["bob-cli-189--code [completed]"]
  n0 --> n2
  n3["bob-cli-189--review [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | bob-cli-189--gate | completed | gpt-6.3-astra / codex | 2026-12-27T16:29:37.894516+00:00 → 2026-12-27T16:32:16.392527+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-189--gate/chat.md) |
| <a id="member-plan"></a>plan | bob-cli-189--plan | completed | opus / claude | 2026-12-27T16:00:29.741864+00:00 → 2026-12-27T16:25:36.930606+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.bob-cli-189--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-189--plan/chat.md) |
| <a id="member-code"></a>code | bob-cli-189--code | completed | opus / claude | 2026-12-27T16:33:01.297588+00:00 → 2026-12-27T18:30:11.226021+00:00 | [1](../agents/bbugyi200.apollo.bob-cli-189--code/README.md#commits) | [Prompt](../agents/bbugyi200.apollo.bob-cli-189--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.bob-cli-189--code/chat.md) |
| <a id="member-review"></a>review | bob-cli-189--review | completed | gpt-6.3-astra / codex | 2026-12-27T16:16:45.829926+00:00 → 2026-12-27T16:25:36.930606+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.bob-cli-189--review/chat.md) |

## Commits

| Role | Repo | Commit | Subject | Committed |
|---|---|---|---|---|
| code | bob-cli | [`3cb1463`](https://github.com/bobs-org/bob-cli/commit/3cb1463aa02b016859a85aae6193823d867df8b6) | fix(install): recover from an interrupted build | 2026-12-27 13:29:20 EST |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: file, label: just install recovery patch, rescued from the first run, path: /home/bryan/.sase/artifacts/agents/gh\_bobs-org\_\_bob-cli/20261227105933/just\_install\_recovery-470be4f78945.patch, re… |
| review | `grill_notes` | \[Specified a stricter first-build check and regression test because a missing .fingerprint can leave damaged incremental files behind., Specified RUSTC\_WRAPPER= for cargo clean and a fake-Cargo asser… |

#### artifacts

**Role:** `plan`

```yaml
- kind: file
  label: just install recovery patch, rescued from the first run
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261227105933/just_install_recovery-470be4f78945.patch
  ref: file:explicit:7f95d77619db321791e7e56a
  source_path: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws12-261227_105933/art/just_install_recovery.patch
- kind: file
  label: just install interruption drill
  path: /home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261227105933/just_install_drill-bc1450a4936e.sh
  ref: file:explicit:9485292724ad5f2ee18a90d4
  source_path: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws12-261227_105933/art/just_install_drill.sh
```

#### grill_notes

**Role:** `review`

```yaml
- Specified a stricter first-build check and regression test because a missing .fingerprint can leave damaged incremental files behind.
- Specified RUSTC_WRAPPER= for cargo clean and a fake-Cargo assertion because Cargo 1.95 exited 101 with a failing wrapper and 0 with it cleared.
- Scoped the stamp guarantee to successive native installs because overlapping builds and target-specific fingerprints can escape the scan.
- Separated the earlier SIGTERM from the attached linker log and explained why the timing of the interrupted write matters.
- Clarified what the small drill proves, what the apollo dry run covers, and how to check the real binary because the stand-in has no third-party dependencies.
- Added audited artifact reads, a fresh drill directory and log checks so a stale path or unrelated failure cannot be mistaken for a missed kill.
- Required the five-file tree ID across any check handoff and put the return before finalization so missing work is caught before the bead closes.
```

Values are truncated for display; see each member's agent meta.json for the full values.
