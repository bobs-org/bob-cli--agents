# Chat History - ace-run (gp.f0--plan)

- **TIMESTAMP:** 2026-11-30 13:27:22 EST
- **MODEL:** claude/opus
- **AGENT:** gp.f0--plan

**Plan:** /home/bryan/.sase/plans/202611/inline_work_log_star.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/inline_work_log_star.md`

> # Inline `*` Work Log star entry on the close line
> ## Goal
> Today a close line takes at most one inline Work Log entry, and that entry logs to one
> task: `x wired the lexer` logs to the first worked task, and `x 2 athena agent` logs to
> task 2. To log one entry to **every** worked task you need a child star bullet:
> ```text
> x!
> - * wrapped up the release
> ```
> The user wants the star on the close line itself, when it is the close's only Work Log

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli 
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `5`
- **Prefix reset:** historical evidence projection for older agent-session monitor results
- **Shared ancestry reused:** `2` attributed node(s)

## Continuation Block `block:v1:3590143539bab0c180d1e07a199158cc`

- **Node:** `agent-delta:20261130112342:dd3e9433166dc014`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261130112342:dd3e9433166dc014.json`
- **Checkpoint:** `local:continuation/checkpoints/gate_handoff-f51f49e3801295c0.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

#gh:gh_bobs-org__bob-cli Can you help me add a new behavior for the `.` capture alias? Namely, when used
at the start of a work log bullet (supported with the `x` and `x=` capture syntaxes),
then we should expand `.` to `*`. See the ^dot-to-star-bulk-work task in the
~/bob/bob.md file for context.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

### Checkpoint

- **Kind:** `gate_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fgate_handoff-f51f49e3801295c0.json;covered=agent-delta%3A20261130112342%3Add3e9433166dc014-->
I'm reading the capture-alias rewrite code and glossary to map how `.` currently behaves on `x`/`x=` work-log bullets.

Still mapping the grammar: checking how the editor parser lexes `x`/`x=` child bullets and star heads, so the new alias can be proved from bob's own grammar.

I'm probing the installed `bob` to see how the editor parser treats `- .` vs `- *` under `x`, `x=`, and chain closes.

Found the draft-level editor parser (`parse_for_editor`). Checking how the drawer-marker rule probes it, since the new rule should mirror that pattern.

Now checking the Bob Mac Capture side: how it decides which aliases "hold" edits and Return, and how it maps alias ids to tip lessons.

Bob-side picture is clear. Now reading Mac Capture's AGENTS.md and the docs memory note so the plan's validation and doc steps are right.

The glossary `capture-alias` strand will go stale with this change, so I'm checking the memory-write routing before putting that edit in the plan.

Nearly done exploring. Checking the Mac typing-tips doc for an untipped-alias list and the existing bob rewrite test layout, then I'll write the plan.

I have everything I need. Writing the tale plan now.

Fixing two sloppy test-list entries before validating.

Fixing the frontmatter: adding `title`/`goal` and turning the memory decision into a proper memory toggle.

Validation passes with one coverage warning about how the body names the strand file. Trying to clear it.

Validation is clean (0 warnings). Submitting the plan.

I've written a single-agent plan (tale, sized medium) for the `.` → `*` Work Log alias, validated it with no warnings, and submitted it. It now waits for your approval in the plan gate; I haven't changed any source files.

**What the plan does**

- **Where it fires:** when the caret ends a `.` that is the first token of a top-level Work Log bullet under `x` or `x=`, `bob capture-rewrite --cursor` turns it into `*`. That makes it a star bullet, which logs the entry to every worked task that has no entry of its own. So `x=read2=!` followed by `- .` becomes `- *`.
- **How bob decides:** it swaps the `.` for `*` and runs the existing editor parser on the result. The alias fires only if that parser reads the `*` as a star bullet. This covers plain `x`, numbered or sized closes, `x` inside a chain line, and both `x=` forms.
- **Where it stays literal:**
  - two-space detail bullets
  - a `.` glued to text, like `- .gitignore`
  - checkbox bullets
  - link-form closes like `@r:id=x`
  - ordinary task, project-note, notebook and record bullets (a project note's `- .` still opens the Move picker)
  - drafts where a `*` at that spot would be an error
- **Same rules as the other aliases:** it only happens while typing. `bob capture`, `capture-parse`, paste and templates keep the literal `.`. The alias gets a new id, `work_log_star`, but no "Next time" tip, because a star bullet opens no list or picker to show one in.
- **Scope:** code and tests in `rewrite.rs` and `alias_tip.rs`, the `capture-rewrite` help, `docs/capture.md`, and the regenerated reference docs. In bob-mac-capture it touches only docs: the `.` row in `docs/keyboard.md` and one sentence in `docs/capture-panel.md`.

**Decision I made for you:** Mac Capture will not hold later keystrokes until bob answers for this alias, the way it does for `x`/`s` and the `.` inside `x=`. The hold buffers every key, so a fast `..` would come out as `- *.` instead of one literal `.`. bob answers in about 5 ms, and if a key does get there first, the `.` just stays visibly literal. This also means the Mac app needs no Swift change; the current app already applies bob's edit.

**Decision for you at approval:** whether to update the glossary note on capture aliases (default yes). Its claim that an alias fires "only where that sigil would act at the caret by opening its picker or filling a close slot" stops being true, because a star bullet does neither.

**Left out:** `;` → `*` in the same spot, and a `*` on the `x` line itself (`x . text`), since star bullets only exist as child bullets.
<!--sase:budget-span:close:1-->

## Continuation Block `block:v1:a33c3f4832388080dd08a60516d01338`

- **Node:** `legacy-boundary:20261130120423:cebb6fca8cee690b`
- **Kind:** `legacy_boundary`
- **Parents:** `agent-delta:20261130112342:dd3e9433166dc014`
- **Content:** `compat:legacy-boundary:cebb6fca8cee690b`

### Opaque Legacy Boundary

This source lacks recoverable continuation node provenance, so replay does not guess transcript turns from Markdown headings.

- **Source:** agent session `gp` member `gp--gate`
- **Reason:** source lacks a recoverable continuation node
- **Transcript:** `~/.sase/chats/202611/gh_bobs_org__bob_cli-ace_run-gp__gate-20261130120423.md`

### Protected Legacy Content

**Protected.** This opaque snapshot is included within budget and is not reconstructed into guessed local turns.

````text
# Chat History - ace-run (gp--gate)

- **TIMESTAMP:** 2026-11-30 12:05:49 EST
- **MODEL:** claude/opus
- **AGENT:** gp--gate

## Prompt

sase gate answer --id 931121f9-e975-4a96-85a8-23df00cf4bd1 --kind plan

## Response

# Tale ready for review: dot_to_star_work_log_alias.md

Gate state: answered
Reason: gate answered
Selected options: approve, commit

Branches:

- [x] Launch coder agent + Commit plan file to the plans sidecar (approve+commit)
- [ ] Reject (reject)
- [ ] Send Feedback (feedback)

Option results:

[
  {
    "id": "approve",
    "result": {
      "action": "approve",
      "commit_plan": true,
      "decided_by": "reviewer",
      "decided_via": "tui",
      "decisions": {
        "glossary_capture_alias": true
      },
      "plan_archive_owner": "host",
      "plan_archive_protocol": "host_v2",
      "plan_archive_ref": "plan:202611/dot_to_star_work_log_alias.md",
      "plan_archive_state": "archived",
      "run_coder": true,
      "saved_plan_path": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/plans/202611/dot_to_star_work_log_alias.md"
    }
  },
  {
    "id": "commit",
    "result": {
      "action": "approve",
      "commit_plan": true,
      "decisions": {
        "glossary_capture_alias": true
      },
      "run_coder": false
    }
  }
]

Output tail:

```text
$ commands/approve
{"action": "approve", "commit_plan": false, "decisions": {"glossary_capture_alias": true}, "run_coder": true}
$ commands/commit
{"action": "approve", "commit_plan": true, "decisions": {"glossary_capture_alias": true}, "run_coder": false}
```


````

## Continuation Block `block:v1:58a36a991391e58b86f2e22a2a15f5b8`

- **Node:** `agent-delta:20261130120624:93ec38fc7260a14c`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261130120624:93ec38fc7260a14c.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-75b84f8b2431ff35.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%model:@medium
#gh:gh_bobs-org__bob-cli @plan:202611/dot_to_star_work_log_alias.md

The above plan has been reviewed and approved. Implement it now.

% macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- glossary_capture_alias = yes 🧠. Memory edits are authorized for glossary:capture-alias only. Context: "Update the glossary `capture-alias` strand to list the new `- .` → `- *` Work Log star alias?".
No other memory note may be edited.
Implement only the branches selected above.
% macros_enabled:true

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=2;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-75b84f8b2431ff35.json;covered=agent-delta%3A20261130120624%3A93ec38fc7260a14c-->
I’ll open the plans sidecar through the SASE repo workflow, read the approved plan, then implement only the selected branch and the authorized glossary edit.

The plan selects the `glossary:capture-alias` update and no other memory change. It also calls for coordinated bob-cli code, tests, generated docs, and Bob Mac Capture documentation. I’m checking the docs conventions and linked repo instructions before editing those areas.

The implementation is in place across the rewrite path, alias id, unit/CLI coverage, glossary, and both documentation sets. The star conversion is parser-gated and remains untipped, preserving the fast `..` literal escape. I’m reviewing the diffs before regenerating docs and running the plan’s checks.

Bob Mac Capture’s docs lint now passes after trimming the page under its 6,000-word cap. Its generated-drift check is still finishing; I’ll collect that result before moving on.

The first `docs-gen` pass has compiled and completed its CLI reference test; it is now regenerating the docs. The Mac Capture check’s remaining failure came from the default cached bob-cli checkout’s pre-existing `docs/develop/decisions.md` drift. I’ll rerun that check against this workspace’s bob-cli source after generation.

The workspace docs check found one strict-build issue in my new Work Log paragraph: `Sigil alias` is a bold inline label, not a heading, so it has no link anchor. I changed that to a plain cross-reference. Lint and generated drift already passed; I’m rerunning the strict build now.

`docs-gen` also refreshed an unrelated decisions page, exposing a stale path to the mounted Mac agenda. I’m dropping that unrelated generated refresh to keep this change focused on the approved alias, then I’ll rerun the root and linked docs gates sequentially.

The Mac Capture docs lint passes against the workspace source. The combined docs gate is blocked at generated drift because I reverted the unrelated decisions-page refresh; regenerating it exposes a separate published-path link issue from an existing decision record. I’m preserving the reviewer’s memory boundary and moving on to the code tests.

The focused Rust test target is still compiling; no failures from this change have appeared so far. The build has emitted one pre-existing duplicate-test attribute warning in `capture_project_note.rs`.

The focused test binary is still compiling the crate with test instrumentation and using CPU; it hasn’t reached the test runner yet. I’m letting that compile finish rather than interrupting it.

The test build has also reported an existing no-op `.clone()` warning in `records/render.rs`; it remains in the compile stage. The implementation files themselves have no reported compile errors.

The targeted unit suite passed all 958 capture-language tests, and the new CLI JSON test passed. `just lint` is still running its workspace clippy pass; only existing warnings in unrelated files have surfaced.

The linked docs gate confirms the Mac docs themselves pass lint, generated drift, and the strict site build. It stops only at the existing generated decision reference `docs/idle-agenda.md`, which resolves to a nonexistent root URL. I’m also checking the exact lint findings before recording the unrelated verification failures.

The alias behavior and targeted tests are in place. I’m resolving the remaining lint output and checking the final validation state before I hand the changes to the SASE finalizer.

The focused capture suite and CLI smoke pass. I confirmed `just lint` is blocked by two unrelated existing `collapsible_if` diagnostics, and docs checks reach a separate broken generated URL. I’ve recorded those as follow-up CI tasks; I’m staging the plan’s full `just test` run now.

The full test command is staged as a SASE monitor, which will run after this turn’s finalizer commits the two repositories. I’m submitting the commit declaration for the approved implementation and the linked Mac documentation.

Implemented the Work Log star alias. Typing `.` at a first-level Work Log bullet start under a closing log now rewrites it to `*` after draft-parser validation. Added rewrite, alias-tip, and CLI coverage; updated the capture docs, Bob Mac Capture docs, and only the authorized `glossary:capture-alias` memory strand.

`just fmt`, the 958-test capture-language suite, the targeted CLI test, and manual smoke checks passed. The plan’s full `just test` run is staged as monitor `wrtrwv`; its follow-up will report the result.

Two unrelated gates remain red: `just lint` reports `collapsible_if` at `src/native/env.rs:496` and `src/native/ob.rs:572`; `just docs-check` rejects a generated link to the missing `/idle-agenda/` page. I recorded them as ready follow-up tasks `bob-cli-sb` and `bob-cli-sc`.

The SASE finalizer accepted commits for `bob-cli` and the Bob Mac Capture documentation repo.
<!--sase:budget-span:close:2-->

## Continuation Block `block:v1:f4b3d7f1c5cfd4059e77d27ad09e281f`

- **Node:** `monitor-result:wrtrwvn4sfek:e493900e41f9e8c0`
- **Kind:** `monitor_result`
- **Parents:** `agent-delta:20261130120624:93ec38fc7260a14c`
- **Content:** `local:continuation/records/monitor_result/result:wrtrwvn4sfek:e493900e41f9e8c0.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_start-633b01d7c8a7cf9e.json`
- **Intent:** `local:continuation/intents/intent:wrtrwvn4sfek:2c309cb245fc250a.json`

### Monitor Result

- **Monitor ID:** `wrtrwvn4sfek`
- **Outcome:** `completed`
- **Exit code:** `0`
- **Cwd:** `/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12`
- **Started:** `2026-11-30T17:54:06.740412+00:00`
- **Finished:** `2026-11-30T18:08:54.695092Z`
- **Elapsed:** `12m 28s`

**Command:**

```text
just test
```


#### Output Evidence

- **Policy:** `auto`
- **Context:** `facts_only`
- **Retrieval:** `sase monitor show wrtrwvn4sfek --all-lines`
- **Evidence refs:** `file:monitor-diagnostic-manifest:wrtrwvn4sfek`, `file:monitor-retained-log:wrtrwvn4sfek`
- **Log locators:** `diagnostics/retained_logs`

_Raw output omitted by the selected monitor evidence policy._

## Continuation Block `block:v1:1ba20d7ed6c071f28cd3c1f7a357fb1f`

- **Node:** `agent-delta:20261130130923:0bda1cf832c3d478`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261130130923:0bda1cf832c3d478.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:gp--code
%model:gpt-6-luna@xhigh

% macros_enabled:false
# Monitored command finished

**Command:**

```text
just test
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12
```

| | |
| --- | --- |
| **Outcome** | COMPLETED — exit 0 |
| **Started** | 2026-11-30T17:54:06.740412+00:00 |
| **Finished** | 2026-11-30T18:08:54.695092Z |
| **Elapsed** | 12m 28s of a 45m 0s budget |
| **Output** | 1,219 KiB · evidence refs: `file:monitor-diagnostic-manifest:wrtrwvn4sfek`, `file:monitor-retained-log:wrtrwvn4sfek` · raw output omitted: `facts_only` · full log: `sase monitor show wrtrwvn4sfek --all-lines` |
| **Tool run** | sase tool show 1ab9e996c19f3d36a95c46a91a956290 |

**Why this was monitored:** Run the approved plan’s full test suite before final completion

## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-633b01d7c8a7cf9e.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "just test",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12",
    "member_agent_name": "gp--mon",
    "monitor_id": "wrtrwvn4sfek",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261130120624:93ec38fc7260a14c"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:1003d39535bfccbaf81a4022c26e45b768b12cda30d7705ad936c897a343a0d0",
    "starter_agent": "gp--code",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202611/30/20261130120624"
  },
  "recorded_at_epoch": 1796061386.209401,
  "schema_version": 1
}
```


## Your next action

Review the just test result. Fix any failures caused by the Work Log star alias, rerun the relevant checks, and preserve the authorization that only glossary:capture-alias may be edited. The finalizer will commit bob-cli and bob-mac-capture changes. Report the test result and the already recorded unrelated lint and docs URL blockers.
% macros_enabled:true

### Assistant

I’ll inspect the completed `just test` log for failures, then check whether any point to the star alias. If the suite passed, I’ll report that with the previously recorded lint and docs blockers; I’ll preserve the glossary-only memory authorization.

The recorded ToolRun says `just test` succeeded with exit code 0. I’m checking the retained output for its test summaries and failures before closing this out; there’s no failing result to fix so far.

`just test` completed successfully with exit code 0. The retained run reports no failures, so no alias fix or additional rerun was needed.

The separate `just lint` and docs URL blockers remain as previously recorded: `collapsible_if` findings at `src/native/env.rs:496` and `src/native/ob.rs:572`, and a generated link to the missing `/idle-agenda/` page. Follow-up tasks `bob-cli-sb` and `bob-cli-sc` track them.

I made no further memory edits; the authorization remains limited to `glossary:capture-alias`. The workspace is clean, and this turn required no finalizer submission.

---

%macros_enabled:true
# New Query

 Can you now help me make it so it is valid to use the
`* <work log entry goes here>` syntax on the same line as the `x` / `x=` if there is
only one work log entry spec (the one we are adding using `*`)? We already support doing
this for a single targeted work log entry (e.g. `x 2 athena agent`).

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm reading the Work Log grammar and the inline-entry path for `x 2 text`, to see how `x * text` should fit next to it.

Found it: the inline-entry lexer currently rejects a leading `*` as a "stray marker". I'm checking that error and the execution path to see what the star expansion needs.

Execution already expands star entries (`all: true`), so the inline form mostly needs lexer and editor changes. I'm now reading the editor parser and the `.` → `*` rewrite from the last change.

I'm checking how `x *` alone parses today, since a trailing bare `*` can also open the Blocks picker.

I'm reading how the editor and execution paths consume the inline entry (`editor_pomodoro.rs`, `item.rs`), so the plan names exact touch points.

The design is taking shape. Next I'm checking how `capture-rewrite` treats `x .` today, and the dangling-entry messages.

Quick status: I'm checking whether grammar revisions get bumped when a previously rejected form becomes valid, then I'll read the chain and `x=` paths.

I've confirmed Mac Capture shows a misleading "Type a task number after *" row for a dangling star head. Now checking whether Mac Capture's key-hold logic could misfire on `x .`.

Mac Capture only holds keys for a `.` glued inside an `x=` token, so `x .` wouldn't trigger a hold. Checking that the fast `..` escape covers any `.` alias.

Mac Capture needs no Swift change for the `.` alias. Back in bob-cli: reading the execution-side close path and the shared error builders.

I'm checking how human and JSON output render star entries, so the inline star reuses them.

I need to know whether `bob capture` (execution) also claims the lone trailing `*` as a Blocks partial. Checking for a dry-run path.

The design is settled. Before writing the plan I'm checking which glossary strands (capture-alias, Work Log) would become stale.

Next, the decision records that govern `*` in capture and Mac Capture's thin-client rule, so the plan cites them correctly.

I'll use the memory-write skill to route the possible `glossary:capture-alias` update before putting it in the plan.

The previous approved plan is the best template for decision syntax. Reading it through the artifact tool.

The previous plan gives me the structure. Checking whether Mac Capture's docs describe the inline-entry form anywhere that would need a `x * text` mention.

Mac's `capture-panel.md` describes the inline entry in one sentence, so that gets a small docs touch. Last code check: the `x=` editor path.

I have the code picture. Reading the current Sigil-alias docs around the Work Log star rule so the plan's doc edits are exact.

I have what I need. Writing the tale plan now.

Fixing the decision shapes: making `inline_dot_alias` a toggle, shortening a `why`, and listing the memory selector.

Validation passes with 0 warnings. Submitting the plan.

I've written the plan for `x * <text>` (single agent, medium size) and submitted it. It passed validation with no warnings and now waits for your approval at the plan gate. No source files have changed yet.

**What it adds**

- `x * <text>` behaves exactly like `x` with one `- * <text>` bullet. With no other entry, the star logs to every task the close works. That covers plain `x`, sized `2x`, number lists like `x2,3`, wildcards like `x! * wrapped up`, `x=` recordings (`x=build * paired with Ana`), and same-line chains (`x * fixed CI =`).
- A lone `x *` becomes "incomplete" instead of an error. `bob capture` then says ``"`x *` is incomplete: type the Work Log text after `*`"``.
- `x* foo` keeps its current meaning: park every task and log `foo` to the first one.
- A star entry on the `x` line plus any child bullet still fails, and the error now suggests `- * <text>`.

**Two current problems the plan fixes**

- `x * foo` is rejected today with "drop the stray `*`".
- `x *` opens the Blocks picker in Mac Capture, and `bob capture` rejects it as a half-typed Blocks marker. After the change, a `*` directly after the close is always the Work Log star. `X *` and `Buy milk *` still open Blocks.

**Also in the plan**

- Error messages after the star expands say "the `*` Work Log entry" instead of "bullet".
- The grammar revision goes to 40, following the precedent for admitting a previously refused form.
- Updates to `docs/capture.md`, the CLI help, and the generated reference pages, plus tests at the lexer, editor, execution, and CLI levels.

**Your decisions at approval**

- **`.` → `*` on the `x` line** (default yes): typing `x .` would give `x *`, using the same check the `- .` alias uses. Mac Capture needs only doc changes for this. It won't hold back keys, so a fast `..` still types one literal dot.
- **Mac Capture's pending row** (default: file a follow-up task): a dangling `*` in Mac Capture shows "Type a task number after *", which is wrong. `- *` already shows this today, and `x *` will too. The other option fixes it in Swift as part of this plan, which then has to pass the macOS CI run.
- **Glossary note on capture aliases** (default yes, only if the `.` alias is on): it says aliases fire only when starting a star *bullet*, which would no longer be true.

**Left out:** an inline star alongside other entries, detail lines under an inline entry, `;` → `*`, and a "Next time" tip for the star.
