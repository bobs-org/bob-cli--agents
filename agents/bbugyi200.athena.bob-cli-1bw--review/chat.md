# Chat History - ace-run (bob-cli-1bw--review)

- **TIMESTAMP:** 2027-01-01 17:37:59 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1bw--review

**Plan:** /home/bryan/.sase/plans/202701/capture_snippet_tab_keys.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202701/capture_snippet_tab_keys.md`

> - **BEAD:** bob-cli-1bw
> # Make Tab and Shift-Tab leave snippets alone once you have moved on
> Task bead: `bob-cli-1bw`. All code changes are in the linked repo `bob-mac-capture`.
> ## Is the suspicion right?
> **Yes. Tab jumping instead of indenting is a bug.** The panel can keep a snippet live
> after you have moved to another row. When Tab reaches the snippet handler, it follows
> the old field even from that new row.
> The planner replayed keystrokes through the panel's real session, Ctrl-J and
> bullet-indent code in a scratch build. The bullets sit below a parent line. Where
> another row follows, it reads `- next`. End means moving to the end of the current line.

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:bob-cli-1bw
%macros_enabled:false
You are the plan reviewer for task bead bob-cli-1bw. Review the finished plan, improve it only where you are highly confident, then propose it. You are the last step before the human approval gate, so do not hand off again and do not implement anything.

The plan is the file sase_plan_capture_snippet_tab_keys.md in the root of this workspace. It is a validated tale. Read the bead first: sase bead read bob-cli-1bw -r "Review the plan for this bead".

What Bryan asked for:
- Confirm or deny the suspicion that Tab and Shift-Tab for Snipstop snippets in Bob Mac Capture's capture panel are buggy, especially that Tab sometimes jumps elsewhere when it should indent the line. Find the true root causes and fix them, so the keys work as well as in sase's prompt composer.
- The planner must not propose the plan. You review it, make only improvements you have high confidence in, record them in an output variable, and then propose it.

Code to check the plan against. Use the sase_repo skill to open each repo and follow its rules:
- bob-mac-capture (linked repo, where every change lands): Sources/CaptureCore/CaptureSnippetSession.swift; Sources/BobMacCapture/CapturePanelController.swift (applySnippetExpansion, applySnippetAdvance, applySnippetRetreat, applyTabEditorAssist, routeKeyDown, CaptureBulletNewlineEditResolver, bulletIndentationEdit); Sources/BobMacCapture/CapturePanelModel.swift (finishProgrammaticSnippetEdit, advanceSnippetSession, retreatSnippetSession, reconcileSnippetSession, editorTextDidChange, setPlainDraft and its callers); Tests/BobMacCaptureTests/CaptureSnippetSessionIntegrationTests.swift; Tests/CaptureCoreTests/CaptureSnippetGoldenVectorsTests.swift.
- sase (external repo, the reference behavior): src/sase/ace/tui/widgets/_snippets.py, the tab branch of _prompt_text_area_key_handling.py, _enter_normal_mode in _prompt_text_area_actions.py, and the two fallback tests in tests/ace/tui/widgets/test_prompt_bullet_insert_editing.py.

What is proven and what is not:
- Root causes 1 to 4 were replayed in a scratch Swift harness that compiles the panel's real session, Ctrl-J, and bullet-indent code. If it still exists, it is in /home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws11-270101_171642/snip-harness (fix.swift holds the proposed logic, main.swift the scenarios).
- Root causes 5 to 7 come from reading the code only. Check them.
- Nothing was compiled against AppKit. Linux cannot build those targets.

Places most worth a second look:
- Whether calling the settle and leave step at the top of routeKeyDown can end a snippet wrongly, for example during type-ahead replay or while a programmatic draft has not reached the text view.
- Which setPlainDraft callers should keep the session.
- Whether skipping stops that would not move the caret breaks any existing test beyond the one the plan names.
- Whether the first_field decision is a real reviewer choice. An earlier approved plan chose to consume the key, and the docs say so today.

Steps:
1. Review the plan. Edit the file in place only for changes you have high confidence in. Keep its plain style, keep it self-contained, and do not mention any workspace directory in it. Do not change any other file.
2. Run sase plan validate sase_plan_capture_snippet_tab_keys.md until it passes.
3. Use the sase_var skill to set grill_notes to a JSON list of one-line strings, each saying what you changed and why. Use [] if you changed nothing. Example: sase var set grill_notes --json --value '["Changed X because Y"]'
4. Run sase plan propose sase_plan_capture_snippet_tab_keys.md in the foreground and confirm it reports Staged.
5. Finish through the sase_final skill. Do not close the bead and do not record a bead return; the coder does both after approval.
%macros_enabled:true

## Response

I’ll use the SASE memory and repo skills to read the bead and check the plan against both editors. Then I’ll use the plan, variable, and finalization skills to validate it, record any edits, and stage it for human review.

SASE’s tests confirm both fallbacks. Tab at the last stop indents, and Shift-Tab at the first stop outdents while keeping later fields reachable. The Mac panel documents a different first-field behavior, so I’ll keep that choice at the approval gate. I also found that the proposed key hook runs before the panel decides whether to queue a keystroke.

I found two places where the plan could lose a field. A fast Tab can see newer text than SwiftUI has stored, and a completion can create the opposite mismatch. I’ll add tests for both directions and specify which edits preserve a snippet. I’ll also add the missing step from the scratch harness that keeps repeated characters from producing an invalid edit range.

I’ll also check the SASE monitor skill so the plan tells the coder how to run both macOS checks across the commit. I won’t start a monitor or run a build during this review.

The nested test has a subtle case. Parent and child both select `child`, so Shift-Tab can leave the selection unchanged even when the logic is correct. I’ll keep its undo assertions and require a separate check for a real backward move. I found no other existing test that expects an extra Tab for an identical selection.

The revised tale passes validation with zero warnings. I’ll save the review notes in `grill_notes`, then run the proposal command in the foreground and check that SASE reports `Staged`.

Reviewed and improved the plan for `bob-cli-1bw`. **Validation passed with zero warnings, and SASE confirmed the proposal is Staged.**

The review tightened handling of buffered keystrokes, stale editor text, completion edits, and repeated-character offsets. All eight review notes are recorded in `grill_notes`.

One approval choice remains. Shift-Tab at the first field defaults to outdenting while preserving the snippet, matching SASE.

No implementation changes were made. AppKit verification remains pending, and the bead stays open for the coder.
