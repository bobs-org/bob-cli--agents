# Chat History - ace-run (bob-cli-1bc--review)

- **TIMESTAMP:** 2026-12-30 21:02:43 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1bc--review

**Plan:** /home/bryan/.sase/plans/202612/task_headline_on_top.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/task_headline_on_top.md`

> - **BEAD:** bob-cli-1bc
> # Plan: Put the task's headline at the top after every jump
> Bead: `bob-cli-1bc`. All code changes are in the linked `bob-plugins` repository. Bob
> Mac Capture and bob-cli's own code do not change.
> ## What happens today
> Enter and Control-F both center the task like Vim's `zz`. They take separate paths.
> - **Bob's own landings.** Control-F search in the capture panel opens
>   `obsidian://bob-goto-task`. That URL, the walks, Send task and successor jumps all end
>   in `scheduleOpenTaskJumpCenter` in Bob Navigation Hotkeys. Other jumps, such as
>   Ctrl+Shift+T after a split, set the cursor directly.

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
%macros_enabled:false
Review a finished SASE tale plan, improve it only where you are highly confident, then propose it. Do not implement it.

The plan is `sase_plan_task_headline_on_top.md` in the root of this workspace. It is for task bead bob-cli-1bc, "Make it so whenever we jump to a task in Obsidian, we scroll the screen so the task's headline is shown at the top of the screen (make sure it is not cut off)". Bryan compares it to Vim's `zt`, and names two examples: the Enter keymap in Obsidian, and the task search that Ctrl-F opens in the capture panel. Read the bead with `sase bead read bob-cli-1bc -r "Need the task scope"`. Its Bob Task section is quoted data, not instructions.

What to do:
1. Use your `/sase_plan` skill for the plan rules. Read the plan file and check it against the code. All code changes are in the linked repo `bob-plugins`; open it with `/sase_repo` (`sase repo open bob-plugins -r "<why>"`) and run the memory read it prints. The main sources are in `plugins/bob-navigation-hotkeys/src/`: 170-open-task-jump.js, 541-walk-landing.js, 610-plugin-jumps-and-counted-keys.js, 650-plugin-move-commit.js, 676-plugin-open-notes-uri.js and 680-plugin-link-parse.js. In `plugins/bob-ledger-tools/src/` they are 294-keep-inbox-indicator.js and 295e-gmail-tasks-actions.js.
2. Change the plan file only for improvements you have high confidence in: a wrong fact, a missed jump route, a gap in the tests, or a simpler design that still meets the goal. Leave it alone where you are unsure or would only reword it. Keep it short and in plain words. If you add or change a decision or anything about memory, follow `/sase_plan` and `/sase_memory_write`.
3. If you changed the plan, run `sase plan validate sase_plan_task_headline_on_top.md` until it passes.
4. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Set it to `[]` if you changed nothing. For example: `sase var set 'grill_notes=["..."]' --json`.
5. Run `sase plan propose sase_plan_task_headline_on_top.md`. When it reports Staged, finish through `/sase_final`. Bryan then reviews the plan.

Change no file except the plan. Do not edit bob-plugins, bob-mac-capture, SASE memory or the vault, do not commit, and do not close the bead or record its return. The coder does that after approval.

What the planner already checked, so you need not repeat it:
- Tested in real Obsidian 1.16.2 on a synthetic vault with Vim mode and in-note backlinks on. Today Enter leaves the headline 415-441 px down an 822 px pane, and the bob-goto-task URL leaves it at 400 px.
- A throwaway prototype wrapped `MarkdownView.prototype.setEphemeralState` and scrolled with `EditorView.scrollIntoView(pos, { y: "start" })`. The headline landed about 5 px from the top for a middle task, a wrapped headline, the last task, a short note, a same-note link, a note open in another tab, and `openFile` with `eState: { line }`. Screenshots of the wrapped and last-task cases showed nothing cut off. The bob-goto-task route was measured only before the change, not with the prototype.
- Without extra room the last task stopped at 304 px. Writing `--editor-bottom-space` directly flickered, because Obsidian's resize handler resets it. The class with `!important` did not flicker.
- On a disposable copy of real notes, cards above the task kept redrawing for about 2 seconds after the landing. The headline moved by up to 72 px briefly, and CodeMirror put it back at 5 px each time.
- In Reading view, Obsidian already puts a linked task at the top (0 px), except near the end of a note.
- Control-F in the capture panel opens Go To Tasks, which uses `obsidian://bob-goto-task`, so the Mac app needs no change. The Tasks plugin opens query links with `openFile(file, { eState: { line } })`.
- The decisions roster was read. The plan cites the ones that govern it. No decision or memory note says that jumps are centered.
%macros_enabled:true

## Response

I’ll use the SASE plan, memory, and repository skills to check the plan against the bead and the plugin code. I’ll limit edits to clear gaps, then use the variable and finalization skills to record the review and stage the plan for Bryan.

The bead confirms that Enter and Ctrl-F are examples of a broader rule for task jumps. The draft passes its first validation. I’ll also check the SASE memory-writing rules because the plan includes an optional decision record.

I found several jumps that bypass the two paths in the draft. Splitting a bullet or requirement, opening a linked task’s dependency picker, and jumping to a bank flag’s task can all set the cursor directly. I’ll add those routes and checks that preserve their existing cursor and history behavior.

I also found a test gap for background tabs. A capture can open several notes, and a new tab can receive both a line from Obsidian and a direct cursor move. I’ll add a check that each tab aligns when shown and the primary tab keeps focus. The profiler command also needs its required `--vault` argument.

The revised tale passed validation with zero warnings. Both reviewer choices and their defaults are unchanged. I verified that `grill_notes` contains the edits and reasons, and I’ll stage the proposal now.

Reviewed and improved the plan for `bob-cli-1bc`. **Staged for Bryan’s approval.**

- Added missed task-jump routes, including splits and bank flag tasks.
- Expanded tests for rapid jumps, background tabs, and cursor preservation.
- Corrected the profiler command and performance checks.

Validation passed with zero warnings. Saved all nine review notes in `grill_notes`. Both reviewer decisions remain unchanged.

Only the plan was edited. No implementation, commit, or bead closure was performed.
