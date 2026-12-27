%queue(weight=1)
#fork:bob-cli-18s.1.4--1
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
Scripts/macos-ci-check --landed
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-27T19:24:19.029740+00:00 |
| **Finished** | 2026-12-27T19:26:04.981762Z |
| **Elapsed** | 6s of a 6h 0m 0s budget |
| **Output** | 767 bytes · evidence refs: `file:monitor-diagnostic-manifest:mdkbcr3mxnxe`, `file:monitor-retained-log:mdkbcr3mxnxe` · raw output omitted: `facts_only` · full log: `sase monitor show mdkbcr3mxnxe --all-lines` |

**Why this was monitored:** Confirm macOS CI on the landed named-template shelf commit

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-6646d05a626ee7e9.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "Scripts/macos-ci-check --landed",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-18s.1.4--mon-0",
    "monitor_id": "mdkbcr3mxnxe",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261227141852:95c70a2d76aa1b69"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:94e06a40ec6e685ec76eaef37417e60bca9ef9c9e38913428c97c57361e258b8",
    "starter_agent": "bob-cli-18s.1.4--1",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/27/20261227141852"
  },
  "recorded_at_epoch": 1798399558.64876,
  "schema_version": 1
}
```


## Your next action

Finish bead bob-cli-18s.1.4 (named templates in the capture panel). The code, tests and docs passed the full macOS CI before landing (run 52152851343), and the capture-template-shelf-named renders were looked at in light and dark and are fine. The rows missing from the capture-template-shelf-armed and -slot-dots renders are also missing on master, so that is not a regression.

If --landed failed: run git log -1 in bob-mac-capture and check that the named-template commit really is HEAD and on origin/master. If it is, read every red step, fix the cause, and run Scripts/macos-ci-check again through /sase_monitor. Exit 2 means the check could not run: find out why and run it again.

If --landed is green:
1. Delete the scratch copies that this bead made: /home/bryan/.cache/bmc-18s14-AWDiTs on athena and /var/folders/tp/10gl19wd7dxf1flq69dc3y0h0000gq/T/bmc-18s14-E8Wu5G on mac. List each one before deleting it. Read the tailnet memory note for how to reach them.
2. Run sase bead epic-symbols bob-cli-18s.1.4 and resolve anything left.
3. Run sase bead close bob-cli-18s.1.4 --note "...". Close only that bead, never the parent epic.

The close note must say: a named template needs an empty draft, because its @@note would move tasks already typed; the list refreshes with the recent ones and when the shelf opens, never on a show or while typing; a Return pressed before Bob answers is held; Scripts/capture-perf-report was NOT run, because it needs a live session of the installed app, which agents may not install, so "no lane slower" rests on nothing new running on show or per keystroke. The q follow-up is already noted on the bead.
%macros_enabled:true