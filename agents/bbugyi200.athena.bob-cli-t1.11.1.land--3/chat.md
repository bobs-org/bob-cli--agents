# Chat History - ace-run (bob-cli-t1.11.1.land--3)

- **TIMESTAMP:** 2026-12-03 01:13:40 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** bob-cli-t1.11.1.land--3

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: 93ahee4ht5pc
Inspect with: sase monitor show 93ahee4ht5pc
Monitor turn: bob-cli-t1.11.1.land--mon-2
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_19/sase/repos/linked/bob-mac-capture

Command:

```sh
python3 Scripts/macos-ci-check
```

Reason:

Re-run macos-ci-check after relation-flip, rename latest-wins, and default dry-run delay fixes

Next action:

Finish capture presentation closeout for plan:202612/capture_presentation_closeout.md after this macos-ci-check.

You inherit the conversation via the monitor fork. Implementation of remaining work A–D plus docs is already committed on master:

- bob-mac-capture `42768724` feat(capture): hold picker rows and finish presentation isolation
- bob-cli `cf4425fb` docs(capture): register picker-hold, gap-note, and pending-preview guards
- bob-mac-capture `96de9cbc` test(capture): await picker-hold values before XCTest asserts
- bob-mac-capture `41cd0372` fix(capture): authorize preview picker filters before accept

This follow-up's Mac working tree also includes Test-step runtime fixes after macos-ci-check run 47043969657 (snapshot 81c009f77cb680abfbc69e004f210fbc799df20e, tree cd645760e7699e27764e860e74b32731a6dad7ce, Lint/Build ok, Test failed, Bundle/Verify/Launch/Install skipped):

- flipRelationDirection assigns completion.picker in place so an in-place tilde flip does not clear authorized rows
- relation-label rename preview cancels the previous debounce Task so two fast names cannot invert latest-wins on the relation-rename-preview lane
- fake-bob honors FAKE_BOB_CAPTURE_DRY_RUN_DELAY_SECONDS on the default capture fixture so the updating cue can appear during grace

Do not replay the four closed phases. Do not create duplicate task beads.

## 1. Read the macos-ci-check result

Parse the monitor output for:

- snapshot commit SHA
- snapshot tree SHA
- GitHub Actions run URL
- each required macOS step verdict (Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall)

If the command failed or any required step is not success:

- Fix only introduced Swift/test/format failures in the linked Mac repo (`sase repo open bob-mac-capture`).
- Do not change Rust capture semantics.
- Re-run `python3 Scripts/macos-ci-check` from the Mac repo via `/sase_monitor` with the same landing next-action. Do not close beads on red CI.

Previous failed runs (do not treat as green):

- snapshot `b66a42a95f49dd4030050401cc011c1556b90cc6`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47038167099. Lint ok, Build ok, Test failed compiling CapturePickerHoldHostedTests.swift (XCTAssert autoclosures cannot await). Bundle/Verify/Launch/Install skipped.
- snapshot `d562d8800bbb9e205ad97ea27cbc6a6b031db147`, tree `d4d0f26c038786793f28cf89c1d3f75f6a37d7cb`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47039814260. Lint ok, Build ok, Test failed 14 runtime cases: nonempty-filter accept refused because preview install published presentation before picker.filterText. Bundle/Verify/Launch/Install skipped.
- snapshot `81c009f77cb680abfbc69e004f210fbc799df20e`, tree `cd645760e7699e27764e860e74b32731a6dad7ce`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47043969657. Lint ok, Build ok, Test failed 4 runtime cases: default fake-bob capture path ignored dry-run delay; picker setter cleared rows on in-place relation flip; rename debounce Tasks raced the preview lane. Bundle/Verify/Launch/Install skipped.

If green, continue.

## 2. Known baseline failures (do not fix, record in close notes)

- Mac scratch typecheck: `ssh mac` timed out; macOS app targets unverified locally. macos-ci-check is the hosted compilation/test gate.
- `just portable-check` passed (3040 tests, 1 skipped) in bob-mac-capture; it cannot type-check Sources/BobMacCapture* or Tests/BobMacCapture*.
- `just docs-check` in Mac and bob-cli failed only on known budget overages: configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091. Capture-performance/architecture/diagnostics did not appear. Retain lander triage outcome 3 (bob-cli-s2 / bob-cli-t2.13). No new task.
- bob-cli `just check` failed compiling `bob-obsidian` on origin/master `ad296c2b` with 7 clippy `collapsible_if` errors plus `items after a test module` in `src/native/capture_complete/cli.rs` (lib test: 8 errors). This tale's only bob-cli dirty file was `docs/develop/capture-performance.md` (now committed as `cf4425fb`; no rust). Baseline failure; do not repair rust in this tale.

## 3. Landing (only after green macos-ci-check)

Open repos with `/sase_repo` as needed (`bob-mac-capture`, `plans`). Read beads with `sase bead read` (never hand-edit bead files). Read `sase memory read sase_beads.md` if you have not this turn.

Re-read `bob-cli-t1.11.1` and every child/notes, `plan:202612/capture_main_actor.md`, and `bob-cli-t1.11`. Confirm descendants of t1.11.1 are closed (`.1`–`.4` already closed). `sase bead epic-symbols bob-cli-t1.11.1` was empty; re-run and resolve any new exemptions.

Close the child epic:

```
sase bead close bob-cli-t1.11.1 --note "<verified implementation, integration, gates, CI SHA/tree/run, measurement limitation, and all seven follow-up outcomes>"
```

The close note MUST include:

- Held picker last-good rows, delayed dim cue, current-filter accept guards, first-open intent, waiter latest-wins.
- Off-main inline completion preparation, cached menus, shell layout projections.
- Gap Note owner so draft/recall does not parent-broadcast.
- Restored pending Close/Start labels with submit still refused.
- Guards: picker-hold, gap-note, pending-preview-labels; signpost completion-prepare.
- portable-check 3040; macos-ci-check snapshot SHA/tree and successful run URL.
- Live Mac timings left to bob-cli-t1.14.
- The seven lander triage outcomes verbatim in disposition form:
  1. note_goto search smoke corroborated on bob-cli-sz; Go To phase .sz.1 owns source change.
  2. seven baseline macOS failures: current exact-SHA CI passed before this tale; Close/Start restored here; t1.9 cancellation hang stays on bob-cli-t1.
  3. docs budgets: +1 on bob-cli-s2 (JSON 6117); causal overages on bob-cli-t2.13 (configuration 6044, vault-format 6091, JSON 6117); capture-previews 6000 after d9f1a04a declined; 8000 cap is warning-level declined.
  4. preview redeclaration fixed by cde14982/fc7a993a; no task.
  5. docs budgets consolidated into 3.
  6. content caps consolidated into 3.
  7. duplicate vault_cache resolved by b8cdc3c9/3853ce41; declined obsolete.
- This tale created no new task beads.
- Baseline just check / docs-check evidence above.
- CapturePickerHoldHostedTests compile fix: bind async values before XCTAssert.
- Preview-install authorized-filter fix: publish settled presentation after mounting picker.filterText.
- Relation-flip presentation fix: in-place tilde flip assigns completion.picker so authorized rows are kept.
- Rename latest-wins fix: cancel the previous rename preview debounce Task.
- Default fake-bob capture dry-run delay so the updating cue can appear during grace.

Then set `status: done` on `plan:202612/capture_main_actor.md` in the opened plans sidecar (frontmatter currently `status: wip`). Leave `plan:202612/capture_panel_latency.md` wip.

Re-read `sase bead read bob-cli-t1.11.1 -r "Need the parent link"`. Parent is phase `bob-cli-t1.11`. Verify this repair plus the four completed phases fulfill scoped observation, cached draft, and off-main shaping. Append evidence on t1.11 via the close note (and `sase bead note` only if needed before close). Explicitly retain the timing gap for bob-cli-t1.14.

Run `sase bead epic-symbols bob-cli-t1.11` and resolve leftovers, then:

```
sase bead close bob-cli-t1.11 --note "<verified implementation, integration, CI, and deferred live timing evidence>"
```

Never `--force` a successful nested landing. Do not close bob-cli-t1.

`just symvision` is not in the audited justfiles; skip if missing.

## 4. /sase_final

Submit `/sase_final` with commit decisions for every dirty repo you own (bob-cli runbook docs if dirty, bob-mac-capture Swift/tests/docs, plans PLAN status). Never run git commit. Conventional messages, for example:

- bob-mac-capture: fix(capture): keep flipped picker rows and drop stale rename previews
- bob-cli: docs(capture): register picker-hold, gap-note, and pending-preview guards
- plans: chore(plans): mark capture_main_actor done

Use bead_action close only on the primary repo if the assigned bead is fully complete; linked/sidecar repos use keep. Do not wait for this work's own finalizer commit, push, or post-push CI.

Report to the user: what landed, CI SHA/tree/run, baseline failures retained, beads closed, and that live timings remain bob-cli-t1.14.


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:9bd0abc0344a3fb11af9d52e7787f63d`

- **Node:** `agent-delta:20261203002705:a585fc174d778d28`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261203002705:a585fc174d778d28.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-beffe450094ed3de.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:bob-cli-t1.11.1.land--1
%model:grok-4.6@high

% macros_enabled:false
# Monitored command finished

**Command:**

```text
python3 Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_19/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-03T05:02:17.568713+00:00 |
| **Finished** | 2026-12-03T05:26:29.885043Z |
| **Elapsed** | 22m 42s of a 1h 40m 0s budget |
| **Output** | 12 KiB · evidence refs: `file:monitor-diagnostic-manifest:xx80jqkrw0rx`, `file:monitor-retained-log:xx80jqkrw0rx` · full log: `sase monitor show xx80jqkrw0rx --all-lines` |

**Why this was monitored:** Re-run macos-ci-check after fixing CapturePickerHoldHostedTests XCTAssert await compile errors

## Last 200 lines of output
<!--sase: budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
039814260 is in_progress (1067s elapsed, 4332s left)
macos-ci-check: run 47039814260 is in_progress (1077s elapsed, 4321s left)
macos-ci-check: run 47039814260 is in_progress (1088s elapsed, 4311s left)
macos-ci-check: run 47039814260 is in_progress (1099s elapsed, 4300s left)
macos-ci-check: run 47039814260 is in_progress (1109s elapsed, 4289s left)
macos-ci-check: run 47039814260 is in_progress (1120s elapsed, 4278s left)
macos-ci-check: run 47039814260 is in_progress (1131s elapsed, 4268s left)
macos-ci-check: run 47039814260 is in_progress (1142s elapsed, 4257s left)
macos-ci-check: run 47039814260 is in_progress (1152s elapsed, 4246s left)
macos-ci-check: run 47039814260 is in_progress (1163s elapsed, 4235s left)
macos-ci-check: run 47039814260 is in_progress (1174s elapsed, 4225s left)
macos-ci-check: run 47039814260 is in_progress (1185s elapsed, 4214s left)
macos-ci-check: run 47039814260 is in_progress (1196s elapsed, 4203s left)
macos-ci-check: run 47039814260 is in_progress (1206s elapsed, 4192s left)
macos-ci-check: run 47039814260 is in_progress (1217s elapsed, 4181s left)
macos-ci-check: run 47039814260 is in_progress (1228s elapsed, 4171s left)
macos-ci-check: run 47039814260 is in_progress (1239s elapsed, 4160s left)
macos-ci-check: run 47039814260 is in_progress (1249s elapsed, 4149s left)
macos-ci-check: run 47039814260 is in_progress (1260s elapsed, 4138s left)
macos-ci-check: run 47039814260 is in_progress (1271s elapsed, 4128s left)
macos-ci-check: run 47039814260 is in_progress (1282s elapsed, 4117s left)
macos-ci-check: run 47039814260 is in_progress (1293s elapsed, 4106s left)
macos-ci-check: run 47039814260 is in_progress (1303s elapsed, 4095s left)
macos-ci-check: run 47039814260 is in_progress (1314s elapsed, 4085s left)
macos-ci-check: run 47039814260 is in_progress (1325s elapsed, 4074s left)
macos-ci-check: run 47039814260 is in_progress (1336s elapsed, 4063s left)
macos-ci-check: run 47039814260 is in_progress (1346s elapsed, 4052s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/47039814260
macos-ci-check: snapshot SHA d562d8800bbb9e205ad97ea27cbc6a6b031db147
macos-ci-check: macOS job macOS 26 SwiftPM
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Show toolchain
  [ok] Lint Swift formatting
  [ok] Build
  [failure] Test
  [ok] Upload render fixtures
  [ok] Upload test hang samples
  [skipped] Bundle
  [skipped] Verify plist and signature
  [skipped] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [skipped] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required macOS steps failed: Test (failure)
macos-ci-check: failed Swift tests
  BobMacCaptureTests.CaptureListPanelTests testTypedIDSplicesLikeASuggestion
  BobMacCaptureTests.CaptureParentTaskPanelTests testCommaAcceptContinuationUndoRestoresTheDraft
  BobMacCaptureTests.CaptureParentTaskPanelTests testCommaAcceptOnAnIDlessParentTaskOpensTheIDPromptWithoutContinuing
  BobMacCaptureTests.CaptureParentTaskPanelTests testEscapePromptReturnsToPickerWithFilter
  BobMacCaptureTests.CaptureParentTaskPanelTests testScopedCommaAcceptsAndContinuesTheTargetRun
  BobMacCaptureTests.CaptureParentTaskPanelTests testTabCyclesParentTaskSuggestions
  BobMacCaptureTests.CapturePickerHoldHostedTests testCaretChangeRejectsFinishedPreparation
  BobMacCaptureTests.CapturePickerHoldHostedTests testUnrelatedSourceClearsHeldRows
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardEscapeReturnsToPickerWhenStaged
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardFlipUpdatesShiftReturnPicker
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardRenamePreviewKeepsLatest
  BobMacCaptureTests.CaptureTaskCompletePanelTests testIDPromptSplicesBobCompleteReplacement
  BobMacCaptureTests.CaptureTaskLinkPanelTests testEscapePromptReturnsToPickerWithFilter
  BobMacCaptureTests.CaptureWikilinkTaskPanelTests testEscapePromptRestoresFilter
macos-ci-check: deleted remote branch ci/precommit/7d6f8c40eb3ac45ead960fa185c5a4da
```

<!--sase: budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/authored-4a918c957c341bbf.json`

**Checkpoint (JSON):**

```text
{
  "author": {
    "actor_id": "bob-cli-t1.11.1.land",
    "actor_kind": "user"
  },
  "constraints": [
    "Do not replay the four closed phases.",
    "Do not create duplicate task beads. Retain the seven lander triage outcomes in the close note.",
    "Do not edit memory, budgets, Rust capture semantics, release versions, or changelogs.",
    "Do not install over Bryan's app.",
    "Do not commit with git; use /sase_final commit decisions.",
    "Leave containing epic bob-cli-t1 and plan:202612/capture_panel_latency.md wip.",
    "Close bob-cli-t1.11.1 then parent phase bob-cli-t1.11 only after green macos-ci-check."
  ],
  "coverage": [
    "id:f3e7bf66ca147198"
  ],
  "findings": [
    "Implementation of held picker, off-main completion prep, Gap Note owner, pending Close/Start labels, shell projections, tests, and docs is committed: bob-mac-capture 42768724, bob-cli cf4425fb.",
    "macos-ci-check run 47038167099 on snapshot b66a42a95f49dd4030050401cc011c1556b90cc6 failed Test: CapturePickerHoldHostedTests.swift compile errors (XCTAssert autoclosures cannot await). Lint and Build succeeded; Bundle/Verify/Launch/Install skipped. Not a 20-minute hang.",
    "Fix in working tree: bind replaced.value, latest.value, and observation.wasMainThread to locals before XCTAssert, matching CapturePanelPublishTests.",
    "just portable-check passed (3040 tests, 1 skipped). portable-check cannot type-check BobMacCapture targets.",
    "Mac SSH timed out; scratch typecheck skipped. Report macOS app targets unverified locally.",
    "just docs-check failed only on known baseline budget overages (configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091). Capture-performance/architecture/diagnostics did not appear.",
    "bob-cli just check failed on origin/master ad296c2b in bob-obsidian (collapsible_if x7 plus items-after-test-module in src/native/capture_complete/cli.rs). No rust files dirty. Baseline failure; do not fix in this tale."
  ],
  "kind": "authored_checkpoint",
  "objective": "Finish capture presentation closeout after macos-ci-check on the current Mac working tree.",
  "remaining_work": [
    "If macos-ci-check is red, fix introduced Swift/test/format failures and re-run Scripts/macos-ci-check via /sase_monitor.",
    "If green, record snapshot SHA/tree and run URL, close beads, set PLAN status done, then /sase_final."
  ],
  "schema_version": 1,
  "source_refs": [
    "plan:202612/capture_presentation_closeout.md",
    "plan:202612/capture_main_actor.md",
    "bead:bob-cli-t1.11.1",
    "bead:bob-cli-t1.11"
  ],
  "unresolved_decisions": []
}
```


## Your next action

Finish capture presentation closeout for plan:202612/capture_presentation_closeout.md after this macos-ci-check.

You inherit the conversation via the monitor fork. Implementation of remaining work A–D plus docs is already committed on master:

- bob-mac-capture `42768724` feat(capture): hold picker rows and finish presentation isolation
- bob-cli `cf4425fb` docs(capture): register picker-hold, gap-note, and pending-preview guards

This follow-up's Mac working tree also includes a compile-error fix in `Tests/BobMacCaptureTests/CapturePickerHoldHostedTests.swift`: XCTest autoclosures cannot `await`, so bind `replaced.value`, `latest.value`, and `observation.wasMainThread` to locals before asserting (same pattern as `CapturePanelPublishTests`). Do not replay the four closed phases. Do not create duplicate task beads.

## 1. Read the macos-ci-check result

Parse the monitor output for:

- snapshot commit SHA
- snapshot tree SHA
- GitHub Actions run URL
- each required macOS step verdict (Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall)

If the command failed or any required step is not success:

- Fix only introduced Swift/test/format failures in the linked Mac repo (`sase repo open bob-mac-capture`).
- Do not change Rust capture semantics.
- Re-run `python3 Scripts/macos-ci-check` from the Mac repo via `/sase_monitor` with the same landing next-action. Do not close beads on red CI.

Previous failed run (do not treat as green): snapshot `b66a42a95f49dd4030050401cc011c1556b90cc6`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47038167099. Lint ok, Build ok, Test failed compiling `CapturePickerHoldHostedTests.swift` (not a 20-minute hang; macos-ci-check mis-extracted the watchdog echo). Bundle/Verify/Launch/Install skipped.

If green, continue.

## 2. Known baseline failures (do not fix, record in close notes)

- Mac scratch typecheck: `ssh mac` timed out; macOS app targets unverified locally. macos-ci-check is the hosted compilation/test gate.
- `just portable-check` passed (3040 tests, 1 skipped) in bob-mac-capture; it cannot type-check Sources/BobMacCapture* or Tests/BobMacCapture*.
- `just docs-check` in Mac and bob-cli failed only on known budget overages: configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091. Capture-performance/architecture/diagnostics did not appear. Retain lander triage outcome 3 (bob-cli-s2 / bob-cli-t2.13). No new task.
- bob-cli `just check` failed compiling `bob-obsidian` on origin/master `ad296c2b` with 7 clippy `collapsible_if` errors plus `items after a test module` in `src/native/capture_complete/cli.rs` (lib test: 8 errors). This tale's only bob-cli dirty file was `docs/develop/capture-performance.md` (now committed as `cf4425fb`; no rust). Baseline failure; do not repair rust in this tale.

## 3. Landing (only after green macos-ci-check)

Open repos with `/sase_repo` as needed (`bob-mac-capture`, `plans`). Read beads with `sase bead read` (never hand-edit bead files). Read `sase memory read sase_beads.md` if you have not this turn.

Re-read `bob-cli-t1.11.1` and every child/notes, `plan:202612/capture_main_actor.md`, and `bob-cli-t1.11`. Confirm descendants of t1.11.1 are closed (`.1`–`.4` already closed). `sase bead epic-symbols bob-cli-t1.11.1` was empty; re-run and resolve any new exemptions.

Close the child epic:

```
sase bead close bob-cli-t1.11.1 --note "<verified implementation, integration, gates, CI SHA/tree/run, measurement limitation, and all seven follow-up outcomes>"
```

The close note MUST include:

- Held picker last-good rows, delayed dim cue, current-filter accept guards, first-open intent, waiter latest-wins.
- Off-main inline completion preparation, cached menus, shell layout projections.
- Gap Note owner so draft/recall does not parent-broadcast.
- Restored pending Close/Start labels with submit still refused.
- Guards: picker-hold, gap-note, pending-preview-labels; signpost completion-prepare.
- portable-check 3040; macos-ci-check snapshot SHA/tree and successful run URL.
- Live Mac timings left to bob-cli-t1.14.
- The seven lander triage outcomes verbatim in disposition form:
  1. note_goto search smoke corroborated on bob-cli-sz; Go To phase .sz.1 owns source change.
  2. seven baseline macOS failures: current exact-SHA CI passed before this tale; Close/Start restored here; t1.9 cancellation hang stays on bob-cli-t1.
  3. docs budgets: +1 on bob-cli-s2 (JSON 6117); causal overages on bob-cli-t2.13 (configuration 6044, vault-format 6091, JSON 6117); capture-previews 6000 after d9f1a04a declined; 8000 cap is warning-level declined.
  4. preview redeclaration fixed by cde14982/fc7a993a; no task.
  5. docs budgets consolidated into 3.
  6. content caps consolidated into 3.
  7. duplicate vault_cache resolved by b8cdc3c9/3853ce41; declined obsolete.
- This tale created no new task beads.
- Baseline just check / docs-check evidence above.
- CapturePickerHoldHostedTests compile fix: bind async values before XCTAssert.

Then set `status: done` on `plan:202612/capture_main_actor.md` in the opened plans sidecar (frontmatter currently `status: wip`). Leave `plan:202612/capture_panel_latency.md` wip.

Re-read `sase bead read bob-cli-t1.11.1 -r "Need the parent link"`. Parent is phase `bob-cli-t1.11`. Verify this repair plus the four completed phases fulfill scoped observation, cached draft, and off-main shaping. Append evidence on t1.11 via the close note (and `sase bead note` only if needed before close). Explicitly retain the timing gap for bob-cli-t1.14.

Run `sase bead epic-symbols bob-cli-t1.11` and resolve leftovers, then:

```
sase bead close bob-cli-t1.11 --note "<verified implementation, integration, CI, and deferred live timing evidence>"
```

Never `--force` a successful nested landing. Do not close bob-cli-t1.

`just symvision` is not in the audited justfiles; skip if missing.

## 4. /sase_final

Submit `/sase_final` with commit decisions for every dirty repo you own (bob-cli runbook docs if dirty, bob-mac-capture Swift/tests/docs, plans PLAN status). Never run git commit. Conventional messages, for example:

- bob-mac-capture: test(capture): await picker-hold values before XCTest asserts
- bob-cli: docs(capture): register picker-hold, gap-note, and pending-preview guards
- plans: chore(plans): mark capture_main_actor done

Use bead_action close only on the primary repo if the assigned bead is fully complete; linked/sidecar repos use keep. Do not wait for this work's own finalizer commit, push, or post-push CI.

Report to the user: what landed, CI SHA/tree/run, baseline failures retained, beads closed, and that live timings remain bob-cli-t1.14.
% macros_enabled:true

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-beffe450094ed3de.json;covered=agent-delta%3A20261203002705%3Aa585fc174d778d28-->
The CI Test step is red again, so I'll inspect the monitor log, Mac repo, and failing tests before changing anything. Beads stay open until macos-ci-check is green.

I'll pull the full CI diagnostics and open the Mac repo so we can see why those tests failed.

The Test step compiled this time but 14 tests failed. I'll read Mac `AGENTS.md`, the working tree, and the GitHub Actions logs next.

The compile fix landed; these are runtime failures. I'll pull the Test-step logs and compare the snapshot to HEAD.

The snapshot matches HEAD. I’ll download the Test logs and isolate the actual assertion failures.

The failures look like picker-hold timeouts and assertion mismatches. I'll extract every error line and read the tests that produced them.

The failures cluster around held-picker accept, escape restore, and row IDs. I'll read the hold tests, implementation, and the plan next.

I'll inspect accept/hold logic in the panel model and the failing tests to see whether this is a product bug or missing waits.

The failures share one cause: preview install published the picker with an empty authorized filter, so accept and restore waits never settled. I'll fix that, then the hold-test IDs and caret/wait seams.

I'll write the checkpoint and stage `macos-ci-check` with the same landing next-action. Beads stay open until CI is green.

The monitor is staged. I'll get the finalizer context and submit the commit decision for the Mac repo.

macos-ci-check run [47039814260](https://github.com/bobs-org/bob-mac-capture/actions/runs/47039814260) failed Test. Lint and Build passed; Bundle, Verify, Launch, and Install were skipped.

**Snapshot.** `d562d8800bbb9e205ad97ea27cbc6a6b031db147` (tree `d4d0f26c038786793f28cf89c1d3f75f6a37d7cb`).

**Cause.** Preview install published picker rows before `picker.filterText` was set, so `pickerAuthorizedFilter` stayed `""`. Accept, Tab, and Escape-restore then refused any nonempty filter. That produced the 14 failures (parent-task comma/Tab/Escape, list typed-ID splice, relation Escape restore, task-link Escape, wikilink Escape, complete ID prompt, and two hold tests).

**Fix in the Mac working tree**
- Mount the picker session, then `publishSettledPickerPresentation` with the explicit filter.
- Give each `CapturePanelModel` its own presentation worker.
- Hold tests now use task-link row IDs (`sase|1:old00001`) and a real caret move.
- Complete ID-prompt test waits for presentation before unwrapping rows.

**CI re-run.** `macos-ci-check` is staged as monitor `dmnv1w` (100m) on the Mac working tree. Beads stay open until that run is green.

**Already on master**
- bob-mac-capture `42768724` — held picker, off-main completion prep, Gap Note owner, pending Close/Start labels
- bob-cli `cf4425fb` — picker-hold, gap-note, and pending-preview guards
- bob-mac-capture `96de9cbc` — await picker-hold values before XCTest asserts

**This turn’s commit (after the turn ends)**
- bob-mac-capture: `fix(capture): authorize preview picker filters before accept`

Baseline failures retained: Mac scratch typecheck skipped (`ssh mac` timed out); `just portable-check` 3040 passed; docs-check budget overages; bob-cli `just check` clippy on origin/master `ad296c2b`. Live Mac timings remain `bob-cli-t1.14`.
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:grok-4.6@high

%macros_enabled:false
# Monitored command finished

**Command:**

```text
python3 Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_19/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-03T05:36:10.689024+00:00 |
| **Finished** | 2026-12-03T06:01:13.504748Z |
| **Elapsed** | 23m 31s of a 1h 40m 0s budget |
| **Output** | 11 KiB · evidence refs: `file:monitor-diagnostic-manifest:dmnv1ws229j6`, `file:monitor-retained-log:dmnv1ws229j6` · full log: `sase monitor show dmnv1ws229j6 --all-lines` |

**Why this was monitored:** Re-run macos-ci-check after authorizing nonempty preview picker filters

## Last 200 lines of output
<!--sase:budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
-ci-check: run 47043969657 is in_progress (984s elapsed, 4415s left)
macos-ci-check: run 47043969657 is in_progress (994s elapsed, 4404s left)
macos-ci-check: run 47043969657 is in_progress (1005s elapsed, 4393s left)
macos-ci-check: run 47043969657 is in_progress (1016s elapsed, 4383s left)
macos-ci-check: run 47043969657 is in_progress (1027s elapsed, 4372s left)
macos-ci-check: run 47043969657 is in_progress (1037s elapsed, 4361s left)
macos-ci-check: run 47043969657 is in_progress (1048s elapsed, 4350s left)
macos-ci-check: run 47043969657 is in_progress (1059s elapsed, 4340s left)
macos-ci-check: run 47043969657 is in_progress (1070s elapsed, 4329s left)
macos-ci-check: run 47043969657 is in_progress (1081s elapsed, 4318s left)
macos-ci-check: run 47043969657 is in_progress (1091s elapsed, 4307s left)
macos-ci-check: run 47043969657 is in_progress (1102s elapsed, 4296s left)
macos-ci-check: run 47043969657 is in_progress (1113s elapsed, 4286s left)
macos-ci-check: run 47043969657 is in_progress (1124s elapsed, 4275s left)
macos-ci-check: run 47043969657 is in_progress (1135s elapsed, 4264s left)
macos-ci-check: run 47043969657 is in_progress (1145s elapsed, 4253s left)
macos-ci-check: run 47043969657 is in_progress (1156s elapsed, 4242s left)
macos-ci-check: run 47043969657 is in_progress (1167s elapsed, 4232s left)
macos-ci-check: run 47043969657 is in_progress (1177s elapsed, 4221s left)
macos-ci-check: run 47043969657 is in_progress (1188s elapsed, 4210s left)
macos-ci-check: run 47043969657 is in_progress (1199s elapsed, 4199s left)
macos-ci-check: run 47043969657 is in_progress (1210s elapsed, 4189s left)
macos-ci-check: run 47043969657 is in_progress (1221s elapsed, 4178s left)
macos-ci-check: run 47043969657 is in_progress (1231s elapsed, 4167s left)
macos-ci-check: run 47043969657 is in_progress (1242s elapsed, 4156s left)
macos-ci-check: run 47043969657 is in_progress (1253s elapsed, 4146s left)
macos-ci-check: run 47043969657 is in_progress (1264s elapsed, 4135s left)
macos-ci-check: run 47043969657 is in_progress (1274s elapsed, 4124s left)
macos-ci-check: run 47043969657 is in_progress (1285s elapsed, 4113s left)
macos-ci-check: run 47043969657 is in_progress (1296s elapsed, 4103s left)
macos-ci-check: run 47043969657 is in_progress (1307s elapsed, 4092s left)
macos-ci-check: run 47043969657 is in_progress (1318s elapsed, 4081s left)
macos-ci-check: run 47043969657 is in_progress (1328s elapsed, 4070s left)
macos-ci-check: run 47043969657 is in_progress (1339s elapsed, 4059s left)
macos-ci-check: run 47043969657 is in_progress (1350s elapsed, 4049s left)
macos-ci-check: run 47043969657 is in_progress (1361s elapsed, 4038s left)
macos-ci-check: run 47043969657 is in_progress (1371s elapsed, 4027s left)
macos-ci-check: run 47043969657 is in_progress (1382s elapsed, 4016s left)
macos-ci-check: run 47043969657 is in_progress (1393s elapsed, 4006s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/47043969657
macos-ci-check: snapshot SHA 81c009f77cb680abfbc69e004f210fbc799df20e
macos-ci-check: macOS job macOS 26 SwiftPM
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Show toolchain
  [ok] Lint Swift formatting
  [ok] Build
  [failure] Test
  [ok] Upload render fixtures
  [ok] Upload test hang samples
  [skipped] Bundle
  [skipped] Verify plist and signature
  [skipped] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [skipped] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required macOS steps failed: Test (failure)
macos-ci-check: failed Swift tests
  BobMacCaptureTests.CapturePreviewHoldHostedTests testUpdatingCueAppearsOnlyAfterGrace
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardEscapeReturnsToPickerWhenStaged
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardFlipUpdatesShiftReturnPicker
  BobMacCaptureTests.CaptureRelationPanelTests testRelationCardRenamePreviewKeepsLatest
macos-ci-check: deleted remote branch ci/precommit/3eb45bae02e4567bb82dc432c82b2a09
```

<!--sase:budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/authored-f2d6100676db34f2.json`

**Checkpoint (JSON):**

```text
{
  "author": {
    "actor_id": "bob-cli-t1.11.1.land",
    "actor_kind": "user"
  },
  "constraints": [
    "Do not replay the four closed phases.",
    "Do not create duplicate task beads. Retain the seven lander triage outcomes in the close note.",
    "Do not edit memory, budgets, Rust capture semantics, release versions, or changelogs.",
    "Do not install over Bryan's app.",
    "Do not commit with git; use /sase_final commit decisions.",
    "Leave containing epic bob-cli-t1 and plan:202612/capture_panel_latency.md wip.",
    "Close bob-cli-t1.11.1 then parent phase bob-cli-t1.11 only after green macos-ci-check."
  ],
  "coverage": [
    "id:f3e7bf66ca147198"
  ],
  "findings": [
    "Implementation of remaining work A-D plus docs is committed: bob-mac-capture 42768724, bob-cli cf4425fb.",
    "Compile-error fix committed as bob-mac-capture 96de9cbc: bind async picker-hold values before XCTest asserts.",
    "macos-ci-check run 47039814260 on snapshot d562d8800bbb9e205ad97ea27cbc6a6b031db147 (tree d4d0f26c038786793f28cf89c1d3f75f6a37d7cb) failed Test. Lint ok, Build ok. Bundle/Verify/Launch/Install skipped. URL: https://github.com/bobs-org/bob-mac-capture/actions/runs/47039814260",
    "14 runtime failures: nonempty-filter accept refused because installPickerSessionForPreviews published presentation before picker.filterText, so pickerAuthorizedFilter stayed empty.",
    "Working-tree fix: publish settled presentation after mounting picker, with the explicit filter. Per-model presentation worker (no process-wide shared actor). Hold tests use task-link row IDs and a real caret move. Complete ID-prompt test waits for presentation.",
    "just portable-check passed (3040 tests, 1 skipped). portable-check cannot type-check BobMacCapture targets.",
    "Mac SSH timed out; scratch typecheck skipped. Report macOS app targets unverified locally.",
    "just docs-check failed only on known baseline budget overages (configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091). Capture-performance/architecture/diagnostics did not appear.",
    "bob-cli just check failed on origin/master ad296c2b in bob-obsidian (collapsible_if x7 plus items-after-test-module in src/native/capture_complete/cli.rs). No rust files dirty. Baseline failure; do not fix in this tale."
  ],
  "kind": "authored_checkpoint",
  "objective": "Finish capture presentation closeout after macos-ci-check on the current Mac working tree.",
  "remaining_work": [
    "If macos-ci-check is red, fix introduced Swift/test/format failures and re-run Scripts/macos-ci-check via /sase_monitor.",
    "If green, record snapshot SHA/tree and run URL, close beads, set PLAN status done, then /sase_final."
  ],
  "schema_version": 1,
  "source_refs": [
    "plan:202612/capture_presentation_closeout.md",
    "plan:202612/capture_main_actor.md",
    "bead:bob-cli-t1.11.1",
    "bead:bob-cli-t1.11"
  ],
  "unresolved_decisions": []
}
```


## Your next action

Finish capture presentation closeout for plan:202612/capture_presentation_closeout.md after this macos-ci-check.

You inherit the conversation via the monitor fork. Implementation of remaining work A–D plus docs is already committed on master:

- bob-mac-capture `42768724` feat(capture): hold picker rows and finish presentation isolation
- bob-cli `cf4425fb` docs(capture): register picker-hold, gap-note, and pending-preview guards
- bob-mac-capture `96de9cbc` test(capture): await picker-hold values before XCTest asserts

This follow-up's Mac working tree also includes a Test-step runtime fix after macos-ci-check run 47039814260 (snapshot d562d880, tree d4d0f26c, Lint/Build ok, Test failed, Bundle/Verify/Launch/Install skipped):

- installPickerSessionForPreviews now mounts picker, then publishSettledPickerPresentation with the explicit filter, so a nonempty preview filter authorizes accept
- CapturePanelModel owns a per-model CapturePresentationWorker (no process-wide shared actor)
- CapturePickerHoldHostedTests uses task-link row IDs (`sase|1:old00001`) and a real editorSelection caret move
- testIDPromptSplicesBobCompleteReplacement waits for picker presentation before unwrapping rows

Do not replay the four closed phases. Do not create duplicate task beads.

## 1. Read the macos-ci-check result

Parse the monitor output for:

- snapshot commit SHA
- snapshot tree SHA
- GitHub Actions run URL
- each required macOS step verdict (Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall)

If the command failed or any required step is not success:

- Fix only introduced Swift/test/format failures in the linked Mac repo (`sase repo open bob-mac-capture`).
- Do not change Rust capture semantics.
- Re-run `python3 Scripts/macos-ci-check` from the Mac repo via `/sase_monitor` with the same landing next-action. Do not close beads on red CI.

Previous failed runs (do not treat as green):

- snapshot `b66a42a95f49dd4030050401cc011c1556b90cc6`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47038167099. Lint ok, Build ok, Test failed compiling CapturePickerHoldHostedTests.swift (XCTAssert autoclosures cannot await). Bundle/Verify/Launch/Install skipped.
- snapshot `d562d8800bbb9e205ad97ea27cbc6a6b031db147`, tree `d4d0f26c038786793f28cf89c1d3f75f6a37d7cb`, run https://github.com/bobs-org/bob-mac-capture/actions/runs/47039814260. Lint ok, Build ok, Test failed 14 runtime cases: nonempty-filter accept refused because preview install published presentation before picker.filterText. Bundle/Verify/Launch/Install skipped.

If green, continue.

## 2. Known baseline failures (do not fix, record in close notes)

- Mac scratch typecheck: `ssh mac` timed out; macOS app targets unverified locally. macos-ci-check is the hosted compilation/test gate.
- `just portable-check` passed (3040 tests, 1 skipped) in bob-mac-capture; it cannot type-check Sources/BobMacCapture* or Tests/BobMacCapture*.
- `just docs-check` in Mac and bob-cli failed only on known budget overages: configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091. Capture-performance/architecture/diagnostics did not appear. Retain lander triage outcome 3 (bob-cli-s2 / bob-cli-t2.13). No new task.
- bob-cli `just check` failed compiling `bob-obsidian` on origin/master `ad296c2b` with 7 clippy `collapsible_if` errors plus `items after a test module` in `src/native/capture_complete/cli.rs` (lib test: 8 errors). This tale's only bob-cli dirty file was `docs/develop/capture-performance.md` (now committed as `cf4425fb`; no rust). Baseline failure; do not repair rust in this tale.

## 3. Landing (only after green macos-ci-check)

Open repos with `/sase_repo` as needed (`bob-mac-capture`, `plans`). Read beads with `sase bead read` (never hand-edit bead files). Read `sase memory read sase_beads.md` if you have not this turn.

Re-read `bob-cli-t1.11.1` and every child/notes, `plan:202612/capture_main_actor.md`, and `bob-cli-t1.11`. Confirm descendants of t1.11.1 are closed (`.1`–`.4` already closed). `sase bead epic-symbols bob-cli-t1.11.1` was empty; re-run and resolve any new exemptions.

Close the child epic:

```
sase bead close bob-cli-t1.11.1 --note "<verified implementation, integration, gates, CI SHA/tree/run, measurement limitation, and all seven follow-up outcomes>"
```

The close note MUST include:

- Held picker last-good rows, delayed dim cue, current-filter accept guards, first-open intent, waiter latest-wins.
- Off-main inline completion preparation, cached menus, shell layout projections.
- Gap Note owner so draft/recall does not parent-broadcast.
- Restored pending Close/Start labels with submit still refused.
- Guards: picker-hold, gap-note, pending-preview-labels; signpost completion-prepare.
- portable-check 3040; macos-ci-check snapshot SHA/tree and successful run URL.
- Live Mac timings left to bob-cli-t1.14.
- The seven lander triage outcomes verbatim in disposition form:
  1. note_goto search smoke corroborated on bob-cli-sz; Go To phase .sz.1 owns source change.
  2. seven baseline macOS failures: current exact-SHA CI passed before this tale; Close/Start restored here; t1.9 cancellation hang stays on bob-cli-t1.
  3. docs budgets: +1 on bob-cli-s2 (JSON 6117); causal overages on bob-cli-t2.13 (configuration 6044, vault-format 6091, JSON 6117); capture-previews 6000 after d9f1a04a declined; 8000 cap is warning-level declined.
  4. preview redeclaration fixed by cde14982/fc7a993a; no task.
  5. docs budgets consolidated into 3.
  6. content caps consolidated into 3.
  7. duplicate vault_cache resolved by b8cdc3c9/3853ce41; declined obsolete.
- This tale created no new task beads.
- Baseline just check / docs-check evidence above.
- CapturePickerHoldHostedTests compile fix: bind async values before XCTAssert.
- Preview-install authorized-filter fix: publish settled presentation after mounting picker.filterText.

Then set `status: done` on `plan:202612/capture_main_actor.md` in the opened plans sidecar (frontmatter currently `status: wip`). Leave `plan:202612/capture_panel_latency.md` wip.

Re-read `sase bead read bob-cli-t1.11.1 -r "Need the parent link"`. Parent is phase `bob-cli-t1.11`. Verify this repair plus the four completed phases fulfill scoped observation, cached draft, and off-main shaping. Append evidence on t1.11 via the close note (and `sase bead note` only if needed before close). Explicitly retain the timing gap for bob-cli-t1.14.

Run `sase bead epic-symbols bob-cli-t1.11` and resolve leftovers, then:

```
sase bead close bob-cli-t1.11 --note "<verified implementation, integration, CI, and deferred live timing evidence>"
```

Never `--force` a successful nested landing. Do not close bob-cli-t1.

`just symvision` is not in the audited justfiles; skip if missing.

## 4. /sase_final

Submit `/sase_final` with commit decisions for every dirty repo you own (bob-cli runbook docs if dirty, bob-mac-capture Swift/tests/docs, plans PLAN status). Never run git commit. Conventional messages, for example:

- bob-mac-capture: fix(capture): authorize preview picker filters before accept
- bob-cli: docs(capture): register picker-hold, gap-note, and pending-preview guards
- plans: chore(plans): mark capture_main_actor done

Use bead_action close only on the primary repo if the assigned bead is fully complete; linked/sidecar repos use keep. Do not wait for this work's own finalizer commit, push, or post-push CI.

Report to the user: what landed, CI SHA/tree/run, baseline failures retained, beads closed, and that live timings remain bob-cli-t1.14.
%macros_enabled:true

## Response

The Test step is still red, so I'll inspect the new CI failures and the Mac working tree before changing anything. Beads stay open until macos-ci-check is green.

I'll pull the CI diagnostics, open the Mac repo, and inspect the four remaining test failures.

The Test step compiled this time; four tests still fail. I'll read Mac `AGENTS.md`, the working tree, and the GitHub Actions logs next.

HEAD is `41cd0372` and the snapshot was `81c009f`. I'll pull the Test logs and compare that snapshot to HEAD.

The snapshot matches HEAD. I’ll download the Test logs and isolate the four remaining assertion failures.

The failures cluster around held-preview cue timing and relation-card picker publication. I'll read those tests, the hold/preview implementation, and the previous filter-authorization fix.

The picker setter clears presentation on any draft/range change, which would deauthorize an in-place relation flip. I'll confirm that against the hold/preview and rename paths.

The four failures share three introduced bugs. I'll fix the in-place relation flip, the rename latest-wins race, and the dry-run delay the cue test depends on.

The product fixes are in. I'll write the checkpoint, then stage `macos-ci-check` with the same landing next-action.

macos-ci-check run [47043969657](https://github.com/bobs-org/bob-mac-capture/actions/runs/47043969657) failed Test. Lint and Build passed; Bundle, Verify, Launch, and Install were skipped.

**Snapshot.** `81c009f77cb680abfbc69e004f210fbc799df20e` (tree `cd645760e7699e27764e860e74b32731a6dad7ce`, same tree as HEAD `41cd0372`).

**Cause.** Four remaining Test failures, three bugs:

- `testUpdatingCueAppearsOnlyAfterGrace` — fake-bob ignored `FAKE_BOB_CAPTURE_DRY_RUN_DELAY_SECONDS` on the default capture fixture, so the second preview settled before the 40ms cue.
- `testRelationCardEscapeReturnsToPickerWhenStaged` and `testRelationCardFlipUpdatesShiftReturnPicker` — `flipRelationDirection` wrote a new draft/range through the `picker` setter, which treated that as a fresh session and cleared the authorized rows. The wait then never settled.
- `testRelationCardRenamePreviewKeepsLatest` — two debounce Tasks both called `relations rename`; the older generation could cancel the newer lane job, so the preview stayed nil for the full 45s wait.

**Fix in the Mac working tree**
- Assign `completion.picker` in place on a tilde flip so authorized rows stay mounted.
- Cancel the previous rename-preview debounce Task on each schedule and on exit.
- Honor dry-run delay on fake-bob’s default capture fixture.

**CI re-run.** `macos-ci-check` is staged as monitor `93ahee` (100m) on the Mac working tree. Beads stay open until that run is green.

**Already on master**
- bob-mac-capture `42768724` — held picker, off-main completion prep, Gap Note owner, pending Close/Start labels
- bob-cli `cf4425fb` — picker-hold, gap-note, and pending-preview guards
- bob-mac-capture `96de9cbc` — await picker-hold values before XCTest asserts
- bob-mac-capture `41cd0372` — authorize preview picker filters before accept

**This turn’s commit (after the turn ends)**
- bob-mac-capture: `fix(capture): keep flipped picker rows and drop stale rename previews`

Baseline failures retained: Mac scratch typecheck skipped (`ssh mac` timed out); `just portable-check` 3040 passed; docs-check budget overages; bob-cli `just check` clippy on origin/master `ad296c2b`. Live Mac timings remain `bob-cli-t1.14`.
