%queue(weight=1)
#fork:bob-cli-12c.1.2--c
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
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

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T10:59:21.957892+00:00 |
| **Finished** | 2026-12-23T11:54:36.318823Z |
| **Elapsed** | 54m 40s of a 9h 0m 0s budget |
| **Output** | 14 KiB · evidence refs: `file:monitor-diagnostic-manifest:2a4mh9k6211y`, `file:monitor-retained-log:2a4mh9k6211y` · raw output omitted: `facts_only` · full log: `sase monitor show 2a4mh9k6211y --all-lines` |

**Why this was monitored:** bob-cli-12c.1.2: wait for the macOS CI run of the landed Control-F Go To commit 1171adc6, rerunning it when GitHub finds no Mac

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-436b46cdbfcce96f.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "R=repos/bobs-org/bob-mac-capture; RUN=51304997820; n=0\nmissed_mac() {\n  for j in $(gh api \"$R/actions/runs/$RUN/jobs\" --jq '.jobs[] | select(.conclusion == \"cancelled\" and (.steps | length) == 0) | .id'); do\n    gh api \"$R/check-runs/$j/annotations\" --jq '.[].message' | grep -q \"not acquired by Runner\" && return 0\n  done\n  return 1\n}\nwhile :; do\n  BOB_MACOS_CI_QUEUE_SECONDS=21600 Scripts/macos-ci-check --landed 1171adc6222c13975729d528862e41978ddf0558 --fresh\n  rc=$?\n  [ \"$rc\" = 2 ] && [ \"$n\" -lt 5 ] && missed_mac || exit \"$rc\"\n  n=$((n+1)); echo \"missed a Mac; rerun $n of 5 of run $RUN\"\n  gh run rerun \"$RUN\" --failed || exit 2\n  sleep 60\ndone",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-12c.1.2--mon-b",
    "monitor_id": "2a4mh9k6211y",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223053441:72b49960f27fbf31"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:1face74a1498ae524acd2d7b13bf2b3cbae65806bc43889a3a18a73880605b3c",
    "starter_agent": "bob-cli-12c.1.2--c",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223053441"
  },
  "recorded_at_epoch": 1798023595.5539029,
  "schema_version": 1
}
```


## Your next action

Continue phase bead bob-cli-12c.1.2 in the linked repo bob-mac-capture. Never commit or push by hand. The Control-F Go To change has landed: commit 1171adc6222c13975729d528862e41978ddf0558 ("feat(capture)!: open Go To with Control-F over the untouched draft") is confirmed on origin/master, and the worktree is clean. This monitor waited for that commit's own macOS run, https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820.

Attempt 1 of that run passed scripts, but GitHub never found a Mac for the macos job ("not acquired by Runner"), so no app code ran. Attempt 2 reran only the macos job. This monitor's command reruns it again by itself, at most 5 times, but only when that same annotation is present. --landed does not do so once master has moved past the commit (known, bob-cli-13b note 3).

Verified before landing: macOS gate run 51274361308 was green in macos and scripts on base 300d4f81, and Scripts/macos-ci-check proved the clean rebase onto 9bd9fdb9. The combined files had not run on macOS CI until this landed run. Bead note 8 has the details.

(1) If it exited 0: run sase bead epic-symbols bob-cli-12c.1.2 from the bob-cli checkout and deal with anything it lists for this phase. Then close only bob-cli-12c.1.2 with sase bead close and a note of what was verified: the landed SHA and its run URL, gate run 51274361308, and the checks in bead note 8. Do not close the parent epic and do not create beads; record any follow-up as a PROPOSED FOLLOW-UP note on this bead.

(2) If it exited 1: read every red step. These known upstream flakes are noted on the bead and not caused by this change: CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence, SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps (line 139 only), and CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane. If they are the only failures, rerun only this commit's own run with gh run rerun 51304997820 --failed and stage this same command again (sase monitor show prints it). Any other failure is real: fix it in the worktree on top of current origin/master, check it as AGENTS.md describes (just portable-check on this host; a scratch copy on the mac with bundle.sh and just typecheck-tests, deleted afterwards), run Scripts/macos-ci-check through a monitor, and land the fix as a new commit through /sase_final. If a test step ran too long, compare per-class times with a green run before calling it a hang.

(3) If it exited 2 or timed out: read why. If the run is still queued, stage this same command again without a rerun. If all 5 reruns missed a Mac, GitHub is short of Macs: rerun the run once more and stage the command again. If someone cancelled the run by hand, find out why before rerunning it. Do not cancel or rerun other agents' runs.

Keep the bead open until that exact-SHA run is green.
%macros_enabled:true