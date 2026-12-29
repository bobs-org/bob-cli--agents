# Chat History - ace-run (bob-cli-19o.1.3--3)

- **TIMESTAMP:** 2026-12-29 06:46:53 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-19o.1.3--3

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: ax70w1zd15k7
Inspect with: sase monitor show ax70w1zd15k7
Monitor turn: bob-cli-19o.1.3--mon-0
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11

Command:

```sh
git -C sase/repos/linked/chezmoi rev-parse HEAD && git -C sase/repos/linked/chezmoi ls-remote origin refs/heads/master
```

Reason:

Confirm pushed chezmoi vault.root_file=life commit before applying config on all 3 hosts

Next action:

Verify the pushed chezmoi commit (vault.root_file: life in home/dot_config/bob/config.yml) is on origin/master. Then finish Steps 5b-7 of plan:202612/vault_root_named_life.md for bead bob-cli-19o.1.3: (1) Per Bryan approved mode (apollo_chezmoi_mode=config_only), pull origin/master in ~/.local/share/chezmoi on apollo, athena, and mac, inspect `chezmoi diff ~/.config/bob/config.yml` on each, and apply ONLY `~/.config/bob/config.yml` (`chezmoi apply --force ~/.config/bob/config.yml`) on all 3 hosts; confirm effective `vault.root_file: life` on each. (2) Run full Step 6 verification on apollo, athena, and mac against the saved pre-move baseline (/home/bryan/.cache/sase/bob-cli-19o.1.3-baseline-pre-move/apollo and /home/bryan/.cache/sase/bob-cli-19o.1.3-baseline/{apollo,athena,mac}): areas list/check/sync -d, albums list/sync -d, types list, capture-targets, ready, periods list -p, periods show all_time, props show life.md, capture --dry-run @life (refuses root_holds_no_tasks) and @root (targets root.md), old link scan (only the 2 bob.md lines remain), and healthy vault-sync status. (3) Restart Obsidian and Bob Mac Capture on mac and verify them (UI/plugin config/Mac preview @life refusal if scriptable, plus open/running check). (4) Resume paused writers ONLY on verified hosts (`systemctl --user start bob-ref-intake.timer` on apollo and athena; bob-vault-sync is already resumed on all 3 hosts). (5) Complete Step 7 in bob-cli via /sase_memory_write: update the 8 authorized glossary strands and 5 authorized decision strands (new vault-root-file-is-configured + supersede-in-part the 4 records), run `sase memory init`, `just docs-gen`, `just docs-check`, `sase bead epic-symbols bob-cli-19o.1.3`, and verify/commit via /sase_final (closing bob-cli-19o.1.3 once verified, noting the 2 untouched bob.md lines). Execute the approved rollback plan on any failure.


## Prompt

%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `6`
- **Prefix reset:** historical evidence projection for older agent-session monitor results
- **Shared ancestry reused:** `3` attributed node(s)

## Continuation Block `block:v1:eb9ead77c5d8b41263de880b2916f5dd`

- **Node:** `agent-delta:20261228162036:d582ebbba51cc51c`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261228162036:d582ebbba51cc51c.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-e5f75126dda9ca78.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%auto
#gh:gh_bobs-org__bob-cli
%id(3, clan=bob-cli-19o.1, bead=bob-cli-19o.1.3)
%model:@medium
%w(bob-cli-19o.1.1,bob-cli-19o.1.2, for_epic=false)
%w(bead=bob-cli-19o.1.1)
%w(bead=bob-cli-19o.1.2)
Can you complete the work for bead bob-cli-19o.1.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-19o.1.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-19o.1.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-19o.1.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-19o.1.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-19o.1.3 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-19o.1.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-19o.1.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-e5f75126dda9ca78.json;covered=agent-delta%3A20261228162036%3Ad582ebbba51cc51c-->
Completed pre-cutover reconnaissance for `bob-cli-19o.1.3` (`cutover` phase of `plan:202612/vault_root_named_life.md`) and staged a zero-weight CI watch monitor for the in-progress `Mac build` run so all three hosts can be gated together once the Mac binary is published.

### Host Currency & Pre-Cutover Findings
- **Host probe** (`scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1`):
  - `athena`: plugins current (`bob-ledger-tools 1.231.0`, `bob-navigation-hotkeys 2.148.0`); `bob` is `0.10.0+334.g34d1ae7` (`vault-root-file` failed — needs `adea15469`).
  - `apollo`: `bob` is `0.10.0+334.g34d1ae7` (`vault-root-file` failed — needs `adea15469`), and plugins are `1.230.0` / `2.147.0` (needs `bob plugins sync` without `-F`).
  - `mac`: awake (`lid: open`, AC 100%); plugins current (`1.231.0` / `2.148.0`); `bob` is `0.10.0+342.ga754ce9` (`vault-root-file` failed — needs `adea15469`).
- **Mac CI build:** GitHub Actions `Mac build` run `52435782138` for `adea15469193ddec64289b8237d80e004b7e7cd9` is currently running (`build` job in progress; `mac-builds` prerelease currently has up to `d3fa94f25`).
- **Vault & schedule readiness (read-only):**
  - Vault sync is clean (`last_error: null`, `open_conflicts: []`, `bob conflicts` reports `No conflicts`).
  - Confirmed zero `life.md` collisions and exact link inventory: 13 children (`all_time`, `body`, `cash`, `dev`, `gtd`, `job`, `legacy_org`, `love`, `mind`, `podcasts`, `question`, `quotes`, `type`), `all_time.md` nav line, `area.md`, `_templates/new_note.md`, `_templates/new_prose.md`, `done/bob_done.md` line 2815, plus the two `bob.md` task lines to leave untouched.
  - `bob-nightly` on `athena` runs at 03:30 America/New_York (~5.5h away). Opened `bob-plugins` (`f1a5ad71` landed) and `chezmoi` ([config.yml](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/sase/repos/linked/chezmoi/home/dot_config/bob/config.yml)) via `/sase_repo`.

### Staged Monitor Handoff
- Staged monitor `h9a8rd` (`h9a8rd1n2mac`, member `bob-cli-19o.1.3--mon`, weight `0`, timeout `45m`) running `gh run watch 52435782138 --repo bobs-org/bob-cli --compact --exit-status -i 15`.
- On completion, the follow-up agent will verify the published `mac-builds` asset, rerun `bob-host-currency`, create the `/sase_gate` host-update turn for `athena`, `apollo`, and `mac`, and then proceed through cutover steps 2–7.
- Checked `sase final context -f json` (`submission_required: false`, no dirty repositories).
<!--sase:budget-span:close:1-->

## Continuation Block `block:v1:1f32efcad33c5012bc4e6804065068c3`

- **Node:** `monitor-result:h9a8rd1n2mac:4074e991d7b7ba9c`
- **Kind:** `monitor_result`
- **Parents:** `agent-delta:20261228162036:d582ebbba51cc51c`
- **Content:** `local:continuation/records/monitor_result/result:h9a8rd1n2mac:4074e991d7b7ba9c.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_start-bdd7b5e5892034a3.json`
- **Intent:** `local:continuation/intents/intent:h9a8rd1n2mac:ed47b321f9195867.json`

### Monitor Result

- **Monitor ID:** `h9a8rd1n2mac`
- **Outcome:** `completed`
- **Exit code:** `0`
- **Cwd:** `/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11`
- **Started:** `2026-12-29T02:55:05.167519+00:00`
- **Finished:** `2026-12-29T03:15:42.764794Z`
- **Elapsed:** `19m 49s`

**Command:**

```text
gh run watch 52435782138 --repo bobs-org/bob-cli --compact --exit-status -i 15
```


#### Output Evidence

- **Policy:** `auto`
- **Context:** `facts_only`
- **Retrieval:** `sase monitor show h9a8rd1n2mac --all-lines`
- **Evidence refs:** `file:monitor-diagnostic-manifest:h9a8rd1n2mac`, `file:monitor-retained-log:h9a8rd1n2mac`
- **Log locators:** `diagnostics/retained_logs`

_Raw output omitted by the selected monitor evidence policy._

## Continuation Block `block:v1:5d78361f4afcc3266ac26d8031cccdbd`

- **Node:** `agent-delta:20261228221710:80ad3b2bcfd8f793`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261228221710:80ad3b2bcfd8f793.json`
- **Checkpoint:** `local:continuation/checkpoints/gate_handoff-3f71bfccdc8f4220.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:bob-cli-19o.1.3--plan
%model:gemini-4-neon-xhigh

% macros_enabled:false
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
% macros_enabled:true

### Checkpoint

- **Kind:** `gate_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=2;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fgate_handoff-3f71bfccdc8f4220.json;covered=agent-delta%3A20261228221710%3A80ad3b2bcfd8f793-->
Verified the published Mac CI build and host currency state, then staged the `/sase_gate` host-update turn for `bob-cli-19o.1.3` (Step 1 of `plan:202612/vault_root_named_life.md`).

### Pre-Gate Verification
- **`mac-builds` prerelease:** Confirmed `bob-adea15469193ddec64289b8237d80e004b7e7cd9-aarch64-apple-darwin.tar.xz` is published on `bobs-org/bob-cli` `mac-builds` (`origin/master` = `adea15469193ddec64289b8237d80e004b7e7cd9`).
- **Host currency** (`scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1`):
  - `athena`: `bob 0.10.0+334.g34d1ae7` (`vault-root-file` failed); plugins current (`bob-vault-root-file-v1`).
  - `apollo`: `bob 0.10.0+334.g34d1ae7` (`vault-root-file` failed); plugins missing `bob-vault-root-file-v1` (dry-run `bob plugins sync --no-pull --dry-run` verified `ok: true`, 7 gitignored files updated, 0 skipped without `-F`).
  - `mac`: `bob 0.10.0+342.ga754ce9` (`vault-root-file` failed); plugins current (`bob-vault-root-file-v1`); awake (`lid: open`, AC 100%).
- **Gate design:** `(update_athena AND update_apollo AND update_mac) OR already_current OR defer`, with a repeatable read-only `c` action (`check_currency`) and an inheriting `session` follow-up to re-verify host currency and execute cutover steps 2–7 once participating hosts are current.
- **Finalizer context:** `sase final context -f json` confirmed `submission_required: false`, `unscanned_writes: []`, and `handoff.staged_ref: 6b9421dd-6715-412f-83c2-3e77152ecfea`.

### Staged Gate Descriptor
```json
{
  "instruction": "Nothing starts until this turn ends; finish through `/sase_final`. Do not wait for your own staged gate.",
  "kind": "custom",
  "request_id": "custom-99caab6a-2bec-4e21-b63e-3b41973ca343",
  "schema_version": 1,
  "staged_id": "6b9421dd-6715-412f-83c2-3e77152ecfea",
  "status": "staged",
  "workspace_mode": "inherit"
}
```
<!--sase:budget-span:close:2-->

## Continuation Block `block:v1:ba7cb523573c2d7f45b8a3cde11122f1`

- **Node:** `legacy-boundary:20261228222611:42dea4b84bccbe3d`
- **Kind:** `legacy_boundary`
- **Parents:** `agent-delta:20261228221710:80ad3b2bcfd8f793`
- **Content:** `compat:legacy-boundary:42dea4b84bccbe3d`

### Opaque Legacy Boundary

This source lacks recoverable continuation node provenance, so replay does not guess transcript turns from Markdown headings.

- **Source:** agent session `bob-cli-19o.1.3` member `bob-cli-19o.1.3--gate`
- **Reason:** source lacks a recoverable continuation node
- **Transcript:** `~/.sase/chats/202612/gh_bobs_org__bob_cli-ace_run-bob_cli_19o_1_3__gate-20261228222611.md`

### Protected Legacy Content

**Protected.** This opaque snapshot is included within budget and is not reconstructed into guessed local turns.

````text
# Chat History - ace-run (bob-cli-19o.1.3--gate)

- **TIMESTAMP:** 2026-12-28 22:47:18 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-19o.1.3--gate

## Prompt

sase gate answer --id custom-99caab6a-2bec-4e21-b63e-3b41973ca343 --kind custom

## Response

# Update bob on athena, apollo, and mac for life.md cutover

Gate state: answered
Reason: gate answered
Selected options: update_athena, update_apollo, update_mac

Branches:

- [x] Update bob on athena + Update bob + sync plugins on apollo + Update bob on mac (CI build) (update_athena+update_apollo+update_mac)
- [ ] Already updated (verify now) (already_current)
- [ ] Defer cutover updates (defer)

Option results:

[
  {
    "id": "update_athena",
    "result": {
      "bob_version": "bob 0.10.0+348.g7191b19",
      "host": "athena",
      "status": "updated",
      "vault_root_file_probe": "passed"
    }
  },
  {
    "id": "update_apollo",
    "result": {
      "bob_version": "bob 0.10.0+348.g7191b19",
      "host": "apollo",
      "plugins_synced": true,
      "status": "updated",
      "vault_root_file_probe": "passed"
    }
  },
  {
    "id": "update_mac",
    "result": {
      "bob_version": "bob 0.10.0+347.gadea154",
      "host": "mac",
      "status": "updated",
      "vault_root_file_probe": "passed"
    }
  }
]

Output tail:

```text
!                     entryMarker = "-";
!                     markerLineText = `${parentIndent}${parentMarker} ${WORK_LOG_EMOJI} **${WORK_LOG…
!              @@ -18654,7 +18669,7 @@
!               const AGENT_WAIT_COPY_STATES = Object.freeze({
!                 finished: ["task_done", "agent_done"],
!                 waiting: ["agent_active", "agent_requested", "redo_pending", "agent_unreadable"],
!              -  not_started: ["no_agent", "agent_dropped"],
!              +  not_started: ["no_agent", "agent_dropped", "agent_logged"],
!                 needs_you: [
!                   "agent_asks", "agent_failed", "agent_partial", "agent_declined", "agent_unknown",…
!                 ],
!              @@ -44236,7 +44251,7 @@
!               // Marker for the bold-only reader contract: bob-task-drawer-bold-only-v1
!               
!               const DRAWER_RESERVED_KEYS = new Set([
!              -  "SCHEDULE LOG", "WORK LOG", "ROTTEN LOG", "REOPEN LOG", "CANCEL LOG",
!              +  "SCHEDULE LOG", "WORK LOG", "ROTTEN LOG", "REOPEN LOG", "AGENT LOG", "CANCEL LOG",
!                 "DEPENDS ON", "BLOCKS", "LINKS", "LINKS TO", "LINKED FROM", "BACKLINKS",
!                 "TASKS", "NEXT & IN PROGRESS", "BLOCKED", "DONE & CANCELED",
!                 "POMODOROS", "EVENTS", "HIGHLIGHTS", "AREAS", "NOTEBOOKS", "ALBUMS", "PROJECTS",
!              @@ -44485,6 +44500,7 @@
!               const TASK_REQ_WORK_LOG_EMOJI = "\u{1f6e0}️";
!               const TASK_REQ_ROTTEN_LOG_EMOJI = "\u{1f940}";
!               const TASK_REQ_REOPEN_LOG_EMOJI = "\u{1f4ec}";
!              +const TASK_REQ_AGENT_LOG_EMOJI = "\u{1f916}";
!               const TASK_REQ_MANAGED_LOG_LABELS = [
!                 ["SCHEDULE LOG", "schedule"],
!                 ["Schedule log", "schedule"],
!              @@ -44494,6 +44510,8 @@
!                 ["Rotten log", "rotten"],
!                 ["REOPEN LOG", "reopen"],
!              ... and 66 more diff lines
!              ↳ backed up to /home/bryan/.local/state/bob-cli/plugin-backups/20261228-224659/task-status-cycler/main.js
!              inclusion proof c03be14 holds the stamped bundle
! 7 copied - 0 skipped - 36 unchanged - backups in /home/bryan/.local/state/bob-cli/plugin-backups/20261228-224659
{"host": "apollo", "status": "updated", "bob_version": "bob 0.10.0+348.g7191b19", "vault_root_file_probe": "passed", "plugins_synced": true}
$ commands/update_mac
! From github.com:bobs-org/bob-cli
!  * branch                master     -> FETCH_HEAD
!    1ff3e23bc..da31297bd  master     -> origin/master
! Updating 1ff3e23bc..da31297bd
! Fast-forward
!  AGENTS.md                                          |   50 +-
!  CLAUDE.md                                          |   50 +-
!  docs/README.md                                     |    2 +-
!  docs/_meta/contracts.yml                           |    2 +-
!  docs/_meta/environment_ignore.yml                  |    4 +-
!  docs/agents.md                                     |  256 +++-
!  docs/areas.md                                      |   39 +-
!  docs/bank.md                                       |    2 +-
!  docs/capture.md                                    |   23 +-
!  docs/develop/contracts.md                          |    2 +-
!  docs/develop/decisions.md                          |  116 +-
!  docs/guides/ask-a-question.md                      |    2 +-
!  docs/guides/index.md                               |    1 +
!  docs/guides/run-another-agent-on-the-same-task.md  |  199 +++
!  docs/periods.md                                    |    8 +-
!  docs/props.md                                      |   16 +-
!  docs/questions.md                                  |   11 +-
!  docs/records.md                                    |   33 +-
!  docs/ref.md                                        |    2 +-
!  docs/reference/by-component.md                     |    2 +
!  docs/reference/capture-syntax.md                   |   16 +-
!  docs/reference/cli/agents.md                       |   73 +-
!  docs/reference/cli/albums.md                       |    4 +-
!  docs/reference/cli/index.md                        |    3 +-
!  docs/reference/configuration.md                    |   76 +-
!  docs/reference/glossary.md                         |   19 +-
!  docs/reference/json-outputs.md                     |   18 +-
!  docs/reference/vault-format.md                     |   94 +-
!  docs/snapshots.md                                  |    2 +-
!  docs/task-anatomy.md                               |    9 +-
!  docs/task-archive.md                               |   10 +-
!  docs/task-dependencies.md                          |    6 +-
!  docs/task-move.md                                  |    5 +-
!  docs/task-relations.md                             |    1 +
!  docs/task-types.md                                 |    2 +-
!  mkdocs.yml                                         |    1 +
!  sase/memory/README.md                              |   10 +-
!  sase/memory/decisions.md                           |  365 +++---
!  .../decisions/agent-log-keeps-earlier-runs.md      |  116 ++
!  sase/memory/decisions/task-block-anatomy.md        |    3 +
!  sase/memory/decisions/task-owned-sase-blocks.md    |    3 +
!  sase/memory/glossary.md                            |   48 +-
!  sase/memory/glossary/agent-log.md                  |   18 +
!  sase/memory/glossary/sase-block.md                 |    4 +-
!  scripts/dev/bob-host-currency                      |   32 +-
!  scripts/dev/test_bob_host_currency.py              |   20 +-
!  src/native.rs                                      |    8 +
!  src/native/agent_log.rs                            |   21 +-
!  src/native/agents/bind.rs                          |    2 +-
!  src/native/agents/capacity/cache.rs                |  186 +++
!  src/native/agents/capacity/cli.rs                  |  119 ++
!  src/native/agents/capacity/fetch.rs                |  251 ++++
!  src/native/agents/capacity/mod.rs                  |  199 +++
!  src/native/agents/capacity/model.rs                |  576 +++++++++
!  src/native/agents/capacity/render.rs               |  159 +++
!  src/native/agents/capacity/tests.rs                |  974 +++++++++++++++
!  src/native/agents/cli.rs                           |    2 +-
!  src/native/agents/drop_cli.rs                      |  152 ++-
!  src/native/agents/links.rs                         |   10 +
!  src/native/agents/log_run.rs                       |  642 ++++++++++
!  src/native/agents/log_run_tests.rs                 |  636 ++++++++++
!  src/native/agents/logged_tests.rs                  |  282 +++++
!  src/native/agents/mod.rs                           |    6 +
!  src/native/agents/note.rs                          |   36 +-
!  src/native/agents/ownership.rs                     |   19 +-
!  src/native/agents/requests.rs                      |   11 +
!  src/native/agents/requests/logged.rs               |  363 ++++++
!  src/native/agents/requests/waits.rs                |    2 +-
!  src/native/agents/requests_cli.rs                  |   34 +-
!  src/native/agents/requests_tests.rs                |    1 +
!  src/native/agents/residence.rs                     |  153 ++-
!  src/native/agents/store.rs                         |    4 +
!  src/native/agents/waits.rs                         |   25 +-
!  src/native/agents/waits/tests.rs                   |    3 +-
!  src/native/agents/waits/words.rs                   |    1 +
!  src/native/albums/catalog.rs                       |    2 +-
!  src/native/albums/cli.rs                           |    4 +-
!  src/native/albums/create.rs                        |   22 +-
!  src/native/albums/mod.rs                           |    2 +-
!  src/native/albums/output.rs                        |    9 +-
!  src/native/albums/registry.rs                      |    4 +-
!  src/native/albums/update/ops.rs                    |    5 +-
!  src/native/areas/graph.rs                          |   42 +-
!  src/native/areas/output.rs                         |    3 +-
!  src/native/bank/flag.rs                            |   21 +-
!  src/native/capture/plan.rs                         |    6 +-
!  src/native/capture_language/line.rs                |   12 +-
!  src/native/capture_language/record.rs              |    2 +-
!  src/native/capture_parse.rs                        |   75 +-
!  src/native/capture_targets.rs                      |    6 +-
!  src/native/catalog/table.rs                        |   20 +
!  src/native/catalog/tests.rs                        |   11 +-
!  src/native/collect_done/plan.rs                    |   22 +-
!  src/native/collect_done/tests/plan.rs              |   36 +
!  src/native/completion/mod.rs                       |    5 +
!  src/native/completion/providers.rs                 |   14 +-
!  src/native/completion/tree.rs                      |    3 +
!  src/native/config/agents.rs                        |   45 +
!  src/native/config/day_timezone.rs                  |   37 +-
!  src/native/config/mod.rs                           |  131 +-
!  src/native/config/vault.rs                         |  273 ++++
!  src/native/env.rs                                  |   73 +-
!  .../highlights_ref/note_snapshot/transclusion.rs   |   58 +-
!  src/native/notebooks/snapshot.rs                   |   62 +-
!  src/native/parent_notes.rs                         |    5 +-
!  src/native/periods/labels.rs                       |    4 +-
!  src/native/periods/problems.rs                     |    8 +-
!  src/native/periods/report.rs                       |   10 +-
!  src/native/periods/scaffold.rs                     |    9 +-
!  src/native/pomodoro_themes/defaults.rs             |   59 +-
!  src/native/pomodoro_themes/scan.rs                 |   25 +-
!  src/native/props/roles.rs                          |   16 +-
!  src/native/records/context.rs                      |  107 ++
!  src/native/records/root.rs                         |    5 +-
!  src/native/ref_library/parent_chain.rs             |    2 +-
!  src/native/task_move/plan.rs                       |    7 +-
!  src/native/task_status_hooks/facts.rs              |   62 +
!  src/native/vault_root.rs                           |  221 +++-
!  src/native/walks/agents.rs                         |   31 +-
!  src/runner.rs                                      |   20 +-
!  tests/cli/agents_capacity.rs                       |  477 +++++++
!  tests/cli/agents_log.rs                            |  293 +++++
!  tests/cli/catalog.rs                               |    9 +-
!  tests/cli/main.rs                                  |    3 +
!  tests/cli/task_move.rs                             |   80 ++
!  tests/cli/vault_root_file.rs                       | 1316 ++++++++++++++++++++
!  tests/fixtures/agent_waits/vectors.json            |  165 +++
!  tools/docs/tests/test_contracts.py                 |    2 +-
!  128 files changed, 9815 insertions(+), 781 deletions(-)
!  create mode 100644 docs/guides/run-another-agent-on-the-same-task.md
!  create mode 100644 sase/memory/decisions/agent-log-keeps-earlier-runs.md
!  create mode 100644 sase/memory/glossary/agent-log.md
!  create mode 100644 src/native/agents/capacity/cache.rs
!  create mode 100644 src/native/agents/capacity/cli.rs
!  create mode 100644 src/native/agents/capacity/fetch.rs
!  create mode 100644 src/native/agents/capacity/mod.rs
!  create mode 100644 src/native/agents/capacity/model.rs
!  create mode 100644 src/native/agents/capacity/render.rs
!  create mode 100644 src/native/agents/capacity/tests.rs
!  create mode 100644 src/native/agents/log_run.rs
!  create mode 100644 src/native/agents/log_run_tests.rs
!  create mode 100644 src/native/agents/logged_tests.rs
!  create mode 100644 src/native/agents/requests/logged.rs
!  create mode 100644 src/native/config/vault.rs
!  create mode 100644 tests/cli/agents_capacity.rs
!  create mode 100644 tests/cli/agents_log.rs
!  create mode 100644 tests/cli/vault_root_file.rs
! 📦  INSTALL
! ────────────────────────────────────────────────
!   ⇣ downloading Mac build adea154 · 32 MB
!   ✓ CI build 0.10.0+347.gadea154 · 32 MB · 7s
!   – 2 newer commits are missing · Mac build queued
! 🐚  Shell completion · bob 0.10.0 · ~/.cargo/bin/bob
!   ✓  zsh    unchanged · protocol 1 · registered as _bob
!             ~/.oh-my-zsh/custom/completions/_bob
!             (previous install)
!   Completion is live: every <TAB> asks ~/.cargo/bin/bob, so new commands work now.
{"host": "mac", "status": "updated", "bob_version": "bob 0.10.0+347.gadea154", "vault_root_file_probe": "passed"}
```


````

## Continuation Block `block:v1:cf8d9917615f988517673ff6a5b1952b`

- **Node:** `agent-delta:20261228224750:448b8ec9ad7a9913`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261228224750:448b8ec9ad7a9913.json`
- **Checkpoint:** `local:continuation/checkpoints/gate_handoff-55bcb464ea9b5616.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

#fork:bob-cli-19o.1.3
%model:gemini-4-neon-xhigh

% macros_enabled:false
# Gate answered

**Decision:** Update bob on athena, apollo, and mac for life.md cutover

| | |
| --- | --- |
| **Outcome** | ANSWERED — Update bob on athena, Update bob + sync plugins on apollo, Update bob on mac (CI build) |
| **Answered via** | telegram |
| **Opened** | 2026-12-29T03:26:13Z |
| **Answered** | 2026-12-29T03:47:16Z |
| **Commands** | 3 of 3 completed |
| **Gate** | custom/custom-99caab6a-2bec-4e21-b63e-3b41973ca343 |

## Results

### update_athena — `commands/update_athena`

```json
{
  "bob_version": "bob 0.10.0+348.g7191b19",
  "host": "athena",
  "status": "updated",
  "vault_root_file_probe": "passed"
}
```

### update_apollo — `commands/update_apollo`

```json
{
  "bob_version": "bob 0.10.0+348.g7191b19",
  "host": "apollo",
  "plugins_synced": true,
  "status": "updated",
  "vault_root_file_probe": "passed"
}
```

### update_mac — `commands/update_mac`

```json
{
  "bob_version": "bob 0.10.0+347.gadea154",
  "host": "mac",
  "status": "updated",
  "vault_root_file_probe": "passed"
}
```

## Your next action

Inspect the host-update gate decision and results. Rerun `scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1`. If Bryan unchecked/deferred any host, keep that host isolated from writes per cutover step 1; once participating hosts pass currency, proceed with cutover steps 2-7 of plan:202612/vault_root_named_life.md (vault_move=agent, glossary_updates=yes, decision_record=yes) for bead bob-cli-19o.1.3.
% macros_enabled:true

### Checkpoint

- **Kind:** `gate_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=3;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fgate_handoff-55bcb464ea9b5616.json;covered=agent-delta%3A20261228224750%3A448b8ec9ad7a9913-->
Verified host currency on all three hosts, captured the Step 2 baseline across `apollo`, `athena`, and `mac`, completed Step 3 pre-cutover preparation, and staged the `/sase_gate` approval turn for the `life.md` vault cutover and rollback plan (`plan:202612/vault_root_named_life.md`, bead `bob-cli-19o.1.3`).

### Step 1 — Host Currency Re-Verification
- Rerunning `scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1` passed on all three hosts:
  - `athena`: `bob 0.10.0+348.g7191b19`, `vault-root-file` current, both plugins `bob-vault-root-file-v1`.
  - `apollo`: `bob 0.10.0+348.g7191b19`, `vault-root-file` current, both plugins `bob-vault-root-file-v1`.
  - `mac`: `bob 0.10.0+347.gadea154`, `vault-root-file` current, both plugins `bob-vault-root-file-v1`.

### Step 2 — Multi-Host Baseline Saved
- Saved full JSON/text baseline outputs for `apollo`, `athena`, and `mac` under `/home/bryan/.cache/sase/bob-cli-19o.1.3-baseline/{apollo,athena,mac}/` (`vault-sync-status`, `conflicts`, `areas-list`, `types-list`, `albums-list`, `capture-targets`, `ready`, `periods-list-p`, `periods-show-all_time`, `props-show-root`, `areas-check`, `areas-sync-d`, `albums-sync-d`, plus `bob-query-and-rg.txt`).
- All three hosts are clean: `last_error: null`, `open_conflicts: []`, `bob conflicts` reports `No conflicts`, `bob areas check` has `0` errors / `0` warnings, and `bob areas sync -d` / `bob albums sync -d` propose `0` changes.
- Confirmed via read-only `bob query` and `rg`:
  - Zero `life.md` collisions anywhere in `~/bob`.
  - Exact 13 direct children with `parent: "[[root]]"`: `all_time.md`, `body.md`, `cash.md`, `dev.md`, `gtd.md`, `job.md`, `legacy_org.md`, `love.md`, `mind.md`, `podcasts.md`, `question.md`, `quotes.md`, `type.md`.
  - Exact remaining references to update: `all_time.md` (`[[root|↑ root]]` → `[[life|↑ life]]`), `area.md`, `_templates/new_note.md`, `_templates/new_prose.md`, and `done/bob_done.md` line 2815 (`[[root]]` → `[[life|root]]`); leaving `bob.md` lines 142 & 152 and `.bob/`, `_conflicts/`, `_meta/`, `_generated/` untouched.

### Step 3 — Pre-Cutover Readiness & Approval Gate
- **Config & chezmoi preview (kept unpublished):** Effective config path is `~/.config/bob/config.yml` on all three hosts (`BOB_CONFIG_FILE` unset everywhere; `XDG_CONFIG_HOME=/Users/bbugyi/.config` on `mac`). Previewed adding `vault:\n  root_file: life` to [config.yml](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/sase/repos/linked/chezmoi/home/dot_config/bob/config.yml).
  - `athena` and `mac` are at `origin/master` (`f51c2219`) with zero unrelated `chezmoi` diff.
  - `apollo` is at `0219e07e` (4 commits behind `f51c2219`: `sase_monitor/SKILL.md` ×7, `snippets.yml`, Mac/tmux scripts, plus `run_onchange` scripts `install_nvim` and `export_snipstop_nvim.sh`). The gate gives Bryan an explicit choice between config-only apply on all 3 hosts (primary) or full `chezmoi update -a --force` on `apollo`.
- **Scheduled writers & quiet window:** Checked via `cronctl status --all --all-schedulers`, `cronctl list`, and Mac `roost status --json` (~23:35 EST, ~4h clear of `athena`'s 03:30 EST `bob-nightly`; Mac lid open, AC 100%, `Obsidian` and `Bob Mac Capture` currently running).
- Checked `sase final context -f json`: `submission_required: false`, `unscanned_writes: []`, `handoff.staged_ref: c7ad8c6c-b4cf-42fc-9015-4c5f06fc4316`, and all repositories clean.

### Staged Gate Descriptor
```json
{
  "instruction": "Nothing starts until this turn ends; finish through `/sase_final`. Do not wait for your own staged gate.",
  "kind": "custom",
  "request_id": "custom-a1cb899c-f1ee-456c-9d65-02b43ddf78bf",
  "schema_version": 1,
  "staged_id": "c7ad8c6c-b4cf-42fc-9015-4c5f06fc4316",
  "status": "staged",
  "workspace_mode": "inherit"
}
```
<!--sase:budget-span:close:3-->

## Continuation Block `block:v1:7d64243da6b9434d35f265966ac0bab9`

- **Node:** `legacy-boundary:20261228233839:fa0a5618d64e632f`
- **Kind:** `legacy_boundary`
- **Parents:** `agent-delta:20261228224750:448b8ec9ad7a9913`
- **Content:** `compat:legacy-boundary:fa0a5618d64e632f`

### Opaque Legacy Boundary

This source lacks recoverable continuation node provenance, so replay does not guess transcript turns from Markdown headings.

- **Source:** agent session `bob-cli-19o.1.3` member `bob-cli-19o.1.3--gate-0`
- **Reason:** source lacks a recoverable continuation node
- **Transcript:** `~/.sase/chats/202612/gh_bobs_org__bob_cli-ace_run-bob_cli_19o_1_3__gate_0-20261228233839.md`

### Protected Legacy Content

**Protected.** This opaque snapshot is included within budget and is not reconstructed into guessed local turns.

````text
# Chat History - ace-run (bob-cli-19o.1.3--gate-0)

- **TIMESTAMP:** 2026-12-29 06:21:50 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-19o.1.3--gate-0

## Prompt

sase gate answer --id custom-a1cb899c-f1ee-456c-9d65-02b43ddf78bf --kind custom

## Response

# Approve life.md vault cutover & rollback plan

Gate state: answered
Reason: gate answered
Selected options: approve_config_only

Branches:

- [x] Approve cutover (config-only apply on all 3 hosts) (approve_config_only)
- [ ] Approve cutover (+ full chezmoi update on apollo) (approve_full_apollo_update)
- [ ] Defer cutover (defer)

Option results:

[
  {
    "id": "approve_config_only",
    "result": {
      "apollo_chezmoi_mode": "config_only",
      "apollo_last_error": null,
      "apollo_open_conflicts": 0,
      "est_time": "2026-12-29 06:21 EST",
      "mac_awake": true,
      "mac_lid": "open",
      "status": "approved"
    }
  }
]

Output tail:

```text
$ commands/approve_config_only
{"status": "approved", "apollo_chezmoi_mode": "config_only", "est_time": "2026-12-29 06:21 EST", "apollo_open_conflicts": 0, "apollo_last_error": null, "mac_awake": true, "mac_lid": "open"}
```


````

---

%macros_enabled:true
# New Query
%model:gemini-4-neon-xhigh

%macros_enabled:false
# Gate answered

**Decision:** Approve life.md vault cutover & rollback plan

| | |
| --- | --- |
| **Outcome** | ANSWERED — Approve cutover (config-only apply on all 3 hosts) |
| **Answered via** | tui |
| **Opened** | 2026-12-29T04:38:41Z |
| **Answered** | 2026-12-29T11:21:49Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-a1cb899c-f1ee-456c-9d65-02b43ddf78bf |

## Results

### approve_config_only — `commands/approve_config_only`

```json
{
  "apollo_chezmoi_mode": "config_only",
  "apollo_last_error": null,
  "apollo_open_conflicts": 0,
  "est_time": "2026-12-29 06:21 EST",
  "mac_awake": true,
  "mac_lid": "open",
  "status": "approved"
}
```

## Your next action

Bryan approved the life.md vault cutover & rollback plan. Check the gate result's `apollo_chezmoi_mode` (`config_only` vs `full_apollo_update`) and any reviewer feedback. Complete cutover steps 4-7 of plan:202612/vault_root_named_life.md for bead bob-cli-19o.1.3 (vault_move=agent, glossary_updates=yes, decision_record=yes; saved Step 2 baseline is in /home/bryan/.cache/sase/bob-cli-19o.1.3-baseline/{apollo,athena,mac}): 1) Recheck readiness across apollo, athena, and mac (0 conflicts, Mac awake, away from bob-nightly, re-query 13 children & zero life.md collisions). 2) Pause competing writers & capture across all 3 hosts (quit Obsidian & Bob Mac Capture on Mac, stop bob-vault-sync & bob-ref-intake.timer on apollo/athena, bootout com.bbugyi.bob-vault-sync on mac, keep clear of bob-tick/bob-gkeep-sync). 3) Execute Step 4 (vault_move=agent) in ~/bob on apollo: move root.md -> life.md (+ add `root` to aliases), update parent: "[[life]]" in the 13 children, update all_time.md nav line to [[life|↑ life]], area.md, _templates/new_note.md, _templates/new_prose.md, and done/bob_done.md line 2815 to [[life|root]]; leave bob.md (2 lines) and .bob/, _conflicts/, _meta/, _generated/ untouched. 4) Step 5a: run `bob vault-sync` on apollo (vault sync owns the commit), converge athena & mac, confirm all 3 hosts have life.md, retargeted children, and no top-level root.md, then resume bob-vault-sync while keeping writers idle. 5) Step 5b: fast-forward linked chezmoi to origin/master, add `vault:\n  root_file: life` to home/dot_config/bob/config.yml, stage a short post-commit /sase_monitor, and submit /sase_final with commit on chezmoi (bead_action=keep) so the host publishes it. 6) In the post-push turn: pull the pushed chezmoi revision on apollo/athena/mac and apply per Bryan's approved mode (`config_only` applies only ~/.config/bob/config.yml on all 3 hosts; `full_apollo_update` runs `chezmoi update -a --force` on apollo and applies only ~/.config/bob/config.yml on athena/mac), run full Step 6 verification against the saved baseline on all 3 hosts, reload Obsidian & restart Bob Mac Capture on Mac, resume writers only on verified hosts, then complete Step 7 (8 glossary strands + 5 decision strands via /sase_memory_write, sase memory init, just docs-gen, just docs-check, close bob-cli-19o.1.3). On any failure or timeout during Steps 4-6, execute the approved rollback plan.
%macros_enabled:true

## Response

Executed Steps 4 and 5a–5b of `plan:202612/vault_root_named_life.md` (`vault_move=agent`, approved `apollo_chezmoi_mode=config_only`) for bead `bob-cli-19o.1.3`, and submitted the `chezmoi` config commit with a staged post-push monitor.

### Readiness & Pre-Move Snapshot
- Rechecked all three hosts (`apollo`, `athena`, `mac`, all running `bob 0.10.0+350.ge1c2fae`): `last_error: null`, `open_conflicts: []`, Mac awake (`lid: open`, AC 100%), ~21h clear of `athena`'s `bob-nightly`, zero `life.md` collisions, and the exact 13 `[[root]]` children + expected backlinks.
- Paused competing writers and sync across all three hosts (`bob-vault-sync.service` and `bob-ref-intake.timer`/`.service` on `apollo`/`athena`; quit Obsidian & Bob Mac Capture and unloaded `com.bbugyi.bob-vault-sync` on `mac`), converged all three hosts, and saved a fresh pre-move baseline under `/home/bryan/.cache/sase/bob-cli-19o.1.3-baseline-pre-move/apollo/`.

### Step 4 & Step 5a — Vault Move & Multi-Host Convergence
- Renamed `~/bob/root.md` → `~/bob/life.md` on `apollo` and added `root` to its `aliases` (leaving its body and `## Areas` catalog untouched).
- Updated `parent: "[[life]]"` in all 13 direct children (`all_time.md`, `body.md`, `cash.md`, `dev.md`, `gtd.md`, `job.md`, `legacy_org.md`, `love.md`, `mind.md`, `podcasts.md`, `question.md`, `quotes.md`, `type.md`).
- Updated `all_time.md` nav line (`[[life|↑ life]]`), `area.md`, `_templates/new_note.md`, `_templates/new_prose.md`, and `done/bob_done.md` line 2815 (`[[life|root]]`); left `bob.md` (lines 147 & 157) and `.bob/`, `_conflicts/`, `_meta/`, `_generated/` untouched.
- Synced via `bob vault-sync` on `apollo`, `athena`, and `mac` (vault sync owned the commit) and verified all three hosts have `life.md`, all 13 retargeted children, no top-level `root.md`, `last_error: null`, and `open_conflicts: 0`.
- Resumed `bob-vault-sync` on all three hosts while keeping writers (`bob-ref-intake.timer`, Obsidian, Bob Mac Capture) paused until Step 6 verification passes.

### Step 5b — Chezmoi Commit & Post-Push Monitor
- Fast-forwarded linked `chezmoi` to `origin/master` (`f51c2219`) and added `vault:\n  root_file: life` to [config.yml](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/sase/repos/linked/chezmoi/home/dot_config/bob/config.yml).
- Dry-ran read-only checks with `BOB_CONFIG_FILE` pointing at the edited file: `bob areas list` reported `root.path: "life.md"` (20 areas, 7 top-level, 0 errors/warnings), `bob areas check` reported 0 errors/0 warnings, and `bob props show life.md` reported `note_kind: "root"` with no ownership diagnostics.
- Staged post-push monitor `ax70w1` (`ax70w1zd15k7`, member `bob-cli-19o.1.3--mon-0`, staged id `57caa700-3e4d-4057-803c-3528bfb61f44`) and submitted `/sase_final` committing `sibling:chezmoi` (`feat(bob): configure vault.root_file as life`, `bead_action: "keep"`). The follow-up turn will apply `~/.config/bob/config.yml` (config-only) across all three hosts, run full Step 6 verification, restart Obsidian & Bob Mac Capture, resume paused writers on verified hosts, and complete Step 7 memory updates.
