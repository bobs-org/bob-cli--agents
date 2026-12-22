%queue(weight=1)
#fork:bob-cli-11y.6--4
%model:grok-4.6@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
/tmp/wait-then-rerun-exact-sha.sh
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-21T21:12:56.843198+00:00 |
| **Finished** | 2026-12-21T22:01:43.666798Z |
| **Elapsed** | 47m 54s of a 2h 0m 0s budget |
| **Output** | 296 KiB · evidence refs: `file:monitor-diagnostic-manifest:fmheth29cvdk`, `file:monitor-retained-log:fmheth29cvdk` · raw output omitted: `facts_only` · full log: `sase monitor show fmheth29cvdk --all-lines` |

**Why this was monitored:** Post-push exact-SHA macOS run for bob-cli-11y.6 Closed/Open picker chrome

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/authored-f47ed4a2077f9571.json`

**Checkpoint (JSON):**

```text
{
  "author": {
    "actor_id": "bob-cli-11y.6",
    "actor_kind": "user"
  },
  "constraints": [
    "bob-cli-11y.6 is already closed. Do not reopen it. Never sase bead open. Do not close parent epic bob-cli-11y or any ancestor.",
    "Do not create beads. Record leftover work as PROPOSED FOLLOW-UP notes on bob-cli-11y.6.",
    "Memory edits only in the last epic phase (not this one).",
    "Never edit Cargo.toml versions or CHANGELOG.md.",
    "Do not drop the bob-cli workspace stash \"took closeout clean-base check\".",
    "Open linked repo with sase repo open before reading or editing it.",
    "Queued macos-26 jobs on bobs-org/bob-mac-capture cancel after ~15 minutes with no runner. Wait until no macos-26 job is in_progress or queued before starting macos-ci-check or rerunning master CI.",
    "Do not rewind origin/master. Local HEAD may sit at a830ce43 while origin/master has later commits (94f719df SASE directive expansion at recovery time)."
  ],
  "coverage": [
    "id:3f9a0e508594b92f"
  ],
  "findings": [
    "Scripts/macos-ci-check monitor 0hy6gfvvynv6 completed exit 0 after waiting for leftover macos-26 occupancy. GitHub run 50891647515 (snapshot SHA 854ddc75, parent a830ce43) passed required steps: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall.",
    "Linked bob-mac-capture working tree is clean at a830ce43a1b5d5e62e4b67fc8cfb5534c72cf4d8. No source commit this turn.",
    "origin/master has moved to 94f719df feat(capture): add SASE directive expansion to Mac panel, parented on a830ce43. Local HEAD was left at a830ce43 on purpose for the exact-SHA rerun.",
    "At recovery, macos-26 was occupied by snapshot run 50894270505 (SHA fb6963ef, Test in progress) and master CI 50898908450 (SHA 94f719df) was queued. Those must finish or cancel before rerunning 50885618106, or the rerun will hit the 15-minute queue-cancel.",
    "Cancelled post-push exact-SHA run 50885618106 (job 157068338839) remains the watch target for SHA a830ce43. This monitor waits for a free runner, gh run rerun 50885618106, then gh run watch --exit-status.",
    "Phase bead bob-cli-11y.6 is closed. Parent epic bob-cli-11y remains in_progress.",
    "PROPOSED FOLLOW-UP for Scripts/capture-perf-report and the macos-26 15-minute queue-cancel are already on bob-cli-11y.6."
  ],
  "kind": "authored_checkpoint",
  "objective": "After green Scripts/macos-ci-check for Closed/Open picker chrome, wait for macos-26 to free, rerun cancelled master CI 50885618106 on SHA a830ce43, and watch it to green.",
  "remaining_work": [
    "On green exact-SHA: confirm required macOS steps, report success, submit /sase_final. Do not invent a commit. Do not drop the bob-cli stash took closeout clean-base check.",
    "On red exact-SHA: diagnose from the captured log (after a red Lint Swift formatting step, check later CI steps too). Fix only what failed in bob-mac-capture. Fetch origin/master before committing a fix so later commits such as 94f719df are not rewound. Re-run just portable-check on athena if Swift sources changed; Mac scratch bundle.sh plus just typecheck-tests if BobMacCapture sources or tests changed; just docs-check from the bob-cli workspace if docs changed. Wait until no macos-26 job is in_progress or queued, then restage Scripts/macos-ci-check. Do not commit until that check is green. After green with a dirty tree, submit /sase_final with a commit decision for linked bob-mac-capture (bead_action keep) and restage an exact-SHA watch."
  ],
  "schema_version": 1,
  "source_refs": [
    "ref:fcec1e7067ab0bb6",
    "ref:7769ee7a16fb2533"
  ],
  "unresolved_decisions": []
}
```


## Your next action

You are the follow-up after the post-push exact-SHA macOS watch on bobs-org/bob-mac-capture for bob-cli-11y.6 Closed/Open picker chrome.

bob-cli-11y.6 is already closed. Do not reopen it. Never run sase bead open. Do not close parent epic bob-cli-11y or any ancestor. Do not create beads. Record leftover work as PROPOSED FOLLOW-UP notes on bob-cli-11y.6.

Open the linked repo first: sase repo open bob-mac-capture -r "Continue after exact-SHA macOS CI watch".

Read this monitor's outcome (exit code and retained log). Required macOS coverage is job "macOS 26 SwiftPM" with steps Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall.

This monitor waited until no bobs-org/bob-mac-capture GitHub Actions run was in_progress or queued, then ran `gh run rerun 50885618106 --repo bobs-org/bob-mac-capture` for SHA a830ce43a1b5d5e62e4b67fc8cfb5534c72cf4d8, then `gh run watch --exit-status`. Queued macos-26 jobs on this repo are cancelled after ~15 minutes with no runner, 0 billable time, and no logs. Wait until no macos-26 job is in_progress or queued before starting macos-ci-check or rerunning master CI.

Scripts/macos-ci-check already passed (monitor 0hy6gf, GitHub run 50891647515, snapshot SHA 854ddc75 parented on a830ce43) with every required step green. Linked tree was clean at a830ce43. origin/master had moved to 94f719df (SASE directive expansion) on top of a830ce43; do not rewind master.

If the watch passed (exit 0): confirm those required steps are green and submit /sase_final. Do not commit unless you changed files. Do not drop the bob-cli workspace stash "took closeout clean-base check".

If the watch failed (exit 1 or 2):
- Diagnose from the captured log. After a red Lint Swift formatting step, check later CI steps too.
- Fix only what failed in bob-mac-capture. Fetch origin/master first; land any fix on current master rather than on stale a830ce43.
- Re-run just portable-check on athena if Swift sources changed; Mac scratch bundle.sh plus just typecheck-tests if BobMacCapture sources or tests changed; just docs-check from the bob-cli workspace if docs changed.
- Wait until no macos-26 job is in_progress or queued, then re-stage Scripts/macos-ci-check via sase monitor start from the linked bob-mac-capture cwd (timeout 100m, start-status WATCHING CI, stop-status WATCHED CI). Do not commit until that check is green.
- After green, submit /sase_final with a commit decision for linked bob-mac-capture: feat(capture): present Closed/Open picker chrome with a session snapshot cache. Use bead_action keep. Then restage an exact-SHA watch (WATCHING CI, about 90m, weight 0, gh run watch).

Honor DECISIONS: depends_on_scope=open_only, scope_copy=closed, linked_from_archives=omit, cut_on_selection=yes. Never edit Cargo.toml versions or CHANGELOG.md. Root SASE agent: /sase_final last.
%macros_enabled:true