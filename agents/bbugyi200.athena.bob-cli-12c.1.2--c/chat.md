# Chat History - ace-run (bob-cli-12c.1.2--c)

- **TIMESTAMP:** 2026-12-23 05:59:49 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-12c.1.2--c

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: 2a4mh9k6211y
Inspect with: sase monitor show 2a4mh9k6211y
Monitor turn: bob-cli-12c.1.2--mon-b
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture

Command:

```sh
R=repos/bobs-org/bob-mac-capture; RUN=51304997820; n=0
missed_mac() {
  for j in $(gh api "$R/actions/runs/$RUN/jobs" --jq '.jobs[] | select(.conclusion == "cancelled" and (.steps | length) == 0) | .id'); do
    gh api "$R/check-runs/$j/annotations" --jq '.[].message' | grep -q "not acquired by Runner" && return 0
  done
  return 1
}
while :; do
  BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed 1171adc6222c13975729d528862e41978ddf0558 --fresh
  rc=$?
  [ "$rc" = 2 ] && [ "$n" -lt 5 ] && missed_mac || exit "$rc"
  n=$((n+1)); echo "missed a Mac; rerun $n of 5 of run $RUN"
  gh run rerun "$RUN" --failed || exit 2
  sleep 60
done
```

Reason:

bob-cli-12c.1.2: wait for the macOS CI run of the landed Control-F Go To commit 1171adc6, rerunning it when GitHub finds no Mac

Next action:

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The Control-F Go To change has landed: commit 1171adc6222c13975729d528862e41978ddf0558 ("feat(capture)!: open Go To with Control-F over the untouched draft") is confirmed on origin/master, and the worktree is clean. This monitor waited for that commit's own macOS run, https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820.

Attempt 1 of that run passed scripts, but GitHub never found a Mac for the macos job ("not acquired by Runner"), so no app code ran. Attempt 2 reran only the macos job. This monitor's command reruns it again by itself, at most 5 times, but only when that same annotation is present. --landed does not do so once master has moved past the commit (known, bob-cli-13b note 3).

Verified before landing: macOS gate run 51274361308 was green in macos and scripts on base 300d4f81, and Scripts/macos-ci-check proved the clean rebase onto 9bd9fdb9. The combined files had not run on macOS CI until this landed run. Bead note 8 has the details.

(1) If it exited 0: run sase bead epic-symbols bob-cli-12c.1.2 from the bob-cli checkout and deal with anything it lists for this phase. Then close only bob-cli-12c.1.2 with sase bead close and a note of what was verified: the landed SHA and its run URL, gate run 51274361308, and the checks in bead note 8. Do not close the parent epic and do not create beads; record any follow-up as a PROPOSED FOLLOW-UP note on this bead.

(2) If it exited 1: read every red step. These known upstream flakes are noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If they are the only failures, rerun only this commit's own run with gh run rerun 51304997820 --failed and stage this same command again (sase monitor show prints it). Any other failure is real: fix it in the worktree on top of current origin/master, check it as AGENTS.md describes (just portable-check on this host; a scratch copy on the mac with bundle.sh and just typecheck-tests, deleted afterwards), run Scripts/macos-ci-check through a monitor, and land the fix as a new commit through /sase_final. If a test step ran too long, compare per-class times with a green run before calling it a hang.

(3) If it exited 2 or timed out: read why. If the run is still queued, stage this same command again without a rerun. If all 5 reruns missed a Mac, GitHub is short of Macs: rerun the run once more and stage the command again. If someone cancelled the run by hand, find out why before rerunning it. Do not cancel or rerun other agents' runs.

Keep the bead open until that exact-SHA run is green.


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:27e17b056bbcb0014f1aad3b952d5856`

- **Node:** `agent-delta:20261223040317:17d9c79ffe0380ca`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261223040317:17d9c79ffe0380ca.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-4743b9570d64aa36.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:bob-cli-12c.1.2--a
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
| **Started** | 2026-12-23T07:16:46.277134+00:00 |
| **Finished** | 2026-12-23T09:01:27.929022Z |
| **Elapsed** | 1h 44m 9s of a 9h 0m 0s budget |
| **Output** | 17 KiB · evidence refs: `file:monitor-diagnostic-manifest:rgj2af0a9exk`, `file:monitor-retained-log:rgj2af0a9exk` · raw output omitted: `facts_only` · full log: `sase monitor show rgj2af0a9exk --all-lines` |

**Why this was monitored:** bob-cli-12c.1.2: check the uncommitted Control-F Go To change, merged onto 300d4f81, on macOS CI before landing it

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-16cf42fe9de91f58.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-12c.1.2--mon-9",
    "monitor_id": "rgj2af0a9exk",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223013105:9088781e76101d6a"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:e039c604a29175af8ea6178e681a0e018c5db72116a75a2d9a2aecfd25003dfb",
    "starter_agent": "bob-cli-12c.1.2--a",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223013105"
  },
  "recorded_at_epoch": 1798010238.8902469,
  "schema_version": 1
}
```


## Your next action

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
% macros_enabled:true

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-4743b9570d64aa36.json;covered=agent-delta%3A20261223040317%3A17d9c79ffe0380ca-->
I'll read the gate's result and check whether upstream moved.

The gate is green (run 51274361308). Upstream has two new commits that share three files, so I'll back up, merge, and read what they changed.

Upstream moved again: `9bd9fdb9` changes the macOS check itself, which decides how I land and wait. I'll read it before doing anything else.

No shared files this time, and the new gate can now prove for itself that a green check survives a clean rebase. That fits this case, so I'll merge it and see how it decides.

Both machines are clean, upstream hasn't moved, and only this change is in the worktree. Next I'll stage the monitor for the landed commit.

The Control-F Go To change passed the full macOS check and is submitted for landing. The host commits and pushes it when this turn ends. `bob-cli-12c.1.2` stays open until the landed commit's own macOS run is green.

**The green run:** [51274361308](https://github.com/bobs-org/bob-mac-capture/actions/runs/51274361308) passed both required jobs.

**Upstream moved again:** three new commits arrived while it ran. They merged without conflicts, my changed lines are identical, and none of them touches Go To or how keys are routed.
- **Ctrl-A and Ctrl-E** now wrap around a multi-line draft. This can't disturb Go To, because the open card ignores caret moves.
- **Saving snippets** gained groundwork that isn't visible in the app yet.
- **The macOS check itself** can now prove that a green result survives a clean rebase. It confirmed that for this change, so I didn't need another long run before landing.

**Checks on the merged code**

| Check | Result |
| --- | --- |
| Core tests on Linux | 3,910 run, 2 skipped, no failures |
| Format, script and docs checks | pass |
| App tests on the Mac | 1,320 run, no real failures; 9 image-rendering tests always skip there |

I ran these before the third commit arrived. It only touches the check script, its tests and one docs page, so afterwards I reran just the script tests, which passed.

**What happens next:** the exact combined code hasn't been through macOS CI yet. Monitor `pd9ek2` waits up to 9 hours for the landed commit's own run. If that run is green, the follow-up agent closes the bead. If it fails, the agent fixes the problem or reruns that commit's checks.

I deleted my scratch files on the Mac and here.
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
git log -1 --format=%s | grep -qF "open Go To with Control-F" || { echo "HEAD is not the Go To commit:"; git log -1 --oneline; git status --short | head -20; exit 2; }; BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed --fresh
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 2 |
| **Started** | 2026-12-23T10:03:56.492792+00:00 |
| **Finished** | 2026-12-23T10:34:01.300213Z |
| **Elapsed** | 28m 2s of a 9h 0m 0s budget |
| **Output** | 3 KiB · evidence refs: `file:monitor-diagnostic-manifest:pd9ek20wfsmf`, `file:monitor-retained-log:pd9ek20wfsmf` · full log: `sase monitor show pd9ek20wfsmf --all-lines` |

**Why this was monitored:** bob-cli-12c.1.2: wait for the macOS CI run of the landed Control-F Go To commit

## Last 200 lines of output
<!--sase:budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
sase: running unwrapped (no profile (monitor.tool_wrap is verify))
macos-ci-check: repository bobs-org/bob-mac-capture
macos-ci-check: landed SHA 1171adc6222c13975729d528862e41978ddf0558
macos-ci-check: ci.yml: found https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820
macos-ci-check: ci.yml: queued (3s elapsed, 5340s left to run)
macos-ci-check: ci.yml: queued (19s elapsed, 5324s left to run)
macos-ci-check: ci.yml: queued (36s elapsed, 5308s left to run)
macos-ci-check: ci.yml: queued (52s elapsed, 21600s left to queue)
macos-ci-check: ci.yml: queued (96s elapsed, 21556s left to queue)
macos-ci-check: ci.yml: queued (147s elapsed, 21505s left to queue)
macos-ci-check: ci.yml: queued (185s elapsed, 21467s left to queue)
macos-ci-check: ci.yml: queued (239s elapsed, 21413s left to queue)
macos-ci-check: ci.yml: queued (282s elapsed, 21369s left to queue)
macos-ci-check: ci.yml: queued (332s elapsed, 21320s left to queue)
macos-ci-check: ci.yml: queued (384s elapsed, 21268s left to queue)
macos-ci-check: ci.yml: queued (430s elapsed, 21222s left to queue)
macos-ci-check: ci.yml: queued (467s elapsed, 21185s left to queue)
macos-ci-check: ci.yml: queued (508s elapsed, 21144s left to queue)
macos-ci-check: ci.yml: queued (553s elapsed, 21099s left to queue)
macos-ci-check: ci.yml: queued (591s elapsed, 21061s left to queue)
macos-ci-check: ci.yml: queued (643s elapsed, 21009s left to queue)
macos-ci-check: ci.yml: queued (691s elapsed, 20960s left to queue)
macos-ci-check: ci.yml: queued (741s elapsed, 20911s left to queue)
macos-ci-check: ci.yml: queued (779s elapsed, 20873s left to queue)
macos-ci-check: ci.yml: queued (828s elapsed, 20823s left to queue)
macos-ci-check: ci.yml: queued (879s elapsed, 20773s left to queue)
macos-ci-check: ci.yml: queued (919s elapsed, 20733s left to queue)
macos-ci-check: ci.yml: queued (960s elapsed, 20692s left to queue)
macos-ci-check: ci.yml: queued (1009s elapsed, 20643s left to queue)
macos-ci-check: ci.yml: queued (1053s elapsed, 20599s left to queue)
macos-ci-check: ci.yml: queued (1105s elapsed, 20547s left to queue)
macos-ci-check: ci.yml: queued (1157s elapsed, 20495s left to queue)
macos-ci-check: ci.yml: queued (1197s elapsed, 20455s left to queue)
macos-ci-check: ci.yml: queued (1238s elapsed, 20413s left to queue)
macos-ci-check: ci.yml: queued (1280s elapsed, 20372s left to queue)
macos-ci-check: ci.yml: queued (1324s elapsed, 20328s left to queue)
macos-ci-check: ci.yml: queued (1366s elapsed, 20285s left to queue)
macos-ci-check: ci.yml: queued (1410s elapsed, 20242s left to queue)
macos-ci-check: ci.yml: queued (1457s elapsed, 20194s left to queue)
macos-ci-check: ci.yml: queued (1508s elapsed, 20144s left to queue)
macos-ci-check: ci.yml: queued (1551s elapsed, 20101s left to queue)
macos-ci-check: ci.yml: queued (1595s elapsed, 20057s left to queue)
macos-ci-check: ci.yml: queued (1634s elapsed, 20018s left to queue)
macos-ci-check: ci.yml: https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820
macos-ci-check: required job macos (cancelled)
  no steps reported
macos-ci-check: required job scripts (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: ci.yml: cancelled before any step ran: macos; not retried: master no longer points at 1171adc6222c13975729d528862e41978ddf0558
```

<!--sase:budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-76e846c1d59c06ba.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "git log -1 --format=%s | grep -qF \"open Go To with Control-F\" || { echo \"HEAD is not the Go To commit:\"; git log -1 --oneline; git status --short | head -20; exit 2; }; BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed --fresh",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-12c.1.2--mon-a",
    "monitor_id": "pd9ek20wfsmf",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223040317:17d9c79ffe0380ca"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:0130db50850c88de5a8d71e75fdcc3e25e69a4738d43ab90e8f95e07c3d4f1e5",
    "starter_agent": "bob-cli-12c.1.2--b",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223040317"
  },
  "recorded_at_epoch": 1798020359.1589818,
  "schema_version": 1
}
```


## Your next action

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The previous turn declared the Control-F Go To change ("feat(capture)!: open Go To with Control-F over the untouched draft") for the host to commit and push, and this monitor waited for the macOS run of that landed commit.

What was verified before landing: macOS gate run 51274361308 was green in macos and scripts on base 300d4f81. The change was then moved, without conflicts, onto 9bd9fdb9, and Scripts/macos-ci-check exited 0 by proving that rebase. The combined files had not run on macOS CI until this landed run. Bead note 8 has the details.

First confirm what landed: the log's "landed SHA" line must name the Go To commit, and that commit must be on origin/master (git fetch, then git merge-base --is-ancestor). If the monitor printed "HEAD is not the Go To commit", or the commit is not on origin/master, the host commit or push did not happen: read git status and git log. If the change is still uncommitted in the worktree, run git fetch, merge onto origin/master if it moved (stash -u, merge --ff-only, pop), run Scripts/macos-ci-check (it exits 0 at once when a clean rebase of the green snapshot gives the same files, otherwise it starts a real run, so start it through a monitor), stage this same landed check again, and submit /sase_final with a commit decision for bob-mac-capture.

(1) If it exited 0: run sase bead epic-symbols bob-cli-12c.1.2 from the bob-cli checkout and deal with anything it lists for this phase. Then close only bob-cli-12c.1.2 with sase bead close and a note of what was verified: the landed SHA and its run URL, gate run 51274361308, and the checks in bead note 8. Do not close the parent epic and do not create beads; record any follow-up as a PROPOSED FOLLOW-UP note on this bead.

(2) If it exited 1: read every red step. These known upstream flakes are noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If they are the only failures, rerun only this commit's own run with gh run rerun RUN --failed and stage this same check again, with the landed SHA after --landed. Any other failure is real: fix it in the worktree, check it as AGENTS.md describes (just portable-check on this host; a scratch copy on the mac with bundle.sh and just typecheck-tests, deleted afterwards), run Scripts/macos-ci-check through a monitor, and land the fix as a new commit through /sase_final. If a test step ran too long, compare per-class times with a green run before calling it a hang.

(3) If it exited 2: read why. --landed does not rerun a job that missed a Mac once master has moved past the commit (known, bob-cli-13b note 3). In that case rerun only this commit's own run with gh run rerun RUN --failed, and stage this same check again with the landed SHA after --landed. Do not cancel or rerun other agents' runs.

Keep the bead open until that exact-SHA run is green. The scratch copies on the mac and in /tmp are already deleted.
%macros_enabled:true

## Response

The scripts job passed, but the macos job was cancelled before it got a Mac, because master had already moved on. I'll confirm what landed and look at that run.

The annotation confirms it: GitHub never found a Mac runner, so no code ran and nothing failed. I'll rerun only this commit's own cancelled job, then check that `--landed` follows the new attempt.

The loop behaves as intended: it reruns only confirmed missed Macs, and passes a pass, a real failure, a queue timeout or a manual cancel straight through. Now I'll stage it.

It's staged. I'll clean up my scratch files and check what the host needs before I finish.

The Control-F Go To change is on `origin/master` as `1171adc6`, but its macOS test run hasn't happened yet. `bob-cli-12c.1.2` stays open until that run is green.

**Why the check failed:** GitHub never found a Mac for the macos job and cancelled it after about 28 minutes, before any step ran. No app code was tested, so this says nothing against the change. The scripts job passed.

**Rerun:** I restarted only the cancelled job, in [the same run](https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820). It was still waiting for a Mac when I last checked.

**What happens next:** monitor `2a4mh9` starts when this turn ends and waits up to 9 hours for the result.
- **No Mac again:** the check script doesn't retry this once master has moved past the commit, and one docs commit already has. The monitor now reruns the job itself, up to 5 times, and only when GitHub gives that same reason.
- **Green:** the follow-up agent closes the bead.
- **Real failure:** the follow-up agent fixes it and lands the fix as a new commit.

I changed no files in either repo this turn, so there is nothing to commit.
