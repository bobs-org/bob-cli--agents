%queue(weight=1)
#fork:bob-cli-121.2--plan
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
sha=$(git log -1 --format=%H -- Sources/CaptureCore/CapturePeekPolicy.swift); [ -n "$sha" ] || { echo "no Peek commit in this checkout"; exit 3; }; echo "Peek commit $sha"; run=; for i in $(seq 1 40); do run=$(gh run list -R bobs-org/bob-mac-capture --commit "$sha" --branch master --workflow CI --json databaseId --jq ".[0].databaseId // empty"); [ -n "$run" ] && break; sleep 30; done; [ -n "$run" ] || { echo "no master CI run for $sha"; exit 4; }; echo "run $run"; gh run watch "$run" -R bobs-org/bob-mac-capture --exit-status --interval 60 >/dev/null 2>&1; rc=$?; gh run view "$run" -R bobs-org/bob-mac-capture --json conclusion,headSha,url,jobs --jq "{conclusion,headSha,url,steps:[.jobs[].steps[]|{name,conclusion}]}"; exit $rc
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-22T03:11:41.878471+00:00 |
| **Finished** | 2026-12-22T04:02:41.985189Z |
| **Elapsed** | 49m 37s of a 2h 0m 0s budget |
| **Output** | 1 KiB · evidence refs: `file:monitor-diagnostic-manifest:zvgg43pkhy5d`, `file:monitor-retained-log:zvgg43pkhy5d` · raw output omitted: `facts_only` · full log: `sase monitor show zvgg43pkhy5d --all-lines` |

**Why this was monitored:** Watch bob-mac-capture master CI for the exact pushed Peek commit before closing bob-cli-121.2

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-b0fb0570503be6ce.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "sha=$(git log -1 --format=%H -- Sources/CaptureCore/CapturePeekPolicy.swift); [ -n \"$sha\" ] || { echo \"no Peek commit in this checkout\"; exit 3; }; echo \"Peek commit $sha\"; run=; for i in $(seq 1 40); do run=$(gh run list -R bobs-org/bob-mac-capture --commit \"$sha\" --branch master --workflow CI --json databaseId --jq \".[0].databaseId // empty\"); [ -n \"$run\" ] && break; sleep 30; done; [ -n \"$run\" ] || { echo \"no master CI run for $sha\"; exit 4; }; echo \"run $run\"; gh run watch \"$run\" -R bobs-org/bob-mac-capture --exit-status --interval 60 >/dev/null 2>&1; rc=$?; gh run view \"$run\" -R bobs-org/bob-mac-capture --json conclusion,headSha,url,jobs --jq \"{conclusion,headSha,url,steps:[.jobs[].steps[]|{name,conclusion}]}\"; exit $rc",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-121.2--mon",
    "monitor_id": "zvgg43pkhy5d",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261221205210:ba8beb5bc7ad78fa"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:76d26b6a232c1bc4a4049de51c3b64a760bd05c86249cef35a9799cdb5428775",
    "starter_agent": "bob-cli-121.2--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/21/20261221205210"
  },
  "recorded_at_epoch": 1797909185.1062808,
  "schema_version": 1
}
```


## Your next action

Finish phase bead bob-cli-121.2. The Peek code, docs, tests and phase notes are done; do not redo them. If the watched run is green, confirm that its SHA is the Peek commit on bob-mac-capture master and that Build and Test passed, run `sase bead epic-symbols bob-cli-121.2`, then close only that bead with `sase bead close bob-cli-121.2 --note "<what you verified>"`. If the run is red only because of SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix (a known flake noted on bob-cli-11y.7 and bob-cli-11x.7), rerun the failed job with gh and watch it with another monitor. If CapturePanelPeekTests or anything else Peek touches failed, open bob-mac-capture with /sase_repo, fix it, gate it with Scripts/macos-ci-check, land it through /sase_final, and watch the new SHA. If no run was found, check whether the commit reached origin/master. Never close the phase while its macOS Build is unverified, and never close the parent epic. In the final report, say that after-install latency and the look of Peek on the Mac are unmeasured.
%macros_enabled:true