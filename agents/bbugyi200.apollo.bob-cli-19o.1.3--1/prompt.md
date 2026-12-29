%queue(weight=1)
#fork:bob-cli-19o.1.3--plan
%model:gemini-4-neon-xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
gh run watch 52435782138 --repo bobs-org/bob-cli --compact --exit-status -i 15
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-29T02:55:05.167519+00:00 |
| **Finished** | 2026-12-29T03:15:42.764794Z |
| **Elapsed** | 19m 49s of a 45m 0s budget |
| **Output** | 16 KiB · evidence refs: `file:monitor-diagnostic-manifest:h9a8rd1n2mac`, `file:monitor-retained-log:h9a8rd1n2mac` · raw output omitted: `facts_only` · full log: `sase monitor show h9a8rd1n2mac --all-lines` |

**Why this was monitored:** Wait for bob-cli Mac build CI run 52435782138 (adea15469) to publish the mac-builds prerelease asset before gating host updates for bob-cli-19o.1.3

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-bdd7b5e5892034a3.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "gh run watch 52435782138 --repo bobs-org/bob-cli --compact --exit-status -i 15",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11",
    "member_agent_name": "bob-cli-19o.1.3--mon",
    "monitor_id": "h9a8rd1n2mac",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261228162036:d582ebbba51cc51c"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:eb995398d390fd5acff80394af5e65500c1d5260c331652bfe773f45707310ea",
    "starter_agent": "bob-cli-19o.1.3--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/28/20261228162036"
  },
  "recorded_at_epoch": 1798512953.4043021,
  "schema_version": 1
}
```


## Your next action

Verify Mac build run 52435782138 published bob-adea15469193ddec64289b8237d80e004b7e7cd9-aarch64-apple-darwin.tar.xz to mac-builds, rerun scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1, and create a /sase_gate turn to update bob on athena, apollo (plus bob plugins sync without -F), and mac (or defer any host Bryan chooses). After host currency passes, complete cutover steps 2-7 of plan:202612/vault_root_named_life.md (vault_move=agent, glossary_updates=yes, decision_record=yes) for bead bob-cli-19o.1.3.
%macros_enabled:true