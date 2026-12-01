%queue(weight=1)
#fork:bob-cli-s9.14.1.1--3
%model:gpt-6-luna@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
npm run build
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-01T22:57:10.419972+00:00 |
| **Finished** | 2026-12-01T23:01:33.115108Z |
| **Elapsed** | 32s of a 36h 0m 0s budget |
| **Output** | 386 bytes · evidence refs: `file:monitor-diagnostic-manifest:azq1h4hmf4n0`, `file:monitor-retained-log:azq1h4hmf4n0` · raw output omitted: `facts_only` · full log: `sase monitor show azq1h4hmf4n0 --all-lines` |
| **Tool run** | sase tool show ed6294c2c1b56a7413e6cbb796a47b5d |

**Why this was monitored:** Rerun bob-plugins gates after aligning the profiler gesture assertion with the landed Ctrl+Shift+D hotkey fix, then capture the five-run background-only baseline

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-a0be1c04306944f9.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "npm run build",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins",
    "member_agent_name": "bob-cli-s9.14.1.1--mon-2",
    "monitor_id": "azq1h4hmf4n0",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261201175225:bb865df6f23c9c9c"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:0af6b72e3297438fae4252c4518dc2a240d9a55f5163265318e77c1d59048e18",
    "starter_agent": "bob-cli-s9.14.1.1--3",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/01/20261201175225"
  },
  "recorded_at_epoch": 1796166060.514646,
  "schema_version": 1
}
```


## Your next action

Read the full run on final HEAD. If build, tests, validation, sync, and synthetic smoke all pass, confirm the background-only repeat produced exactly five independent raw samples with identical provenance, medians, nearest-rank p95s, and all required raw metrics. If only the gesture smoke fails at dependency-picker-open with ERR_INTERNET_DISCONNECTED after the hotkey fix, record a PROPOSED FOLLOW-UP on bob-cli-s9.14.1.1 citing both run refs that actually establish the same failure, then run the focused background-only repeat separately. Diagnose and repair other gate failures and rerun applicable gates. Do not publish unless the aggregate is complete and reports are sanitized. Create JSON and Markdown snapshots with sase artifact create; add both refs and the requested aggregate/raw measurements to bob-cli-s9.14.1.1 and bob-cli-s9.14. Run sase bead epic-symbols bob-cli-s9.14.1.1, resolve or re-key leftovers to an open owner, then close only bob-cli-s9.14.1.1 with concise verification after all phase requirements pass. Never close an ancestor.
%macros_enabled:true