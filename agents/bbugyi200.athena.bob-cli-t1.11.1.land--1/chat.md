# Chat History - ace-run (bob-cli-t1.11.1.land--1)

- **TIMESTAMP:** 2026-12-03 00:03:43 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** bob-cli-t1.11.1.land--1

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: xx80jqkrw0rx
Inspect with: sase monitor show xx80jqkrw0rx
Monitor turn: bob-cli-t1.11.1.land--mon-0
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_19/sase/repos/linked/bob-mac-capture

Command:

```sh
python3 Scripts/macos-ci-check
```

Reason:

Re-run macos-ci-check after fixing CapturePickerHoldHostedTests XCTAssert await compile errors

Next action:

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


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:6ac983ac9ce3d9251d45e8c51ccda5b4`

- **Node:** `agent-delta:20261202140728:c48f918c81292891`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261202140728:c48f918c81292891.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-e003e85f3653abd2.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%model:@medium
#gh:gh_bobs-org__bob-cli
@plan:202612/capture_presentation_closeout.md

The above plan has been reviewed and approved. Implement it now.

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-e003e85f3653abd2.json;covered=agent-delta%3A20261202140728%3Ac48f918c81292891-->
I'll start by reading the plan from the sidecar and the skills needed to implement it.

I'll open the plans sidecar, read the approved plan, and pull the memory it depends on.

The plan is a closeout of capture presentation isolation. Next I’ll open Mac Capture, read the parent plan and beads, and inspect the current code.

I'll read Mac Capture's agent rules and the decisions this closeout must keep intact.

I'll map the current picker, completion, Gap Note, and preview-label code so the closeout lands in the right owners.

I have a clear picture of the remaining closeout. Next I’ll implement held picker rows, off-main completion prep, Gap Note observation, and pending-preview labels.

I'll continue the approved closeout from the mid-implementation state: remaining picker hold, completion prep, Gap Note wiring, then tests and landing.

Mac repo is already open with in-progress edits. Next I’ll inspect the remaining picker, completion, and Gap Note sites and keep implementing.

I’ll read the remaining picker, completion, and Gap Note sections plus the new owner APIs so the next edits match the existing hold contract.

I have the remaining contracts. Next I’ll apply the picker-hold, completion-prep, and Gap Note wiring, then tests.

I'll pick up closeout from the remaining gates: diagnose the `just check` failure, run Mac CI, then land beads. Reading the required skills and the compile log first.

The `just check` log shows clippy and a test-module layout error in `bob-obsidian`, not capture code. I'll confirm those are unrelated, then continue Mac CI and landing.

I'll confirm the `just check` errors are outside this tale, then open the Mac and plans repos and inspect `macos-ci-check`.

bob-cli is dirty only in docs; the rust errors sit on HEAD, outside this tale. Next I’ll open plans, read Mac `AGENTS.md`, and inspect `macos-ci-check`.

Implementation looks in place. I’ll review the Mac changes for CI-blocking issues, then start `macos-ci-check`.

I’ll run `epic-symbols` and re-read the beads now so any missing tests can land before the 90-minute CI gate.

Implementation is complete and `gh` is authenticated. I’ll start `macos-ci-check` under `/sase_monitor` so the follow-up can land beads after a green run.

Remaining capture-presentation work is implemented. `macos-ci-check` is staged as monitor `w64316` and will run on this working tree after the turn ends. Beads `bob-cli-t1.11.1` and `bob-cli-t1.11` stay open until that run is green.

**Landed in the working trees**

- Held picker rows stay mounted while a large filter or index is pending. Filter text is live. The dim/glyph cue waits ~120 ms. Held rows cannot be accepted. First-open budget, selection, alias tip, status, and swap survive typing before the first settle.
- Pure inline completion shaping (place menu, task-type menu, initial selection) runs on the worker `completion` lane. Menus are cached. The shell uses deduplicated layout projections.
- Gap Note draft and recall notify `CaptureGapNotePresentationState` only. The panel keeps present/dismiss, receipt, focus, and shell visibility.
- Pending Close/Start labels show the current verb while submit stays refused.

**Verification so far**

- Mac `just portable-check`: 3040 tests, 1 skipped. That recipe does not type-check `BobMacCapture` app targets.
- Mac scratch typecheck: `ssh mac` timed out. App targets are unverified locally. `macos-ci-check` is the hosted gate.
- `just docs-check`: failed only on known budget overages (configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091). The pages this tale edited did not appear.
- bob-cli `just check`: failed on origin/master `ad296c2b` in `bob-obsidian` (seven `collapsible_if` clippy errors plus `items after a test module` in `src/native/capture_complete/cli.rs`). This tale’s only bob-cli change is `docs/develop/capture-performance.md`. That is a baseline failure; it is not repaired here.

**Host commit (after this turn)**

- bob-mac-capture: `feat(capture): hold picker rows and finish presentation isolation`
- bob-cli: `docs(capture): register picker-hold, gap-note, and pending-preview guards`

The follow-up records the CI snapshot SHA/tree and run URL, then closes `bob-cli-t1.11.1` and parent phase `bob-cli-t1.11`, marks `plan:202612/capture_main_actor.md` done, and leaves `bob-cli-t1` plus `capture_panel_latency.md` wip. Live Mac timings stay with `bob-cli-t1.14`.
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
| **Started** | 2026-12-03T04:47:46.217122+00:00 |
| **Finished** | 2026-12-03T04:57:45.803061Z |
| **Elapsed** | 7m 29s of a 1h 40m 0s budget |
| **Output** | 5 KiB · evidence refs: `file:monitor-diagnostic-manifest:w6431632mskm`, `file:monitor-retained-log:w6431632mskm` · full log: `sase monitor show w6431632mskm --all-lines` |

**Why this was monitored:** Run macos-ci-check on the capture presentation closeout working tree before bead close

## Last 200 lines of output
<!--sase:budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
_progress (23s elapsed, 5376s left)
macos-ci-check: run 47038167099 is in_progress (34s elapsed, 5365s left)
macos-ci-check: run 47038167099 is in_progress (44s elapsed, 5354s left)
macos-ci-check: run 47038167099 is in_progress (55s elapsed, 5344s left)
macos-ci-check: run 47038167099 is in_progress (66s elapsed, 5333s left)
macos-ci-check: run 47038167099 is in_progress (77s elapsed, 5322s left)
macos-ci-check: run 47038167099 is in_progress (87s elapsed, 5311s left)
macos-ci-check: run 47038167099 is in_progress (98s elapsed, 5300s left)
macos-ci-check: run 47038167099 is in_progress (109s elapsed, 5289s left)
macos-ci-check: run 47038167099 is in_progress (120s elapsed, 5279s left)
macos-ci-check: run 47038167099 is in_progress (131s elapsed, 5268s left)
macos-ci-check: run 47038167099 is in_progress (141s elapsed, 5257s left)
macos-ci-check: run 47038167099 is in_progress (152s elapsed, 5246s left)
macos-ci-check: run 47038167099 is in_progress (163s elapsed, 5235s left)
macos-ci-check: run 47038167099 is in_progress (174s elapsed, 5224s left)
macos-ci-check: run 47038167099 is in_progress (185s elapsed, 5214s left)
macos-ci-check: run 47038167099 is in_progress (196s elapsed, 5203s left)
macos-ci-check: run 47038167099 is in_progress (207s elapsed, 5192s left)
macos-ci-check: run 47038167099 is in_progress (217s elapsed, 5181s left)
macos-ci-check: run 47038167099 is in_progress (228s elapsed, 5171s left)
macos-ci-check: run 47038167099 is in_progress (239s elapsed, 5160s left)
macos-ci-check: run 47038167099 is in_progress (250s elapsed, 5149s left)
macos-ci-check: run 47038167099 is in_progress (260s elapsed, 5138s left)
macos-ci-check: run 47038167099 is in_progress (271s elapsed, 5127s left)
macos-ci-check: run 47038167099 is in_progress (282s elapsed, 5117s left)
macos-ci-check: run 47038167099 is in_progress (293s elapsed, 5106s left)
macos-ci-check: run 47038167099 is in_progress (303s elapsed, 5095s left)
macos-ci-check: run 47038167099 is in_progress (314s elapsed, 5084s left)
macos-ci-check: run 47038167099 is in_progress (325s elapsed, 5074s left)
macos-ci-check: run 47038167099 is in_progress (336s elapsed, 5063s left)
macos-ci-check: run 47038167099 is in_progress (346s elapsed, 5052s left)
macos-ci-check: run 47038167099 is in_progress (357s elapsed, 5041s left)
macos-ci-check: run 47038167099 is in_progress (368s elapsed, 5031s left)
macos-ci-check: run 47038167099 is in_progress (379s elapsed, 5020s left)
macos-ci-check: run 47038167099 is in_progress (389s elapsed, 5009s left)
macos-ci-check: run 47038167099 is in_progress (400s elapsed, 4999s left)
macos-ci-check: run 47038167099 is in_progress (411s elapsed, 4988s left)
macos-ci-check: run 47038167099 is in_progress (422s elapsed, 4977s left)
macos-ci-check: run 47038167099 is in_progress (432s elapsed, 4966s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/47038167099
macos-ci-check: snapshot SHA b66a42a95f49dd4030050401cc011c1556b90cc6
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
macos-ci-check: no test names could be extracted; relevant diagnostics follow
  macOS 26 SwiftPM	Test	2026-12-03T04:55:33.2557950Z ^[[36;1m# Compile the full test target before starting the runtime watchdog.^[[0m
  macOS 26 SwiftPM	Test	2026-12-03T04:55:33.2563030Z ^[[36;1m    echo "::error::swift test ran longer than 20 minutes; sampling xctest"^[[0m
  macOS 26 SwiftPM	Test	2026-12-03T04:55:33.3112520Z   BOB_MAC_CAPTURE_TEST_HANG_DIR: /Users/runner/work/_temp/test-hang
macos-ci-check: deleted remote branch ci/precommit/79bf316eef5fe165e5bb17ecfcdf6e4f
```

<!--sase:budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/authored-b922428517572bc7.json`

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
    "Implementation of held picker, off-main completion prep, Gap Note owner, pending Close/Start labels, shell projections, tests, and docs is in the working trees.",
    "Mac HEAD 1a9631e2, starting tree 6c30f6fa627a9963b27899896d11e900437e30e0, dirty with this tale's Swift/docs/tests.",
    "bob-cli HEAD ad296c2b, dirty only docs/develop/capture-performance.md.",
    "just portable-check passed (3040 tests, 1 skipped). portable-check cannot type-check BobMacCapture targets.",
    "Mac SSH timed out; scratch typecheck skipped. Report macOS app targets unverified locally.",
    "just docs-check failed only on known baseline budget overages (configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091). Capture-performance/architecture/diagnostics did not appear.",
    "bob-cli just check failed on origin/master rust clippy in bob-obsidian (collapsible_if x7 plus items-after-test-module in src/native/capture_complete/cli.rs). No rust files dirty. Baseline failure; do not fix in this tale.",
    "sase bead epic-symbols bob-cli-t1.11.1 and bob-cli-t1.11 currently have no exemptions."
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

You inherit the conversation via the monitor fork. Implementation of remaining work A–D plus docs is already in the dirty trees. Do not replay the four closed phases. Do not create duplicate task beads.

## 1. Read the macos-ci-check result

Parse the monitor output for:
- snapshot commit SHA
- snapshot tree SHA
- GitHub Actions run URL
- each required macOS step verdict (Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall)

If the command failed or any required step is not success:
- Fix only introduced Swift/test/format failures in the linked Mac repo (sase repo open bob-mac-capture).
- Do not change Rust capture semantics.
- Re-run `python3 Scripts/macos-ci-check` from the Mac repo via `/sase_monitor` with the same landing next-action. Do not close beads on red CI.

If green, continue.

## 2. Known baseline failures (do not fix, record in close notes)

- Mac scratch typecheck: `ssh mac` timed out; macOS app targets unverified locally. macos-ci-check is the hosted compilation/test gate.
- `just portable-check` passed (3040 tests, 1 skipped) in bob-mac-capture; it cannot type-check Sources/BobMacCapture* or Tests/BobMacCapture*.
- `just docs-check` in Mac and bob-cli failed only on known budget overages: configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6091. Capture-performance/architecture/diagnostics did not appear. Retain lander triage outcome 3 (bob-cli-s2 / bob-cli-t2.13). No new task.
- bob-cli `just check` failed compiling `bob-obsidian` on origin/master `ad296c2b` with 7 clippy `collapsible_if` errors plus `items after a test module` in `src/native/capture_complete/cli.rs` (lib test: 8 errors). This tale's only bob-cli dirty file is `docs/develop/capture-performance.md` (no rust). Baseline failure; do not repair rust in this tale.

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

Then set `status: done` on `plan:202612/capture_main_actor.md` in the opened plans sidecar (frontmatter currently `status: wip`). Leave `plan:202612/capture_panel_latency.md` wip.

Re-read `sase bead read bob-cli-t1.11.1 -r "Need the parent link"`. Parent is phase `bob-cli-t1.11`. Verify this repair plus the four completed phases fulfill scoped observation, cached draft, and off-main shaping. Append evidence on t1.11 via the close note (and `sase bead note` only if needed before close). Explicitly retain the timing gap for bob-cli-t1.14.

Run `sase bead epic-symbols bob-cli-t1.11` and resolve leftovers, then:

```
sase bead close bob-cli-t1.11 --note "<verified implementation, integration, CI, and deferred live timing evidence>"
```

Never `--force` a successful nested landing. Do not close bob-cli-t1.

`just symvision` is not in the audited justfiles; skip if missing.

## 4. /sase_final

Submit `/sase_final` with commit decisions for every dirty repo you own (bob-cli runbook docs, bob-mac-capture Swift/tests/docs, plans PLAN status). Never run git commit. Conventional messages, for example:

- bob-mac-capture: feat(capture): hold picker rows and finish presentation isolation
- bob-cli: docs(capture): register picker-hold, gap-note, and pending-preview guards
- plans: chore(plans): mark capture_main_actor done

Use bead_action close only on the primary repo if the assigned bead is fully complete; linked/sidecar repos use keep. Do not wait for this work's own finalizer commit, push, or post-push CI.

Report to the user: what landed, CI SHA/tree/run, baseline failures retained, beads closed, and that live timings remain bob-cli-t1.14.
%macros_enabled:true

## Response

The CI Test step failed. I'll read the monitor log, the closeout skills, and the Mac repo so we can fix the introduced test failure without closing beads.

I'll pull the full CI diagnostics, open the Mac repo, and inspect the test hang next.

The monitor show is still running. I'll wait on it while reading Mac `AGENTS.md` and the GitHub Actions run.

The Test step hit the 20-minute watchdog, so this is a hang. I’ll pull the hang samples and inspect the new capture tests.

The Test step failed compiling `CapturePickerHoldHostedTests.swift` (async autoclosure errors), not a 20-minute hang. I’ll read that test file and fix the concurrency issues.

I'll scan for the same async-autoclosure XCTAssert pattern and how other tests record off-main-thread work.

The CI snapshot already landed on master. I’ll fix the four test compile errors, then check bob-cli and the beads.

I'll bind the async values before the XCTest asserts, matching the existing worker tests.

The four XCTest `await` compile errors are fixed. I’ll stage `macos-ci-check` with the same landing next-action so the follow-up can close beads only if CI is green.

The monitor is staged. I'll read the finalizer context and submit the commit decision for the test compile fix.

macos-ci-check run [47038167099](https://github.com/bobs-org/bob-mac-capture/actions/runs/47038167099) failed Test. Lint and Build passed; Bundle, Verify, Launch, and Install were skipped.

**Cause.** Snapshot `b66a42a95f49dd4030050401cc011c1556b90cc6` failed compiling `CapturePickerHoldHostedTests.swift`. XCTest autoclosures cannot `await`. The “20-minute hang” line was the workflow script echo, not a runtime hang.

**Fix.** Bind `replaced.value`, `latest.value`, and `observation.wasMainThread` to locals before asserting, matching `CapturePanelPublishTests`.

**CI re-run.** `macos-ci-check` is staged as monitor `xx80jq` (100m) on the Mac working tree with the fix. Beads stay open until that run is green.

**Already on master (previous turn)**
- bob-mac-capture `42768724` — held picker, off-main completion prep, Gap Note owner, pending Close/Start labels
- bob-cli `cf4425fb` — picker-hold, gap-note, and pending-preview guards

**This turn’s commit (after the turn ends)**
- bob-mac-capture: `test(capture): await picker-hold values before XCTest asserts`

Live Mac timings remain `bob-cli-t1.14`.
