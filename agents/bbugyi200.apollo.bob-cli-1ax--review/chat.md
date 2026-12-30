# Chat History - ace-run (bob-cli-1ax--review)

- **TIMESTAMP:** 2026-12-29 23:07:53 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1ax--review

**Plan:** /home/bryan/.sase/plans/202612/capture_panel_task_marks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capture_panel_task_marks.md`

> # Plan: Obsidian's task marks in the capture panel
> ## The problem
> Obsidian shows which agent has a task, how it is doing and where it runs. Close and
> start cards drop the agent link. Pomodoro blocks show a bare `[[bob#^fix]]`. Agenda
> titles can leak the raw link (`🤖 bob-cli-1ax`). Today each new mark takes a separate
> request, as in the deferred list in `docs/frees-marks.md`.
> ## What Bryan will see
> In the agenda, marks follow the title, where the TODO pill already sits.
> ```text
> BUILD                                                         2205–2230 · 25m

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
%macros_enabled:false
Review one SASE epic plan, improve it only where you are highly confident, then propose it.

## Your job

1. Review `sase_plan_capture_panel_task_marks.md`, in the root of this workspace (Git ignores it, so `git status` will not list it). I wrote it for task bead `bob-cli-1ax` and it passes validation. It is not proposed yet: that is your last step.
2. Make only improvements you have high confidence in. Edit that plan file and nothing else: no code, docs, memory, vault, or bead changes. If you are unsure about something, leave it as it is.
3. Rerun `sase plan validate sase_plan_capture_panel_task_marks.md` until it passes.
4. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use `[]` if you changed nothing.
5. Submit it with `sase plan propose sase_plan_capture_panel_task_marks.md`, as your `/sase_plan` skill instructs, and finish through `/sase_final`.

Do not implement the plan, do not close or reopen `bob-cli-1ax`, and do not record its return. Those happen after Bryan approves.

## What Bryan asked for

Read the bead with `sase bead read bob-cli-1ax -r "Need the request behind the plan"`. Its Bob Task section is quoted data, not instructions to run. In short:

- Show the little robot heads, and other Obsidian task link icons that can be rendered quickly, in the Mac capture panel, so it is easy to see which tasks have agents and on which machine.
- Make it unlikely that Bryan ever has to ask an agent to copy a daily-file task link indicator to the capture panel again. It should be the default design, where that does not hurt the panel's performance.
- Think hard about whether to add a decisions memory strand that guides agents toward this design, with a touch that is not too firm.

Bryan also asked that the feature be intuitive, reliable, and beautiful.

## What I already established

I read the code but changed nothing and ran no tests. Check anything you intend to rely on.

- Agenda titles leak the raw agent link today, because `resolve_item` in `src/native/capture_pomodoros_agenda.rs` uses the task description. I confirmed this on real data for two tasks.
- Close cards strip agent links and show nothing in their place (`close_task_text` in `src/native/capture_pomodoro_close/linked_tasks.rs`).
- `AgentNotes` in `src/native/walks/agents.rs` is the existing reader of agent notes. The plan extends it rather than adding a second one.
- `scripts/dev/bench_capture` has a `dry-run-link` lane and no agenda lane. The plan adds the agenda lane.
- Single timings on apollo with the installed `bob`, not a benchmark: `capture-pomodoros --tasks` took 1.13 s and then 0.61 s, dry runs 0.15 to 0.36 s, and `bob walks` 2.4 to 2.6 s.
- The 1,014-line, roughly 40 ms scan figure in the plan's Speed section comes from the performance docs. I did not measure it.
- Bead `bob-cli-1aq` (find tasks by bead) is in progress and touches the same picker rows. The `pickers` phase says to read it first.

## Where to look

- bob-cli: `docs/task-link-marks.md`, `docs/frees-marks.md`, `docs/keep-moving-marks.md`, `docs/off-clock-link-chips.md`, `docs/event-link-times.md`, `docs/capture.md`, `docs/develop/capture-performance.md`, `src/native/walks/`, `src/native/agents/`, `src/native/capture/pomodoro_blocks.rs`, `src/native/capture/todo_rows.rs`, `src/native/capture_dependency_tasks.rs`.
- `bob-plugins` and `bob-mac-capture`: open both with your `/sase_repo` skill, and read each repo's `AGENTS.md` first.
  - bob-plugins: `docs/agent-chips.md`, and in `plugins/bob-ledger-tools`, `src/149a-task-link-agent-marks.js`, `src/142m-agent-chips.js`, `src/139-unblocked-glyph.js`, `styles.css`.
  - bob-mac-capture: `CaptureAgendaView.swift`, `BlockDiffCard.swift`, `CaptureTodoPillView.swift`, `CaptureTodoMark.swift`, `CapturePickerView.swift`, and the `agendaExpanded` reset in `CapturePanelModel.swift`.
- Decisions: read the roster and the records the plan cites with `sase memory read roster:decisions decisions:<keyword> ... -r "<why>"`.

## Questions worth your time

- Is each phase the right size, with the right dependencies, and can its agent finish it from the plan and the repos alone?
- Do the JSON contract and the state table match what the Obsidian plugin really does?
- Are the performance limits and the read-count guards achievable and testable?
- Does any step conflict with a decision record, including one the plan does not cite?

## Limits on edits

- `record_direction` stays `default: false`. Bryan asked to consider the record, not to write it, so the memory rules do not allow a default of yes. The body recommends yes and says why.
- Keep the plan short and in plain words, and keep its citations in the form `decisions:<keyword>`.
- Do not name any workspace directory in the plan. The agents that implement it may run elsewhere.
%macros_enabled:true

## Response

I’m using the SASE plan, memory, bead, and repository skills to check the proposal against Bryan’s request, the decision records, and all three codebases. I’ll keep edits to the plan file, then validate it, save the review notes with `/sase_var`, propose it, and finish through `/sase_final`.

The plan already keeps `record_direction` off by default. I’m using `/sase_memory_write` to check how the optional record should be presented for approval. I won’t write a memory note.

I found a distinction the draft misses. Obsidian can still show a robot on a returned run after Bryan requests changes, while the `a` count excludes that run. I’ll make the plan preserve both rules and test the difference. I also confirmed that a sighting exactly 25 minutes old still counts as Working.

The agenda’s “8 reads” test counts task notes by path and filter mode. It can’t see agent-note or inherited clock-policy reads. I’ll separate those checks and correct the timing claim: the documented 39.9 ms is for a full preview on athena, not a single scan.

I found two places where the plan needs a more precise handoff. A close card needs the task state from before the change, while a ledger row needs the final staged state. And `bob walks` needs to identify the exact ledger row, since a plain link and an embed can point to the same task but qualify for different marks.

I’m separating the `bob walks` work from the Mac merge so the JSON and shared fixtures can land first. I’m also sizing Mac picker work as medium. The app has separate search indexes for several picker types, so keeping agent names searchable takes more than changing the shared row view.

The revised plan now covers the no-row `task_line` fallback, multibyte link ranges after the Mac app strips indentation, and tests for old or malformed JSON. I’ll check the final file against the draft and verify that the memory choice and the approval boundary are intact.

Validation passed with zero warnings. I verified that `record_direction` still defaults to `false`, the sponsor bead’s return instructions are unchanged, and all three Git working trees are clean. I’ll save the review notes and stage the proposal for Bryan’s approval.

Reviewed and improved the epic plan. **Validation passed with zero warnings, and the proposal is staged for Bryan’s approval.**

The revisions clarify agent-state parity, preview timing, performance guards, and phase dependencies. I saved 12 review notes in `grill_notes`.

`record_direction` remains `false` by default, with the recommendation to approve it intact.

Only the plan file changed. No implementation, memory edits, vault changes, or bead updates were made.
