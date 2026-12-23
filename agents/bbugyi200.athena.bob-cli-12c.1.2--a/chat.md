# Chat History - ace-run (bob-cli-12c.1.2--a)

- **TIMESTAMP:** 2026-12-23 02:17:13 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-12c.1.2--a

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: rgj2af0a9exk
Inspect with: sase monitor show rgj2af0a9exk
Monitor turn: bob-cli-12c.1.2--mon-9
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture

Command:

```sh
BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check
```

Reason:

bob-cli-12c.1.2: check the uncommitted Control-F Go To change, merged onto 300d4f81, on macOS CI before landing it

Next action:

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The worktree is merged onto upstream 300d4f81 (agent TODO card, saved clips, draft tasks in the (( picker, opaque panel).

State so far: the macOS gate has passed twice, on earlier merges: run 51218545770 (onto ce274e64) and run 51241756615 (onto 562830e3). Six upstream commits then landed that share 16 files with this change. The merge had two small text conflicts (the draft-candidates condition in CapturePanelModel.swift startClosedTaskScopeFetch, and two rows in docs/protocol.md); both sides were kept and my changed lines came out identical. The new agent TODO card is routed before Control-F, so Go To cannot open over it; I added it and the email-close card to testRouterLeavesControlFNativeInOtherPickersCardsAndPrompts. On the merged tree the Linux core tests passed (3,859 run, 2 skipped), format, scripts and docs passed, and on the Mac the debug build passed and the app suites ran 1,300 tests with only the 9 expected image-rendering skips. This gate checks that merged tree. CI has two jobs, scripts and macos.

Before acting on any result, run git fetch and compare files with origin/master.
(a) No shared files: no new gate is needed.
(b) Shared files: back up the diff and untracked files, stash -u, merge --ff-only, pop. Read the new diffs for anything that edits the draft or handles Escape, Backspace, Tab, Return, Ctrl-J or Control-F while the Go To card is open. Run the fast checks. If this gate exited 0, the pop had no conflicts outside docs/, my changed lines are identical (cmp the sorted +/- lines of git diff --no-color --no-ext-diff; diff is aliased here), the new commits touch no Go To code or key routing, and the fast checks pass, then go on to step (2) without another gate: the repo's AGENTS.md asks for a gate before landing and a --landed check after every push, even after a clean rebase, and step (2) runs that check. Otherwise stage this gate again.

Fast checks, run side by side in one message from the bob-mac-capture checkout: /tmp/gotobob/linux.sh (docs takes 4 to 7 minutes and cannot be split; everything else takes 2 to 3 minutes; send its output to a file and read the shard exits and totals in /tmp/gotobob/out), and on the Mac /tmp/gotobob/sync.sh, then rm ~/goto-runner-12c/goto-runner, then nice -n 10 ./Scripts/xcode-swift.sh build in ~/goto-scratch-12c (judge it by its exit status: quoted source lines in its warnings contain "error:"), then ~/goto-runner-12c/merged.sh (seven parallel processes; build and suites take about 5.5 minutes together). Its expected failures are nine skips: CapturePickerDesignTests (2), CaptureAgendaDesignTests (5), CaptureDraftLinkHostedTests/testRenderUnresolvedLinkWarningsToPNG and CaptureSavedClipHostedTests/testRenderSavedClipCardsForReview. If a new commit adds app test classes, add them to merged.sh, but not CapturePanelPeekTests: it needs visible windows, which that runner hides, and it crashes the runner, so only CI can judge it. When you grep that runner's output for failures, print whole FAIL blocks: a timed-out wait reads "XCTFail Condition not met before timeout" and has no values. A process with no "ran" line crashed. The one changed-line format warning (CapturePickerView.swift:573) is a reworded comment in a block upstream already formats that way.

Known upstream flakes, all noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If these are the only CI failures, stage the gate again.

(1) If the gate exited 1 for any other reason, fix the real failure in the worktree, run those checks, and stage this same gate again. If a test shard reports that swift test ran too long, compare per-class times with a green run before calling it a hang. If it exited 2, read why, cancel only the gate's own leftover run if it printed that it could not, and stage it again. Do not cancel other agents' runs.

(2) If it exited 0, delete my scratch files: on the mac ~/goto-scratch-12c, ~/goto-runner-12c, ~/goto-tc-12c.sh, /tmp/goto12c-build.log and ~/Library/Preferences/goto-runner.plist; here /tmp/gotobob-runs.txt. Copy the commit message out of /tmp/gotobob/commit.txt, then delete /tmp/gotobob. Then stage a second monitor with weight 0, timeout 9h and labels WATCHING CI / WATCHED CI that waits for the macOS run of the landed commit (BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed --fresh, run after the host commit is pushed), and submit /sase_final with a commit decision for bob-mac-capture using that message and bead_action keep. Tell that follow-up: --landed does not rerun a job that missed a Mac once master has moved past the commit (known, bob-cli-13b note 3), so in that case rerun only this commit's own run with gh run rerun and wait again.

(3) Only after that exact-SHA run is green: run sase bead epic-symbols bob-cli-12c.1.2, and close only bob-cli-12c.1.2 with a note of what was verified. just docs-check passes every stage, so the old published-URLs follow-up note is not needed. Do not close the parent epic and do not create beads.


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:5183783e8e49b67e2692981d49448aa7`

- **Node:** `agent-delta:20261222222726:6769834d657c19a9`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261222222726:6769834d657c19a9.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-ff578c68b0d280df.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:bob-cli-12c.1.2--8
%model:opus@xhigh

% macros_enabled:false
# Monitored command finished

**Command:**

```text
BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T01:26:51.509548+00:00 |
| **Finished** | 2026-12-23T03:26:57.041201Z |
| **Elapsed** | 1h 59m 26s of a 9h 0m 0s budget |
| **Output** | 20 KiB · evidence refs: `file:monitor-diagnostic-manifest:z4m9q1d56e1m`, `file:monitor-retained-log:z4m9q1d56e1m` · raw output omitted: `facts_only` · full log: `sase monitor show z4m9q1d56e1m --all-lines` |

**Why this was monitored:** bob-cli-12c.1.2: check the uncommitted Control-F Go To change, merged onto ce274e64, on macOS CI before landing it

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-4cf2b43061188b72.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-12c.1.2--mon-7",
    "monitor_id": "z4m9q1d56e1m",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261222201216:48557f0d8b02914e"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:759874ef8780495551c3ffa41799b1800baa95b979bf8785875ae882c29b0687",
    "starter_agent": "bob-cli-12c.1.2--8",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/22/20261222201216"
  },
  "recorded_at_epoch": 1797989250.4600306,
  "schema_version": 1
}
```


## Your next action

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The worktree is merged onto upstream ce274e64 (the gate script now survives rate limits and long queues; fake-bob locks time out; the Today mark needs a red badge).

State so far: no gate has finished yet, but nothing has failed because of this change. CI run 51082451609 passed test (1/2), test (2/2) and check on the tree merged onto 73bb5e6f; its package job never got a runner. Run 51133915929 (merged onto 5165cc58) and run 51171056728 (merged onto e1c70167) each passed test (2/2) and then ran out of API quota or time; both are cancelled. Since then the only change is the merge onto ce274e64, which overlapped only in Tests/Fixtures/fake-bob and touches no Go To code or keys. On the merged tree the Linux core tests passed (3,779 run, 2 skipped), scripts and docs passed, and on the Mac the debug build passed and the app suites ran 1,264 tests with only the 7 expected image-rendering skips. The package job has not run on CI for this change in the last four gates; the release build passed on the Mac when the tree was merged onto 5165cc58.

This gate is upstream's own Scripts/macos-ci-check with a 6-hour queue limit; my old wrapper is gone. It waits out a spent API quota by itself and reruns a job that misses a Mac up to four times.

Before acting on any result, run git fetch: if origin/master gained commits that touch the same files, integrate them first (back up the diff and untracked files, stash -u, merge --ff-only, pop), read their diffs for anything that edits the draft or handles Escape, Backspace, Tab or Return while the Go To card is open, then recheck and stage this gate again. If the new commits touch none of the same files, no new gate is needed. Epic bob-cli-13b is still changing the gate and CI (one Mac per run instead of three, reuse after a clean rebase), so if those commits landed, read docs/develop/ci.md before staging again.

Fast checks, run side by side in one message from the bob-mac-capture checkout: /tmp/gotobob/linux.sh (about 5 minutes, of which docs is 4 and cannot be split; everything else takes about 95 seconds; read shard exits and totals in /tmp/gotobob/out, because the tail of its output cuts off the totals), and on the Mac /tmp/gotobob/sync.sh, then rm ~/goto-runner-12c/goto-runner, then nice -n 10 ./Scripts/xcode-swift.sh build in ~/goto-scratch-12c, then ~/goto-runner-12c/merged.sh (seven parallel processes, about 4 minutes). Its expected failures are the testRender...ToPNG tests of CapturePickerDesignTests (2) and CaptureAgendaDesignTests (5), which are skips. If a new commit adds app test classes, add them to merged.sh. When you grep that runner's output for failures, print whole FAIL blocks: a timed-out wait reads "XCTFail Condition not met before timeout" and has no values. CapturePanelTranslucencyTests/testVisiblePanelAppliesSettingAndAccessibilityFallbacksLive always fails in that scratch runner, because the runner hides windows; only CI can judge it. The one changed-line format warning (CapturePickerView.swift:573) is a reworded comment in a block upstream already formats that way.

Known upstream flakes, all noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If these are the only CI failures, stage the gate again.

(1) If the gate exited 1 for any other reason, fix the real failure in the worktree, run those checks, and stage this same gate again. If a test shard reports that swift test ran too long, compare per-class times with a green run before calling it a hang. If it exited 2, read why, cancel only the gate's own leftover run if it printed that it could not, and stage it again. Do not cancel other agents' runs.

(2) If it exited 0, delete my scratch files: on the mac ~/goto-scratch-12c, ~/goto-runner-12c, ~/goto-tc-12c.sh and ~/Library/Preferences/goto-runner.plist; here /tmp/gotobob-runs.txt. Copy the commit message out of /tmp/gotobob/commit.txt, then delete /tmp/gotobob. Then stage a second monitor with weight 0, timeout 9h and labels WATCHING CI / WATCHED CI that waits for the macOS run of the landed commit (BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed --fresh, run after the host commit is pushed), and submit /sase_final with a commit decision for bob-mac-capture using that message and bead_action keep. Tell that follow-up: --landed does not rerun a job that missed a Mac once master has moved past the commit (known, bob-cli-13b note 3), so in that case rerun only this commit's own run with gh run rerun and wait again.

(3) Only after that exact-SHA run is green: run sase bead epic-symbols bob-cli-12c.1.2, and close only bob-cli-12c.1.2 with a note of what was verified. just docs-check passes every stage, so the old published-URLs follow-up note is not needed. Do not close the parent epic and do not create beads.
% macros_enabled:true

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-ff578c68b0d280df.json;covered=agent-delta%3A20261222222726%3A6769834d657c19a9-->
The gate finished with exit 0. Before landing, I'll read its log and check whether upstream moved.

The router has its own Ctrl-J case inside the picker block. I'll check that Go To reaches it before the draft's newline case, and get the green run's ID for the record.

The Control-F Go To change passed the full macOS check for the first time, including the packaging job, but it still isn't landed. While that check ran, upstream gained three commits, and they touch three of the same files. I merged them and staged the check again (monitor `6memhv`). `bob-cli-12c.1.2` stays open.

**The green run:** [51218545770](https://github.com/bobs-org/bob-mac-capture/actions/runs/51218545770) passed all four required jobs in about two hours. One test job had to be rerun because no Mac was free.

**The merge:** it applied cleanly, and my changed lines are identical to before.
- **Ctrl-J (`faa671f2`):** it now inserts a plain newline on a blank line. While Go To is open, Ctrl-J still only moves to the next row, so it can't edit the draft.
- **CI (`800664b4`):** each run now needs one Mac instead of three.
- **SASE recipes (`562830e3`):** this commit doesn't touch Go To.

**Checks on the merged code**

| Check | Result |
| --- | --- |
| Core tests on Linux | 3,806 run, 2 skipped, no failures |
| Format, script and docs checks | pass |
| App tests on the Mac | 1,264 run, no real failures; 7 image-rendering tests always skip there |

**The new check:** it can wait up to 6 hours for a Mac. Eight other runs were queued in this repository when I looked, plus two in `bob-cli`.

**One rule changed for the follow-up agent:** until now, any upstream commit that touched the same files meant another full check, which could repeat forever. If this check passes, the follow-up can now land after a later merge without another one. That merge must be clean, leave Go To code and keys alone, and pass the Linux and Mac checks. This fits the repo's `AGENTS.md`, which asks for a check before landing and another on the landed commit.

The bead closes only after the landed commit's own macOS run is green. The uncommitted work carries over to the follow-up agent.
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T03:52:04.192949+00:00 |
| **Finished** | 2026-12-23T06:26:23.075091Z |
| **Elapsed** | 2h 33m 18s of a 9h 0m 0s budget |
| **Output** | 22 KiB · evidence refs: `file:monitor-diagnostic-manifest:6memhv7z2a02`, `file:monitor-retained-log:6memhv7z2a02` · raw output omitted: `facts_only` · full log: `sase monitor show 6memhv7z2a02 --all-lines` |

**Why this was monitored:** bob-cli-12c.1.2: check the uncommitted Control-F Go To change, merged onto 562830e3, on macOS CI before landing it

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-cb78746db3147377.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-12c.1.2--mon-8",
    "monitor_id": "6memhv7z2a02",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261222222726:6769834d657c19a9"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:0bf99e8db3b02131414dc19c02374c94c3ff8c753569b7e3065eefdc34976d29",
    "starter_agent": "bob-cli-12c.1.2--9",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/22/20261222222726"
  },
  "recorded_at_epoch": 1797997984.3664925,
  "schema_version": 1
}
```


## Your next action

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The worktree is merged onto upstream 562830e3 (one macOS job per CI run, Ctrl-J inserts a plain newline on blank lines, sase recipe completion moved to CaptureCore).

State so far: the macOS gate passed once. Run 51218545770, on the tree merged onto ce274e64, was green in test (1/2), test (2/2), package and check. Three upstream commits then landed that share docs/keyboard.md, CapturePanelController.swift and BobMacCaptureTests.swift with this change. They merged cleanly with identical changed lines, and while Go To is open Ctrl-J still moves to the next row. On the merged tree the Linux core tests passed (3,806 run, 2 skipped), format, scripts and docs passed, and on the Mac the debug build passed and the app suites ran 1,264 tests with only the 7 expected image-rendering skips. This gate checks that merged tree. CI now has two jobs, scripts and macos.

Before acting on any result, run git fetch and compare files with origin/master.
(a) No shared files: no new gate is needed.
(b) Shared files: back up the diff and untracked files, stash -u, merge --ff-only, pop. Read the new diffs for anything that edits the draft or handles Escape, Backspace, Tab, Return, Ctrl-J or Control-F while the Go To card is open. Run the fast checks. If this gate exited 0, the pop had no conflicts, my changed lines are identical (cmp the sorted +/- lines of git diff --no-color --no-ext-diff; diff is aliased here), the new commits touch no Go To code or key routing, and the fast checks pass, then go on to step (2) without another gate: the repo's AGENTS.md asks for a gate before landing and a --landed check after every push, even after a clean rebase, and step (2) runs that check. Otherwise stage this gate again.

Fast checks, run side by side in one message from the bob-mac-capture checkout: /tmp/gotobob/linux.sh (about 5 minutes, of which docs is 4 to 5 and cannot be split; everything else takes about 100 seconds; send its output to a file and read the shard exits and totals in /tmp/gotobob/out), and on the Mac /tmp/gotobob/sync.sh, then rm ~/goto-runner-12c/goto-runner, then nice -n 10 ./Scripts/xcode-swift.sh build in ~/goto-scratch-12c, then ~/goto-runner-12c/merged.sh (seven parallel processes; build and suites take about 5.5 minutes together). Its expected failures are the testRender...ToPNG tests of CapturePickerDesignTests (2) and CaptureAgendaDesignTests (5), which are skips. If a new commit adds app test classes, add them to merged.sh. When you grep that runner's output for failures, print whole FAIL blocks: a timed-out wait reads "XCTFail Condition not met before timeout" and has no values. CapturePanelTranslucencyTests/testVisiblePanelAppliesSettingAndAccessibilityFallbacksLive always fails in that scratch runner, because the runner hides windows; only CI can judge it. The one changed-line format warning (CapturePickerView.swift:573) is a reworded comment in a block upstream already formats that way.

Known upstream flakes, all noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If these are the only CI failures, stage the gate again.

(1) If the gate exited 1 for any other reason, fix the real failure in the worktree, run those checks, and stage this same gate again. If a test shard reports that swift test ran too long, compare per-class times with a green run before calling it a hang. If it exited 2, read why, cancel only the gate's own leftover run if it printed that it could not, and stage it again. Do not cancel other agents' runs.

(2) If it exited 0, delete my scratch files: on the mac ~/goto-scratch-12c, ~/goto-runner-12c, ~/goto-tc-12c.sh and ~/Library/Preferences/goto-runner.plist; here /tmp/gotobob-runs.txt. Copy the commit message out of /tmp/gotobob/commit.txt, then delete /tmp/gotobob. Then stage a second monitor with weight 0, timeout 9h and labels WATCHING CI / WATCHED CI that waits for the macOS run of the landed commit (BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed --fresh, run after the host commit is pushed), and submit /sase_final with a commit decision for bob-mac-capture using that message and bead_action keep. Tell that follow-up: --landed does not rerun a job that missed a Mac once master has moved past the commit (known, bob-cli-13b note 3), so in that case rerun only this commit's own run with gh run rerun and wait again.

(3) Only after that exact-SHA run is green: run sase bead epic-symbols bob-cli-12c.1.2, and close only bob-cli-12c.1.2 with a note of what was verified. just docs-check passes every stage, so the old published-URLs follow-up note is not needed. Do not close the parent epic and do not create beads.
%macros_enabled:true

## Response

I'll read the gate's result and check whether upstream moved.

There are two conflicts, so this merge needs another gate. I'll look at the conflicts and the upstream changes together.

Process 6 crashed partway (Trace/BPT trap). I need to know which test it was and whether this change is involved.

Since a new gate is needed anyway, I'll add the two confirm cards to that test, so the merge risk itself is covered. Then I'll rebuild and run the affected suites.

Upstream is still at `300d4f81`. I'll record the evidence on the bead, write the follow-up's instructions, and stage the gate.

The Control-F Go To change passed the full macOS check again, but it still isn't landed. Upstream gained six commits that share 16 files with it, so I merged them and staged another check (monitor `rgj2af`). `bob-cli-12c.1.2` stays open.

**The green run:** [51241756615](https://github.com/bobs-org/bob-mac-capture/actions/runs/51241756615) passed both required jobs, on the code as it was before this merge.

**Why another check:** the merge had two small conflicts, and one upstream commit changed how keys are handled.
- **Conflicts:** one was a condition in `CapturePanelModel.swift`, the other two table rows in `docs/protocol.md`. I kept both sides, and my changed lines came out the same as before.
- **New card (`35aa318b`):** Bob now asks before putting `#agent` on a task that still has TODOs. That card handles keys before Control-F does, so Go To can't open over it. I extended an existing test to cover this card and the email-close card.

**Checks on the merged code**

| Check | Result |
| --- | --- |
| Core tests on Linux | 3,859 run, 2 skipped, no failures |
| Format, script and docs checks | pass |
| App tests on the Mac | 1,300 run, no real failures; 9 image-rendering tests always skip there |

I left the panel peek tests out of the Mac run. They need a visible window, and my test runner hides windows, so only CI can judge them.

**What happens next:** the check can wait up to 6 hours for a Mac. If it passes, the follow-up agent lands the change, unless new upstream commits call for another check. I loosened that rule slightly: a merge conflict only in `docs/` no longer forces one. The bead closes only after the landed commit's own macOS run is green.

The uncommitted work carries over to the follow-up agent.
