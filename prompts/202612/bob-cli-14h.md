- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-14h](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-14h.md)

%queue(weight=1) #fork:bob-cli-14h--code %model:opus@xhigh

%macros_enabled:false

# Monitored command finished

**Command:**

```text
Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture
```

|              |                                                                                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | COMPLETED — exit 0                                                                                                                                                                                            |
| **Started**  | 2026-12-23T15:34:04.318884+00:00                                                                                                                                                                              |
| **Finished** | 2026-12-23T16:15:29.309620Z                                                                                                                                                                                   |
| **Elapsed**  | 40m 47s of a 6h 0m 0s budget                                                                                                                                                                                  |
| **Output**   | 12 KiB · evidence refs: `file:monitor-diagnostic-manifest:rr44ngeap722`, `file:monitor-retained-log:rr44ngeap722` · raw output omitted: `facts_only` · full log: `sase monitor show rr44ngeap722 --all-lines` |

**Why this was monitored:** Run the full macOS CI on the Control-F change before landing
it (bob-cli-14h)

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-0bfdc4553575d7fd.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-14h--mon",
    "monitor_id": "rr44ngeap722",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261223092756:5ee863b4461915fa"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:01c7fc5a8af050b1732d7f0fd076d87fd3beaad5e5f1ec44a1c35debbf3e34f9",
    "starter_agent": "bob-cli-14h--code",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/23/20261223092756"
  },
  "recorded_at_epoch": 1798040081.7328238,
  "schema_version": 1
}
```

## Your next action

Finish task bead bob-cli-14h (plan:202612/ctrl_f_moves_caret.md). The work is written
and uncommitted in two repos: bob-mac-capture (linked, code + tests + docs) and bob-cli
(sase/memory/glossary/capture-panel.md plus the generated docs/reference/glossary.md).
This monitor ran Scripts/macos-ci-check on bob-mac-capture's working tree.

Already verified on these exact files: portable build and 3982 portable tests (athena),
swift format lint, Mac typecheck-tests (4 targets), release bundle.sh on the Mac, just
check-scripts, just docs-check with BOB_CLI_DIR. Scratch copies are deleted. The overlap
note on bob-cli-12c.1.3 is recorded.

IF THE CHECK FAILED: read every red step (`sase monitor show <id> --all-lines`), fix the
cause in bob-mac-capture, recompile Swift on the Mac as its AGENTS.md says, and run
Scripts/macos-ci-check through /sase_monitor again. Most likely suspects are the new
hosted tests in CaptureGotoHostedTests, which could not run before CI. Do not weaken an
assertion to pass; keyboard.md, capture-panel.md and task-pickers.md are within 1-9
words of the 6000-word docs budget.

IF IT PASSED:

1. Fetch both repos and rebase if origin/master moved. Search both for `Control-F`,
   `Ctrl-F` and `⌃F`, and fix any new sentence saying Control-F opens Go To over a
   draft. If bob-cli-12c.1.3 has landed, reconcile its glossary clause with ours and
   rerun `just docs-gen`.
2. Start `Scripts/macos-ci-check --landed` through /sase_monitor (cwd bob-mac-capture,
   -w 0, WATCHING CI / WATCHED CI) with a --next that does step 4, then submit
   /sase_final with explicit commit decisions for both repos, bead_action "keep". The
   commit must land before the landed check starts.
3. Commit messages. bob-mac-capture: fix(capture)!: give Control-F back to the caret
   over a draft

Control-F moves the caret forward again whenever the draft holds any character, and
holding it keeps moving. Over an empty draft it still opens Go To, and in the open card
it still switches Tasks and Notes. Control-Shift-F is the new key that opens Go To over
any draft, including from a completion list or a focused similar row. It replaces
AppKit's extend-selection-right on that chord; Shift-Right still does that.

The router returns the key to AppKit instead of moving the caret itself. Emptiness is
judged on the live text view, so a key pressed before SwiftUI reports the last edit
still does the right thing. On-screen text and docs name the new keys.

Latency on an M1, p95 before -> after, debug build, no window, fake bob with warm pools:
opening Tasks to rows ready 11.7-12.3 -> 12.0-12.1 ms (old Control-F vs new
Control-Shift-F); moving the caret 0.50 ms (old Right Arrow) -> 0.49-0.59 ms (new
Control-F). Not measured: on-screen drawing and real bob pools. bob-cli: docs(memory):
name the new Go To keys in the Capture Panel strand 4. After --landed passes:
`sase bead return bob-cli-14h -o done -s '<one line>' -v 'Install the new app. Type Buy milk, go to the start, hold Control-F: the caret walks. Control-Shift-F opens Go To; Control-F switches Notes; Escape returns.' -e <landed bob-mac-capture commit SHA>`,
then `sase bead close bob-cli-14h --note '<what was verified>'`. Never close it before
--landed passes. Then tell Bryan the result, and that the app still has to be installed
on the Mac. %macros_enabled:true
