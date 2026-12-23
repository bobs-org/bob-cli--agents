%queue(weight=1)
#fork:bob-cli-13o.6--2
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
Scripts/macos-ci-check --landed
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-23T20:17:17.258886+00:00 |
| **Finished** | 2026-12-23T20:18:57.301859Z |
| **Elapsed** | 6s of a 10h 0m 0s budget |
| **Output** | 767 bytes · evidence refs: `file:monitor-diagnostic-manifest:amxk50y3rf9n`, `file:monitor-retained-log:amxk50y3rf9n` · raw output omitted: `facts_only` · full log: `sase monitor show amxk50y3rf9n --all-lines` |

**Why this was monitored:** Check the landed snippet edit and picker commit against its master CI before closing bob-cli-13o.6

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-ea16163bd192f811.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "Scripts/macos-ci-check --landed",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-13o.6--mon-1",
    "monitor_id": "amxk50y3rf9n",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223150533:e29a9167fb315ba1"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:98fbbc02b09190f59572d234e7f5c893044857e6f3cf1aa03e2fa8cb9cd8e72a",
    "starter_agent": "bob-cli-13o.6--2",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223150533"
  },
  "recorded_at_epoch": 1798057131.0821688,
  "schema_version": 1
}
```


## Your next action

Close out bead bob-cli-13o.6. The phase was declared for commit in bob-mac-capture as "feat(capture): edit snippets and create them from the picker" just before this check. Read the bead notes first. Do not redo acceptance, the latency runs, or the image review.

First confirm the commit is really on origin/master (git fetch, then git log origin/master) and that the checked revision is that commit. If it never landed, the work is still uncommitted in this checkout: find out why and submit /sase_final with a commit decision for bob-mac-capture, bead_action keep, then run Scripts/macos-ci-check --landed again through /sase_monitor.

If --landed passed:
1. The sharp New snippet image is the follow-up in note 2. just docs-media needs a finished master run for this commit. Run it only if that run has already passed; if so, keep only the new-snippet-card images, run just docs-check, and submit them through /sase_final as docs. An image-only change still needs --landed after its push. Otherwise leave note 2 as the recorded follow-up.
2. Run sase bead epic-symbols bob-cli-13o.6 (it had none), then sase bead close bob-cli-13o.6 --note "<what you verified>". Say in the note that the timings from the running app are still owed, with the command in note 1. Never close the parent epic.
3. In the final report, mention that workspace bob-cli_15 may still hold the original uncommitted copy of this work. Do not delete it yourself.

If it failed: read every red step. A cancelled macos job without a failed step is a runner shortage, so run --landed again through /sase_monitor. Fix real failures, check them on Linux and with a Mac scratch copy, then run Scripts/macos-ci-check before landing the fix.

Shell notes: this zsh has aliases for run and cp -i, so put helper functions in a bash script and use command cp -f.
%macros_enabled:true