%queue(weight=1)
#fork:bob-cli-12d.1.4--plan
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
cd /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15 && until git -C sase/repos/linked/bob-mac-capture fetch -q origin && git -C sase/repos/linked/bob-mac-capture grep -q today_walk origin/master -- Sources/CaptureCore/CaptureAgendaModels.swift || [ "$(sase bead read bob-cli-129.1.3 -N -f json -r "Poll prerequisite status" | jq -r .issue.status)" = closed ]; do sleep 300; done; git -C sase/repos/linked/bob-mac-capture log --oneline -5 origin/master
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-22T08:56:11.645577+00:00 |
| **Finished** | 2026-12-22T09:47:34.333964Z |
| **Elapsed** | 50m 44s of a 12h 0m 0s budget |
| **Output** | 1 KiB · evidence refs: `file:monitor-diagnostic-manifest:19xes96bpfy9`, `file:monitor-retained-log:19xes96bpfy9` · raw output omitted: `facts_only` · full log: `sase monitor show 19xes96bpfy9 --all-lines` |

**Why this was monitored:** Wait for the bob-cli-129.1.3 t mark to land in bob-mac-capture before landing the a mark on top of it

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/authored-c55d6a5c5805d5a4.json`

**Checkpoint (JSON):**

```text
{
  "author": {
    "actor_id": "bob-cli-12d.1.4",
    "actor_kind": "user"
  },
  "constraints": [
    "Never commit bob-cli-129.1.3's changes. The dirty tree in the linked bob-mac-capture clone is their CI snapshot plus my delta.",
    "No Swift lands without Scripts/macos-ci-check, and the phase never closes before exact-SHA macOS CI is green.",
    "Do not close the parent epic. Do not edit memory notes in this phase."
  ],
  "coverage": [],
  "findings": [
    "My delta alone is refs/scratch/12d14-base..refs/scratch/12d14-work in the linked clone, with a copy in /tmp/12d14-delta.patch.",
    "Everything checkable without CI passed on the combined tree (see the PROGRESS note on the bead).",
    "protocol.md sits exactly at the 6000-word reference cap, so any added word there needs a trim.",
    "The docs gate took about 13 minutes on a cold cache; run it alongside the other checks.",
    "The Mac scratch runner sources are in /tmp/12d14-run (XCTest shim, main.swift, run.sh) and expect a debug-built copy at mac:/tmp/bmc-12d14. The athena copy with a warm build is ~/tmp/bmc-12d14."
  ],
  "kind": "authored_checkpoint",
  "objective": "Land phase bob-cli-12d.1.4, the `a` agent mark in bob-mac-capture, on top of the landed bob-cli-129.1.3 `t` mark, then close only bob-cli-12d.1.4.",
  "remaining_work": [
    "Reset the linked clone to origin/master and apply only my delta.",
    "Rerun portable-check, docs-check and the Mac scratch typecheck and bundle on the rebased tree.",
    "Run the macOS gate, land, watch exact-SHA CI, delete the scratch refs and copies, close the bead."
  ],
  "schema_version": 1,
  "source_refs": [],
  "unresolved_decisions": []
}
```


## Your next action

Finish bead bob-cli-12d.1.4. Read its PROGRESS note first. In the linked clone sase/repos/linked/bob-mac-capture, check that bob-cli-129.1.3's t mark is on origin/master (today_walk in Sources/CaptureCore/CaptureAgendaModels.swift). If it is not (timeout, or the bead was canceled), read that bead and decide whether to wait again or land without t; do not land its code yourself. If it is: confirm refs/scratch/12d14-work exists, then git reset --hard origin/master and remove only the untracked files that git ls-tree lists in that ref, then apply my delta with git diff --binary refs/scratch/12d14-base refs/scratch/12d14-work | git apply --3way, and git reset to unstage. The diff against origin/master must hold only the a mark. Rerun in parallel: lint, build and tests on athena in ~/tmp/bmc-12d14 (rsync without .build and .git), docs-check with BOB_CLI_DIR set to the bob-cli workspace, and the Mac scratch typecheck-tests and bundle, then delete the Mac copy. Then stage Scripts/macos-ci-check from the linked clone through sase monitor start with profile verify and a timeout above its deadline; macOS runners are queueing for over an hour, so raise BOB_MACOS_CI_TOTAL_SECONDS (for example 14400). When it is green, submit /sase_final with a commit decision for bob-mac-capture: feat(agenda): show tasks whose agents need you beside the walk marks. Keep the bead open for that commit, then watch the exact-SHA master run with Scripts/macos-ci-check --landed, delete refs/scratch/12d14-base, refs/scratch/12d14-work and athena:~/tmp/bmc-12d14, run sase bead epic-symbols bob-cli-12d.1.4, and close only bob-cli-12d.1.4 with a note of what was verified.
%macros_enabled:true