# Chat History - ace-run (bob-cli-s9.16.1.1--1)

- **TIMESTAMP:** 2026-12-01 20:24:58 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-s9.16.1.1--1

## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:f5fdc56a77339fce90ef40c34e94f1c8`

- **Node:** `agent-delta:20261201174624:1c78644bf41c6cd6`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261201174624:1c78644bf41c6cd6.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-c7a631b9431ec88d.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%id(1, clan=bob-cli-s9.16.1, bead=bob-cli-s9.16.1.1)
#gh:gh_bobs-org__bob-cli
%m:@xlarge 
%auto
Can you complete the work for bead bob-cli-s9.16.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-s9.16.1.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-s9.16.1.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-s9.16.1.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-s9.16.1.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-s9.16.1.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-s9.16.1.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-s9.16.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-c7a631b9431ec88d.json;covered=agent-delta%3A20261201174624%3A1c78644bf41c6cd6-->
Checking whether prior agents already landed baseline work in bob-plugins.

Running the real-Obsidian smoke test first, since that's the step that failed last time.

Picker still doesn't open on the hotkey. Adding a runtime diagnostic to tell key-dispatch failure apart from command failure.

Now I'll add a failure diagnostic for the dependency picker.

Moving the key listener into the untimed setup so diagnostics don't add to the timed window.

Key event isn't observed, and invoking the command directly also doesn't open `.bob-cnp-input`. Checking what the command actually renders.

The command itself doesn't open the picker in the scratch vault. Expanding the diagnostic to capture what the command does.

The command returned false and raised a Notice. Capturing the notice text to see why.

The synthetic vault lacks the bullet-property config the picker needs. Finding where that config is loaded from.

The sandbox writes an empty `{}` Bob config, so the bullet-property picker has no `dependsOn` property. Checking what minimal config the picker needs.

The picker needs only `properties: [{name: dependsOn, values: local_task_id}]`. Checking how the sandbox config is tested/reported before changing it.

Now implementing the minimal scratch Bob config, recorded in the fixture overrides.

Picker now opens and the target row appears; the Tab-to-mark step doesn't produce the expected "adds 1" strip. Checking the stage's marking keys and strip text.

Tab is sent without a virtual key code (only Enter/End get one). Adding Tab's code plus a sanitized diagnostic for the marking step.

Plain Enter on a Depends-on row commits on one press (per `docs/task-relations.md:147`). I'll switch the gesture to type → wait for the target row selected → Enter.

Running the smoke test with the select-and-Enter gesture.

Smoke passes across all three scenarios. Checking whether the edit also writes a BLOCKS mirror into the target note, which the per-sample reset would need to clear.

Cross-note BLOCKS mirrors default on, so each sample leaves a mirror in the target note that the reset doesn't remove. Checking the mirror line format.

I'll make the gesture's postcondition include the cross-note BLOCKS mirror (so the timed window covers the full write set) and have the reset restore the target note too.

Python's string escaping collapsed my `\\` sequences. Checking the file for every affected escape.

Expression verified. Rerunning the smoke test.

The mirror isn't where I expected. Capturing the target note's actual post-gesture state (temporary debug).

All four cases evaluate correctly. Rerunning the smoke test.

Smoke passes. Now verifying the per-sample reset holds across repeated samples with a short multi-sample synthetic run.

Multi-sample synthetic run passes (first-use + 2 warmups + 4 steady samples; steady median 1705.5 ms). Checking the first-use figure and the Markdown rendering.

Harness works across repeated samples. Checking what the profiler's source-dirtiness probe covers, since publishable measurements need clean source.

The synthetic benchmark covers the plan's counters. Running it with defaults to confirm it works.

Now editing the tests: fixture-override expectations, the gesture-shape test, and new coverage for the scratch Bob config and target-note expression.

Now sanitizing the notice diagnostic (classify against known plugin messages, not raw text) and exporting the expression builder.

All 56 profiler tests pass. Reviewing the full diff.

Diff looks right. Checking whether profiler docs mention the operations or the scratch config.

Docs don't mention the dependency-edit operation yet. Reading the docs memory before changing `docs/`.

The docs memory governs bob-cli docs; this page belongs to bob-plugins, so I'll follow the plan's `docs:gen`/`docs:check` gate. Reading the remaining profiler doc sections.

The repeat-driver docs show how a frozen-input A/B works. Updating the profiler section of `docs/develop/validation.md` for the dependency-edit operation.

Also documenting the synthetic work-count benchmark the earlier commit added.

Running the standard gates: `npm test`, `npm run validate`, and the docs gates with `BOB_CLI_DIR` set to this bob-cli checkout.

Gates pass: `npm test` 10,851/10,855 with 0 failures (4 skipped), `validate` 12/12, docs gen/check clean. Rerunning the smoke on the final code, then syncing.

Sync refused `bob-ledger-tools` because another checkout's build has already landed as `04d7992`. Following the documented refusal workflow.

Taking my side: upstream's slice end (`async function supportedOperationIds(`) never matches, since that function isn't async.

Rebased onto `04d79925`; profiler tests pass (56/56). Rerunning all gates plus the smoke on the new base.

Upstream `33b4bfe1` added a `@codemirror/state` devDependency and a lockfile; this checkout's `node_modules` predates it. Installing from the lockfile and rerunning `npm test`.

All gates green on the new base: `npm test` (10,857 unit + 35 perf, 0 failures), `validate`, docs gen/check, and the smoke. Final sync check:

Sync is clean (34 unchanged). Next I'll stage the clean-source athena baseline through `/sase_monitor`.

Checking the profiler's `--bob-binary` default and the npm wrapper before writing the monitor command.

Checking epic symbols now so the follow-up knows what's outstanding.

No epic symbols for this phase. Staging the clean-source baseline monitor; it runs after the host commits this turn's bob-plugins changes.

Monitor `sbqx7n` is staged. Finishing through `/sase_final` with a commit decision for bob-plugins.

The monitor needs committed, clean source, so I'm submitting an explicit commit with `bead_action: keep` (the baseline measurement is still pending).

The dependency-edit profiler operation now works end to end, but the athena baseline hasn't been measured yet. That run needs this turn's fixes committed first, so it's queued as monitor `sbqx7n` and bead `bob-cli-s9.16.1.1` stays open until its follow-up agent publishes the results and closes it.

**What earlier agents left:** the harness code had landed (`362aa667`, `94fb0947`), but nothing was ever measured. The first verification run failed because the dependency picker never opened. The second never started because its monitor command was malformed (`verification: not found`).

**What was broken, and the fixes** (all in bob-plugins `scripts/obsidian-perf*.cjs`):
- **Picker never opened:** the isolated profile writes an empty Bob config, so the picker refused with "Bullet property config must define a non-empty properties list". Gesture profiles now get a private config that defines only the `dependsOn` property. The report records it as `fixtureOverrides.bobConfig`; background-only profiles still get an empty config.
- **Tab-marking never registered:** the gesture now types the target, waits until that row is selected, and commits with one Return, which is the normal one-press path for adding a dependency.
- **Samples didn't start from the same state:** the edit also writes an `[id::]` field on the target task and a BLOCKS line under it in the other note. A sample now passes only when both notes have the expected saved changes. The reset between samples restores both notes, so every sample starts from identical files.
- Failure diagnostics report only yes/no checks, counts and known message types, never note text. They're set up before the timed window, so they don't add to the measured time.

**Verification:**
- The test-vault smoke run passes all three scenarios.
- A longer all-enabled test-vault run (1 first-use, 2 warmups, 4 samples) measured the dependency edit at 1,765.5 ms first-use and 1,705.5 ms median. The close-task operation sits near 2,050 ms, which looks like Obsidian's ~2 s autosave delay. I didn't confirm that.
- `npm test` passes: 10,857 unit tests with no failures, and 35/35 performance tests. `npm run validate` (12/12), the docs generate/check gates and `bob plugins sync` are all clean.
- The synthetic benchmark (default size, 10 samples) shows the starting point later phases should improve. The navigation dependency picker reads all 1,203 notes on every access. Freshness re-processes all 12,000 task rows after a one-note change, and does no work on an unchanged repeat read.
- I added the new operation and the benchmark to `docs/develop/validation.md`.

**Rebase onto upstream:**
- `bob plugins sync` first refused one plugin because another agent's build was deployed. That build had already landed upstream, so I fast-forwarded to `04d79925` as the deploy docs describe (no force flag).
- One test file conflicted with upstream `e1922019`. I kept my version, because upstream's assertion slices the wrong section of the file (it looks for a function name that doesn't exist).
- Upstream added a dependency, so I ran `npm ci` to make the tests runnable.

**Still to happen (monitor `sbqx7n`):** athena's load average was 18, so the monitor waits up to 60 minutes for it to drop below 5 and records the load. It then runs the synthetic benchmark and the real-vault all-enabled profile (1 first-use, 3 warmups, 10 samples) on the committed code. Its follow-up agent will:
- check the reports for private data
- publish them with `sase artifact create`
- note the commands, commit SHA, fingerprints, results, and a recipe for the final before/after comparison on the bead
- close only `bob-cli-s9.16.1.1`

This phase has no outstanding epic-symbol entries. I logged this turn's details on the bead, plus one `PROPOSED FOLLOW-UP`: older bob-plugins checkouts fail `npm test` until `npm ci` installs the new dependency.
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:opus@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
OUT=/tmp/bob-cli-s9.16.1.1-baseline; mkdir -p -m 700 "$OUT"; echo "HEAD $(git rev-parse HEAD)"; echo porcelain-begin; git status --porcelain; echo porcelain-end; echo "start $(date -Is) host $(hostname) load $(cut -d" " -f1-3 /proc/loadavg)"; n=0; i=0; while [ $n -lt 3 ] && [ $i -lt 60 ]; do l=$(cut -d" " -f1 /proc/loadavg); if awk -v l="$l" "BEGIN{exit !(l<5)}"; then n=$((n+1)); else n=0; fi; i=$((i+1)); if [ $n -lt 3 ]; then sleep 60; fi; done; echo "load-gate checks=$i consecutive-below-5=$n load $(cut -d" " -f1-3 /proc/loadavg) at $(date -Is)"; D=$(date +%F); echo "fixture-date $D"; node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10 --output "$OUT/dependency-gestures-synthetic-baseline.json" && xvfb-run -a node scripts/obsidian-perf.cjs --scenario all-enabled --fixture-date "$D" --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --runs 10 --warmups 3 --output "$OUT/dependency-edit-athena-baseline.json"; rc=$?; echo "end $(date -Is) load $(cut -d" " -f1-3 /proc/loadavg) rc=$rc"; exit $rc
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/linked/bob-plugins
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-12-02T00:13:31.611340+00:00 |
| **Finished** | 2026-12-02T01:11:58.645110Z |
| **Elapsed** | 56m 25s of a 4h 0m 0s budget |
| **Output** | 658 bytes · evidence refs: `file:monitor-diagnostic-manifest:sbqx7n2zzvf7`, `file:monitor-retained-log:sbqx7n2zzvf7` · raw output omitted: `facts_only` · full log: `sase monitor show sbqx7n2zzvf7 --all-lines` |

**Why this was monitored:** Capture the clean-source athena dependency_edit baseline and synthetic work-count baseline for bob-cli-s9.16.1.1 after the harness repair commits

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-d3d625d5c5553891.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "OUT=/tmp/bob-cli-s9.16.1.1-baseline; mkdir -p -m 700 \"$OUT\"; echo \"HEAD $(git rev-parse HEAD)\"; echo porcelain-begin; git status --porcelain; echo porcelain-end; echo \"start $(date -Is) host $(hostname) load $(cut -d\" \" -f1-3 /proc/loadavg)\"; n=0; i=0; while [ $n -lt 3 ] && [ $i -lt 60 ]; do l=$(cut -d\" \" -f1 /proc/loadavg); if awk -v l=\"$l\" \"BEGIN{exit !(l<5)}\"; then n=$((n+1)); else n=0; fi; i=$((i+1)); if [ $n -lt 3 ]; then sleep 60; fi; done; echo \"load-gate checks=$i consecutive-below-5=$n load $(cut -d\" \" -f1-3 /proc/loadavg) at $(date -Is)\"; D=$(date +%F); echo \"fixture-date $D\"; node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10 --output \"$OUT/dependency-gestures-synthetic-baseline.json\" && xvfb-run -a node scripts/obsidian-perf.cjs --scenario all-enabled --fixture-date \"$D\" --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --runs 10 --warmups 3 --output \"$OUT/dependency-edit-athena-baseline.json\"; rc=$?; echo \"end $(date -Is) load $(cut -d\" \" -f1-3 /proc/loadavg) rc=$rc\"; exit $rc",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/linked/bob-plugins",
    "member_agent_name": "bob-cli-s9.16.1.1--mon",
    "monitor_id": "sbqx7n2zzvf7",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261201174624:1c78644bf41c6cd6"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:3785ee65219182c4a6a97922ccc7de0d4204c2b9b63d4a3c5087c762275e8d6d",
    "starter_agent": "bob-cli-s9.16.1.1--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/01/20261201174624"
  },
  "recorded_at_epoch": 1796170532.901455,
  "schema_version": 1
}
```


## Your next action

Baseline monitor for bob-cli-s9.16.1.1 finished. Work in the bob-plugins linked checkout (open it with sase repo open bob-plugins). Read the full log with sase monitor show <id> --all-lines. 1) Check the log: HEAD SHA, the porcelain block must be empty (clean source), the load-gate line, the fixture date, and that both commands exited 0. If the benchmark or profile failed or the source was dirty, diagnose from the output (the profiler emits sanitized dependency picker and dependency stage diagnostics), fix the harness, rerun node --test scripts/test-obsidian-perf.cjs, npm test, npm run validate and node scripts/test-obsidian-perf-smoke.cjs, run bob plugins sync, then submit /sase_final with a commit decision for bob-plugins and re-stage this same monitor command; never close the bead on a failed or dirty-source run. 2) On success, sentinel-scan /tmp/bob-cli-s9.16.1.1-baseline/*.json and *.md: no /home/bryan/bob path, no scratch-root path, no vault note basenames or note text. 3) Read sase_artifacts.md with sase memory read, then register all four files (dependency-gestures-synthetic-baseline.json and .md, dependency-edit-athena-baseline.json and .md) with sase artifact create -b bob-cli-s9.16.1.1 -l <label> -p <path>. 4) Append one bead note on bob-cli-s9.16.1.1 with: exact argv of both commands, plugin source SHA and dirty flag, host, date, fixture date, load at start, gate and end, the report input, config and fixture fingerprints and Obsidian and Bob versions, dependency_edit first-use, steady median and p95 and sample counts plus the other all-enabled operations, top CPU attribution and Long Tasks for dependency_edit, the synthetic counters (body reads, peak concurrent reads, row adaptations, evaluations, median and p95 for firstAccess, repeatAccess and oneNoteChanges), the artifact refs, and this frozen-input A/B recipe for the evidence phase: copy ~/bob once into a private 0700 snapshot that is never archived, then run scripts/obsidian-perf.cjs from a git worktree at this baseline SHA and from the final SHA with the same --vault snapshot, --fixture-date, --scenario all-enabled, --runs 10 and --warmups 3, and compare input fingerprints. 5) Run sase bead epic-symbols bob-cli-s9.16.1.1 (empty at handoff), then close only bob-cli-s9.16.1.1 with sase bead close and a verification note. Never close bob-cli-s9.16.1 or any ancestor, never run sase bead open, and do not create beads; record follow-ups as PROPOSED FOLLOW-UP bead notes. Finish through /sase_final.
%macros_enabled:true

## Response

The baseline run passed: clean source at `03c68bbe`, load gate cleared, both commands exited 0. Now extracting the report fields and privacy-scanning the outputs.

Live-vault drift during the run is expected and documented (git sync); the profile measured a frozen copy. Extracting the per-operation results.

Aggregating CPU attribution and Long Tasks for `dependency_edit` across the first-use and steady-state windows.

CPU and Long Task data extracted. Now running the privacy sentinel scan over all four reports: private paths, scratch roots, and vault note basenames.

The only basename hits are generic words (`id`, `name`, `status`, `athena`). Confirming each is a schema key, plugin id or host, not a note reference.

Sentinel scan is clean: every long string is fixed profiler text. Checking a Markdown quirk I noticed: a blank line splits the profile summary's table.

Registering the four reports as permanent snapshots on the bead.

The first registration succeeded, then the second call stalled until the 2-minute timeout. Checking what got registered before retrying.

Each registration takes about 2 minutes of CPU, so it's slow rather than stuck. Registering the two profile reports in one call with a long timeout.

All four are registered. Checking the bead for a duplicate attachment left by the call that timed out, and reading its current notes.

No epic symbols are outstanding. One last check for the A/B recipe: whether `--fixture-date` has to be the run's own date, or whether a later replay can reuse this baseline's 2026-12-01.

Any valid date works, so both A/B runs can reuse 2026-12-01. Writing the baseline bead note.

Baseline note recorded. Adding the Markdown-table follow-up, then closing the bead.

Bead `bob-cli-s9.16.1.1` is closed. Confirming both checkouts are clean before submitting the final declaration.

Bead `bob-cli-s9.16.1.1` is closed and the dependency-edit baseline is published. The run measured clean, committed source.

**Run check:**
- bob-plugins was at `03c68bbe` with no uncommitted changes, and the reports confirm it (`pluginSourceDirty=false`).
- The load gate took about 25 minutes to clear: load fell from 8.98 at start to 4.02, and ended at 4.63.
- Both commands exited 0 and the fixture date was 2026-12-01.

**Results (all plugins enabled, athena, real vault):**

| Operation | First use | Median | p95 |
| --- | ---: | ---: | ---: |
| dependency_edit | 6,914 ms | 4,236 ms | 4,912 ms |
| walk | 3,289 ms | 3,871 ms | 10,566 ms |
| close_task | 5,012 ms | 2,623 ms | 5,199 ms |

The other four operations (open_today, type, switch_note, save) are in the bead note. Each operation had 1 first use, 3 warmups and 10 measured samples.

- **Where the dependency edit spends CPU:** in a typical sample, bob-ledger-tools uses about 60% and unattributed code about 28%. bob-navigation-hotkeys, which owns the picker, uses only about 2%. So the picker's file-scan improvements alone won't move the real-vault median much; the evidence phase needs to compare the change per plugin.
- **Long Tasks (over 50 ms):** a median of 18 per sample, totalling about 3.3 s per sample. The longest was 525 ms.
- **Synthetic benchmark:** the navigation picker and the status cycler read all 1,203 note bodies on every access, including repeat accesses. Freshness re-processes all 12,000 rows (48,000 evaluations) after a one-note change, and does nothing on an unchanged repeat. This is the starting point the later phases should improve.

**Privacy scan:** all four reports are clean. They contain no private or scratch paths and no note text. The only matches against the 6,684 vault note names were generic words like `id`, `name` and `status` used as report fields, plugin ids, the host name and the platform.

**Live-vault caveat:** `~/bob` changed during the 31-minute run, almost certainly git sync, so the report flags `sourceChangedDuringProfile=true`. Every sample measured the profiler's private copy, so the numbers are valid. But re-running against `~/bob` won't reproduce this input, so the final comparison needs a frozen copy.

**Published:** the four reports are attached to the bead as `file:explicit:c9caaa5ebf4c3b940a21050f`, `file:explicit:4fa37cc79d12adfb1436f1ba`, `file:explicit:00c62ee790e682325335d42e` and `file:explicit:8216570c53c06cbbbaa2e5f4`. The bead note also has:
- the exact commands, versions and input fingerprints
- the hashes of the three plugin builds that were measured
- the full CPU and Long Task breakdown
- the recipe for the final before/after comparison: one private 0700 copy of `~/bob`, a git worktree at `03c68bbe` (no rebuild needed, since the profiler installs the committed plugin builds), and the same options for both runs

**Other notes:**
- No epic-symbol entries were outstanding, and this turn changed no files in either repository, so there was nothing to commit.
- Registering each file with `sase artifact create` took about 2 minutes. One call hit the default timeout partway through, so I re-ran it. The bead shows exactly four attachments.
- I logged one `PROPOSED FOLLOW-UP`: the profiler's Markdown summary puts a blank line after the table header (`scripts/obsidian-perf.cjs:2167`), so the operations table doesn't render. That bug dates from the profiler's first commit and doesn't affect the JSON. I left it alone so the measuring code stays the same for the comparison.
