%queue(weight=1)
#fork:bob-cli-12v--4
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
BOB_MACOS_CI_QUEUE_SECONDS=28800 Scripts/macos-ci-check --landed
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T04:47:02.428800+00:00 |
| **Finished** | 2026-12-23T04:48:40.422823Z |
| **Elapsed** | 8s of a 10h 0m 0s budget |
| **Output** | 754 bytes · evidence refs: `file:monitor-diagnostic-manifest:q3dgs5tzct3s`, `file:monitor-retained-log:q3dgs5tzct3s` · raw output omitted: `facts_only` · full log: `sase monitor show q3dgs5tzct3s --all-lines` |

**Why this was monitored:** Check the landed opaque capture panel commit on macOS CI before closing bob-cli-12v

## Continuation checkpoint

- **Ref:** `sha256:e4f6350fa89c940272a18930cc2cef538cd250dc17560eff27a289d76acde4fa`

_Checkpoint body was unavailable from the frozen ref._

## Your next action

Finish the approved plan from the checkpoint. First confirm in bob-mac-capture that the opaque capture panel commit is on origin/master and note its SHA. If the landed check passed (rc 0): add the notes to bob-cli-12f and bob-cli-12g and leave both open, record sase bead return bob-cli-12v with the landed SHA as evidence, close bob-cli-12v, delete /tmp/bobcap13, and give Bryan the final report. If it failed (rc 1): fix the cause, re-run the affected local checks with /tmp/bobcap13/local.sh, run BOB_MACOS_CI_QUEUE_SECONDS=28800 Scripts/macos-ci-check through /sase_monitor, and land the fix only after it passes. If CI did not finish (rc 2): read the monitor log for the reason and run this same --landed check again through /sase_monitor. Do not close bob-cli-12v without a pass.
%macros_enabled:true