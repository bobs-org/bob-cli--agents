# Chat History - ace-run (bob-cli-1ax.1.4--1)

- **TIMESTAMP:** 2026-12-30 04:09:01 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-1ax.1.4--1

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: avep187f1ey4
Inspect with: sase monitor show avep187f1ey4
Monitor turn: bob-cli-1ax.1.4--mon-0
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture

Command:

```sh
Scripts/macos-ci-check
```

Reason:

Re-run pre-land macOS CI (Scripts/macos-ci-check) for bob-cli-1ax.1.4 after fixing CaptureAgendaTaskMarksTests bobCallCount and folded render budget

Next action:

Inspect the Scripts/macos-ci-check outcome. If it failed, diagnose and fix any failing steps in bob-mac-capture, re-verify locally, and rerun Scripts/macos-ci-check through /sase_monitor. Once Scripts/macos-ci-check exits 0: (1) download the render-fixtures artifact from that exact GitHub Actions run (`gh run download <run-id> --repo bobs-org/bob-mac-capture --name render-fixtures --dir "$TMPDIR/mac-marks-render"`) and visually inspect `agenda-task-marks-folded-{760,620}-{light,dark}.png` (verifying non-blank one-line folded rows with marks and `+1` chips, plus spot-check full/narrow/high-contrast PNGs beside `/home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws0-261229_231211/obsidian-marks-ref/{light,dark}-100.png`). (2) If any visual defect appears, fix it, re-verify locally, and rerun Scripts/macos-ci-check. (3) Once CI and visual inspection are clean, stage `Scripts/macos-ci-check --landed` through `/sase_monitor` (with `--cwd /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture -w 0 --start-status "WATCHING CI" --stop-status "WATCHED CI" --timeout 120m` and `--next` instructing the final turn to verify `--landed` exited 0, run `sase bead epic-symbols bob-cli-1ax.1.4`, close ONLY `bob-cli-1ax.1.4` with full verification evidence, and finish via `/sase_final`), then submit `/sase_final` with a `commit` decision for `bob-mac-capture` (`feat(agenda): draw Obsidian task marks on agenda rows`) and `bead_action: "keep"` so the host commits and pushes before `--landed` runs.


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:1391d638f075bfa2516fd4b3a3ffc1ca`

- **Node:** `agent-delta:20261229231211:365ad108adcf2a53`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261229231211:365ad108adcf2a53.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-c4b99feee84c5e37.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%auto
#gh:gh_bobs-org__bob-cli
%id(4, clan=bob-cli-1ax.1, bead=bob-cli-1ax.1.4)
%model:@medium
%w(bob-cli-1ax.1.1, for_epic=false)
%w(bead=bob-cli-1ax.1.1)
Can you complete the work for bead bob-cli-1ax.1.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-1ax.1.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-1ax.1.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-1ax.1.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-1ax.1.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-1ax.1.4 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-1ax.1.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-1ax.1.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-c4b99feee84c5e37.json;covered=agent-delta%3A20261229231211%3A365ad108adcf2a53-->
Implemented Obsidian's task marks for the Mac capture panel's idle agenda (`bob-cli-1ax.1.4`, phase `mac_agenda`) in `bob-mac-capture` and staged pre-land macOS CI (`Scripts/macos-ci-check`) via `/sase_monitor` so we can verify the macOS test suite and visually inspect the rendered PNGs beside Obsidian before landing.

### Summary of Changes (`bob-mac-capture`)

- **Decoding & resolution (`CaptureCore`):**
  - Added [CaptureTaskMark.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/CaptureCore/CaptureTaskMark.swift) with element-wise lossy `marks` decoding (`taskMarks(forKey:)`), unknown-kind handling (drawable fallback `glyph` → `symbol` → `text`, skipping undrawable marks), legacy `todo` deduplication (`effectiveTodoPill`), `U+FE0E` monochrome warning selector, `then.at` resolution, and VoiceOver label joining (`spoken`).
  - Added [TaskMarkTone.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/CaptureCore/TaskMarkTone.swift) with WCAG-checked glyph (≥ 3:1) and text (≥ 4.5:1 / ≥ 6.0:1 increased contrast) inks derived from `PomodoroHomeHue` (`taskTagInk(hue:)`) across light, dark, Now-card, and `needs_you` capsule grounds.
  - Updated [CaptureAgendaModels.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/CaptureCore/CaptureAgendaModels.swift), [CaptureAgendaPresentation.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/CaptureCore/CaptureAgendaPresentation.swift), and [CaptureAgendaSnoozedPresentation.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/CaptureCore/CaptureAgendaSnoozedPresentation.swift) to carry `marks` on full, one-line, duplicate, subtask, and Later today rows, include `marks` in `CaptureAgendaRowKey`, compute `nextMarkTransition`, and detect mark-only snapshot diffs (`differsOnlyInMarks(from:)`).
- **Shared drawing, layout & timer (`BobMacCapture`):**
  - Added [TaskMarksView.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/BobMacCapture/TaskMarksView.swift) with the `20×16` notched robot `Shape` + 6 corner pips in a fixed `1.25 × 1 em` box, `0.8 em` semibold `@machine` (`2 pt` after glyph, `5 pt` between marks), non-selectable/non-animating zero-height strip, per-mark `.help(label)`, and `TaskTitleMarksLayout` / `TaskTitleMarksRow` (title wraps/truncates first; drops `@machine` on robot marks only when space is still tight, while armed tasks keep `@machine`).
  - Wired marks into [CaptureEditorPalette.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/BobMacCapture/CaptureEditorPalette.swift), [CaptureAgendaView.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/BobMacCapture/CaptureAgendaView.swift), and [CapturePanelModel.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift) (preserving `agendaExpanded` across mark-only updates and arming one visible-panel timer for the earliest future `then.at`, rechecked on show, wake, clock change, and snapshot replacement without adding Bob calls).
- **Fixtures, tests & docs:**
  - Added [generate-agenda-task-marks-fixture.sh](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Scripts/generate-agenda-task-marks-fixture.sh) (registered in [justfile](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/justfile)) and recorded [agenda-task-marks.json](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/Fixtures/agenda-task-marks.json) from a freshly built `bob`.
  - Added [CaptureTaskMarkTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/CaptureCoreTests/CaptureTaskMarkTests.swift), [TaskMarkToneTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/CaptureCoreTests/TaskMarkToneTests.swift), [CaptureAgendaTaskMarksTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/BobMacCaptureTests/CaptureAgendaTaskMarksTests.swift), and `testRenderTaskMarksToPNG()` in [CaptureAgendaDesignTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/BobMacCaptureTests/CaptureAgendaDesignTests.swift).
  - Documented task marks in [docs/idle-agenda.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/docs/idle-agenda.md) and recorded a `PROPOSED FOLLOW-UP:` note on `bob-cli-1ax.1.4` for aligning `bob-cli/docs/task-link-marks.md` line 193 with the epic plan's unknown-kind drawing rule.

### Verification Completed

- `just portable-check` on `athena`: **PASSED** (`swift format lint` clean on all touched lines/new files, `swift build --build-tests`, `swift test`: 4,169 tests passed, 0 failures).
- `just check-scripts`: **PASSED** (199 tests + `bash -n`).
- `BOB_CLI_DIR=... just docs-check`: **PASSED** (all gates, 450/450 docs pytest).
- Scratch `bundle.sh --identity '-'` and `./Scripts/typecheck-tests.sh` on `hypnos` (scratch directory deleted afterward): **PASSED** (`Bob Mac Capture.app` built & signed; `PASS` on `BobMacCaptureTests`, `BobMacCaptureInstallHelperTests`, `CaptureCoreTests`, and `RefsCoreTests`).
- Staged pre-land `Scripts/macos-ci-check` monitor `pzbw73` (`omitted_submission_default: carry`, leaving `bob-mac-capture` uncommitted for the inheriting follow-up turn to visually inspect `render-fixtures`, land, run `--landed`, and close `bob-cli-1ax.1.4`).
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:gemini-4-neon-xhigh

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

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-30T07:06:35.597075+00:00 |
| **Finished** | 2026-12-30T07:53:52.499575Z |
| **Elapsed** | 45m 54s of a 2h 0m 0s budget |
| **Output** | 14 KiB · evidence refs: `file:monitor-diagnostic-manifest:pzbw73s953aj`, `file:monitor-retained-log:pzbw73s953aj` · full log: `sase monitor show pzbw73s953aj --all-lines` |

**Why this was monitored:** Run pre-land macOS CI (Scripts/macos-ci-check) for bob-cli-1ax.1.4 task marks and produce render-fixtures for visual inspection

## Last 200 lines of output
<!--sase:budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
 left to run)
macos-ci-check: ci.yml: in_progress (2110s elapsed, 3297s left to run)
macos-ci-check: ci.yml: in_progress (2125s elapsed, 3282s left to run)
macos-ci-check: ci.yml: in_progress (2138s elapsed, 3269s left to run)
macos-ci-check: ci.yml: in_progress (2154s elapsed, 3253s left to run)
macos-ci-check: ci.yml: in_progress (2170s elapsed, 3237s left to run)
macos-ci-check: ci.yml: in_progress (2188s elapsed, 3219s left to run)
macos-ci-check: ci.yml: in_progress (2204s elapsed, 3202s left to run)
macos-ci-check: ci.yml: in_progress (2222s elapsed, 3185s left to run)
macos-ci-check: ci.yml: in_progress (2237s elapsed, 3170s left to run)
macos-ci-check: ci.yml: in_progress (2252s elapsed, 3155s left to run)
macos-ci-check: ci.yml: in_progress (2266s elapsed, 3141s left to run)
macos-ci-check: ci.yml: in_progress (2282s elapsed, 3125s left to run)
macos-ci-check: ci.yml: in_progress (2296s elapsed, 3111s left to run)
macos-ci-check: ci.yml: in_progress (2312s elapsed, 3094s left to run)
macos-ci-check: ci.yml: in_progress (2330s elapsed, 3077s left to run)
macos-ci-check: ci.yml: in_progress (2343s elapsed, 3064s left to run)
macos-ci-check: ci.yml: in_progress (2361s elapsed, 3046s left to run)
macos-ci-check: ci.yml: in_progress (2377s elapsed, 3029s left to run)
macos-ci-check: ci.yml: in_progress (2395s elapsed, 3011s left to run)
macos-ci-check: ci.yml: in_progress (2412s elapsed, 2995s left to run)
macos-ci-check: ci.yml: in_progress (2427s elapsed, 2979s left to run)
macos-ci-check: ci.yml: in_progress (2445s elapsed, 2962s left to run)
macos-ci-check: ci.yml: in_progress (2462s elapsed, 2945s left to run)
macos-ci-check: ci.yml: in_progress (2476s elapsed, 2931s left to run)
macos-ci-check: ci.yml: in_progress (2492s elapsed, 2915s left to run)
macos-ci-check: ci.yml: in_progress (2507s elapsed, 2900s left to run)
macos-ci-check: ci.yml: in_progress (2525s elapsed, 2882s left to run)
macos-ci-check: ci.yml: in_progress (2539s elapsed, 2868s left to run)
macos-ci-check: ci.yml: in_progress (2554s elapsed, 2852s left to run)
macos-ci-check: ci.yml: in_progress (2570s elapsed, 2837s left to run)
macos-ci-check: ci.yml: in_progress (2586s elapsed, 2821s left to run)
macos-ci-check: ci.yml: in_progress (2604s elapsed, 2803s left to run)
macos-ci-check: ci.yml: in_progress (2620s elapsed, 2787s left to run)
macos-ci-check: ci.yml: in_progress (2636s elapsed, 2771s left to run)
macos-ci-check: ci.yml: in_progress (2649s elapsed, 2758s left to run)
macos-ci-check: ci.yml: in_progress (2662s elapsed, 2745s left to run)
macos-ci-check: ci.yml: in_progress (2679s elapsed, 2728s left to run)
macos-ci-check: ci.yml: in_progress (2694s elapsed, 2713s left to run)
macos-ci-check: ci.yml: in_progress (2712s elapsed, 2694s left to run)
macos-ci-check: ci.yml: in_progress (2730s elapsed, 2676s left to run)
macos-ci-check: ci.yml: https://github.com/bobs-org/bob-mac-capture/actions/runs/52700340405
macos-ci-check: required job scripts (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required job macos (failure)
  [ok] Set up job
  [ok] Check out repository
  [ok] Show toolchain
  [ok] Build
  [ok] Test (1/2)
  [ok] Upload shard 1 report and render fixtures
  [skipped] Upload shard 1 hang samples
  [failure] Test (2/2)
  [ok] Upload shard 2 report and render fixtures
  [ok] Upload shard 2 hang samples
  [skipped] Compare shards
  [skipped] Combine render fixtures
  [skipped] Upload render fixtures
  [ok] Lint Swift formatting
  [ok] Bundle
  [ok] Verify plist and signature
  [ok] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [ok] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: ci.yml: failed: macos: Test (2/2) (failure)
macos-ci-check: failed Swift tests
  BobMacCaptureTests.CaptureAgendaTaskMarksTests testVisiblePanelMarkTimerFiresRechecksOnShowWakeClockAndReplacementWithoutBobCalls
macos-ci-check: deleted remote branch ci/precommit/56a4c36a457e37d138e2936c8ee5ab44
```

<!--sase:budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-627a7ab25ea22a92.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-1ax.1.4--mon",
    "monitor_id": "pzbw73s953aj",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261229231211:365ad108adcf2a53"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:c69530478c19280bb6874b4a5c86e1004d564019f50efb1d252ef6740551415f",
    "starter_agent": "bob-cli-1ax.1.4--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/29/20261229231211"
  },
  "recorded_at_epoch": 1798614477.9584346,
  "schema_version": 1
}
```


## Your next action

Inspect the Scripts/macos-ci-check outcome. If it failed, diagnose and fix any failing steps in bob-mac-capture, re-verify locally, and rerun Scripts/macos-ci-check through /sase_monitor. Once Scripts/macos-ci-check exits 0: (1) download the render-fixtures artifact from that exact GitHub Actions run (`gh run download <run-id> --repo bobs-org/bob-mac-capture --name render-fixtures --dir "$TMPDIR/mac-marks-render"`) and visually inspect the `agenda-task-marks-*` PNGs (light, dark, 760/620, narrow 440/300, folded, and increased contrast) with read_file beside Obsidian renders (at `/home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws0-261229_231211/obsidian-marks-ref/{light,dark}-100.png`, or regenerate via `node scripts/preview-task-link-agent-marks.cjs` from bob-plugins if missing). (2) If any visual defect appears, fix it, re-verify locally, and rerun Scripts/macos-ci-check. (3) Once CI and visual inspection are clean, stage `Scripts/macos-ci-check --landed` through `/sase_monitor` (with `--cwd <bob-mac-capture> -w 0 --start-status "WATCHING CI" --stop-status "WATCHED CI" --timeout 120m` and `--next` instructing the final turn to verify `--landed` exited 0, run `sase bead epic-symbols bob-cli-1ax.1.4`, close ONLY `bob-cli-1ax.1.4` with full verification evidence, and finish via `/sase_final`), then submit `/sase_final` with a `commit` decision for `bob-mac-capture` (`feat(agenda): draw Obsidian task marks on agenda rows`) and `bead_action: "keep"` so the host commits and pushes before `--landed` runs.
%macros_enabled:true

## Response

Diagnosed the single macOS CI failure from run `52700340405`, visually inspected the Shard 1 `agenda-task-marks-*` renders beside Obsidian's reference PNGs, fixed both the test assertion and the folded-render budget, re-verified locally and on `hypnos`, and staged a fresh pre-land `Scripts/macos-ci-check` via `/sase_monitor`.

### Diagnosis & Visual Inspection (`run 52700340405`)

- **Only CI failure (1 of 6,745 tests in Shard 2; Shard 1, `scripts`, formatting, bundle, launch smoke, and install all passed):**
  - `CaptureAgendaTaskMarksTests.testVisiblePanelMarkTimerFiresRechecksOnShowWakeClockAndReplacementWithoutBobCalls` failed at `XCTAssertEqual(initialBobCalls, 1)` with `5 != 1` because [fake-bob](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/Fixtures/fake-bob#L473-L478) appends 5 lines per invocation (`argv=`, `HOME=`, `PATH=`, `BOB_DIR=`, `BOB_PRIORITY_ROLL_SEED=`) and `bobCallCount()` counted all non-empty lines instead of `argv=` lines.
- **Visual inspection of Shard 1 `agenda-task-marks-*` PNGs beside Obsidian (`light-100.png` / `dark-100.png`):**
  - **Full (760, 620), narrow (440, 300), and increased-contrast (760, 620) in light & dark:** Clean. Notched robot geometry, all 6 corner pips (`ask`, `cross`, `check`, amber `check`, `ring`, `dot`, `dashed`), `needs_you` capsule (with 1 pt stroke in Increase Contrast), machine tag inks, amber dotted-underlined `@zeus`, monochrome `⚠︎ TODO 1` armed halo, dashed `off` pill, subtask/duplicate/Later-today rows, and narrow-width `@machine` dropping (keeping robot on running tasks and keeping `@machine` on armed tasks) match Obsidian and the spec.
  - **Folded (`agenda-task-marks-folded-{760,620}-{light,dark}.png`):** Rendered blank except for `5 more` because `budget: 460` was ~3 pt below the one-line folded height (~463 pt), crossing into `ScrollView` overflow (which renders blank under `RenderFixtureWriter`).

### Fixes Applied

- [CaptureAgendaTaskMarksTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/BobMacCaptureTests/CaptureAgendaTaskMarksTests.swift):
  - Updated `bobCallCount()` to filter on `hasPrefix("argv=")` and asserted `bobCallCount() == initialBobCalls + 1` after the replacement snapshot refresh.
  - Replaced async `Task { @MainActor }` cancellation in `FakeMarkTimerScheduler` with an `NSLock`-backed cancellation set so cancellation is synchronous and race-free.
  - Added `budget: 520` to `testTaskMarksFixtureMatchesPlannedHeightAcrossWidthsAndFolds()`, asserting `!plan.overflows` and `plan.groupStates[current] == .oneLineTasks`.
- [CaptureAgendaDesignTests.swift](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/linked/bob-mac-capture/Tests/BobMacCaptureTests/CaptureAgendaDesignTests.swift):
  - Raised `task-marks-folded` budget from `460` to `520` so the fixture folds to one-line tasks without entering `ScrollView` overflow.

### Verification & Next Step

- `swift format lint` on both edited test files: **0 warnings** on touched code.
- `CaptureTaskMarkTests` & `TaskMarkToneTests` (Swift 6.4 on `apollo`): **PASSED** (1 unrelated Swift 6.4 Linux `CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans` failure that passes on Swift 6.0.3 and macOS CI).
- `just check-scripts`: **PASSED** (`bash -n` + 199/199 tests).
- Scratch `./Scripts/bundle.sh --identity '-'` and `./Scripts/typecheck-tests.sh` on `hypnos` (scratch copy removed afterward): **PASSED** (`Bob Mac Capture.app` built & signed; `PASS` on `BobMacCaptureTests`, `BobMacCaptureInstallHelperTests`, `CaptureCoreTests`, `RefsCoreTests`).
- Staged pre-land `Scripts/macos-ci-check` monitor `avep18` (`avep187f1ey4`, `omitted_submission_default: carry`, keeping `bob-mac-capture` uncommitted until CI and folded-PNG visual verification pass).
