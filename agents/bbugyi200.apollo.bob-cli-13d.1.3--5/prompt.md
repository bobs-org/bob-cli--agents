%queue(weight=1)
#fork:bob-cli-13d.1.3--4
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
export BOB_MACOS_CI_QUEUE_SECONDS=28800 BOB_MACOS_CI_TOTAL_SECONDS=36000; sha=790c7073eb64421ae5047163ba84d3c4ab69b911; run=51261584803; repo=bobs-org/bob-mac-capture; n=0; while :; do Scripts/macos-ci-check --landed "$sha"; rc=$?; [ "$rc" -eq 2 ] && [ "$n" -lt 4 ] || exit "$rc"; job=$(gh run view "$run" --repo "$repo" --json jobs --jq '.jobs[]|select(.name=="macos" and .conclusion=="cancelled" and (.steps|length)==0)|.databaseId'); [ -n "$job" ] || { echo "exit 2 was not a missed Mac; stopping"; exit 2; }; gh api "repos/$repo/check-runs/$job/annotations" --jq '.[].message' | grep -qi 'not acquired by runner' || { echo "GitHub did not confirm a missed Mac for job $job; stopping"; exit 2; }; n=$((n+1)); echo "no Mac picked up job $job; restart $n of 4"; gh run rerun --job "$job" --repo "$repo" || exit 2; sleep 30; done
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T06:39:51.987024+00:00 |
| **Finished** | 2026-12-23T07:43:16.751495Z |
| **Elapsed** | 1h 2m 30s of a 11h 0m 0s budget |
| **Output** | 14 KiB · evidence refs: `file:monitor-diagnostic-manifest:c67k9ja8ygcb`, `file:monitor-retained-log:c67k9ja8ygcb` · raw output omitted: `facts_only` · full log: `sase monitor show c67k9ja8ygcb --all-lines` |

**Why this was monitored:** Verify macOS CI on the landed bob-mac-capture commit 790c7073 for bob-cli-13d.1.3, restarting its job when no Mac picks it up

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-9388c866804cf296.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "export BOB_MACOS_CI_QUEUE_SECONDS=28800 BOB_MACOS_CI_TOTAL_SECONDS=36000; sha=790c7073eb64421ae5047163ba84d3c4ab69b911; run=51261584803; repo=bobs-org/bob-mac-capture; n=0; while :; do Scripts/macos-ci-check --landed \"$sha\"; rc=$?; [ \"$rc\" -eq 2 ] && [ \"$n\" -lt 4 ] || exit \"$rc\"; job=$(gh run view \"$run\" --repo \"$repo\" --json jobs --jq '.jobs[]|select(.name==\"macos\" and .conclusion==\"cancelled\" and (.steps|length)==0)|.databaseId'); [ -n \"$job\" ] || { echo \"exit 2 was not a missed Mac; stopping\"; exit 2; }; gh api \"repos/$repo/check-runs/$job/annotations\" --jq '.[].message' | grep -qi 'not acquired by runner' || { echo \"GitHub did not confirm a missed Mac for job $job; stopping\"; exit 2; }; n=$((n+1)); echo \"no Mac picked up job $job; restart $n of 4\"; gh run rerun --job \"$job\" --repo \"$repo\" || exit 2; sleep 30; done",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-13d.1.3--mon-3",
    "monitor_id": "c67k9ja8ygcb",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223013357:23aa2f43c63a43bc"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:90a43c10e435d709b610bec0f68e7dd70117835a6863c087a9b9fed021230fed",
    "starter_agent": "bob-cli-13d.1.3--4",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223013357"
  },
  "recorded_at_epoch": 1798008046.156632,
  "schema_version": 1
}
```


## Your next action

Continue phase bead bob-cli-13d.1.3. The bob-mac-capture change "feat(agenda): paint the GMAIL review group in the NEW red" is on origin/master as 790c7073eb64421ae5047163ba84d3c4ab69b911. The same change passed Scripts/macos-ci-check before landing (run 51246133384, on base 562830e3). Its own master run is https://github.com/bobs-org/bob-mac-capture/actions/runs/51261584803. Attempt 1 was cancelled before any step ran because no Mac picked up the job, so attempt 2 was requested by hand. The monitored loop runs Scripts/macos-ci-check --landed 790c7073 and restarts the macos job up to 4 more times, only when the GitHub annotation confirms no runner took it. A plain --landed on a finished cancelled run exits 2 at once, because the script does not restart runs once master has moved.
If it exited 0: fetch in the bob-mac-capture checkout, check that origin/master still contains 790c7073, run sase bead epic-symbols bob-cli-13d.1.3, then close only bob-cli-13d.1.3 with a --note of what was verified, including the commit SHA, the run URL and the attempt number.
If it exited 1: read every red step and fix real failures. Land the fix by rerunning Scripts/macos-ci-check through /sase_monitor with -w 0 and the prefix BOB_MACOS_CI_QUEUE_SECONDS=28800 BOB_MACOS_CI_TOTAL_SECONDS=36000, then submit /sase_final with a commit decision for bob-mac-capture, then check --landed on the new commit. Do not close.
If it exited 2 or timed out: find out why from the log. The child commit 35aa318b contains 790c7073 and leaves its four files unchanged; its master run 51262110328 was already testing on a Mac. Read that result with Scripts/macos-ci-check --landed 35aa318b and record it on the bead as supporting evidence, but do not present it as the result for 790c7073. Then restart the missed job and rerun --landed 790c7073 the same way. Do not close.
Never close the bead while macOS CI is unverified. Do not close the parent epic or create beads. For docs, run just docs-check with BOB_BIN=/home/bryan/.cargo/bin/bob, or it rebuilds bob from scratch in the shared compile queue.
%macros_enabled:true