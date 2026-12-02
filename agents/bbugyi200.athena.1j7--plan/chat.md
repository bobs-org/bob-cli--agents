# Chat History - ace-run (1j7--plan)

- **TIMESTAMP:** 2026-12-02 14:14:33 EST
- **MODEL:** claude/opus
- **AGENT:** 1j7--plan

**Plan:** /home/bryan/.sase/plans/202612/capture_preview_stack_overlap.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capture_preview_stack_overlap.md`

> # Plan: Restack the capture preview card after the last-good hold
> ## Problem
> Since bob-mac-capture `eb6d9ef4` ("feat(capture): hold the last-good preview card across
> keystrokes", epic `bob-cli-t1`, phase `bob-cli-t1.10` / mac-hold), any capture preview
> made of more than one part draws every part on top of the others. Bryan's screenshot
> shows the `x` close preview: the "Close BUILD" card (picker rows, the `x*` hint line,
> "Next: BUILD new · carries 2 links") is painted over the Pomodoro blocks ("Completed ·
> line 60", "Queued · line 63" and their `+` diff rows). All the text is correct; only the
> layout is wrong.
> ## Root cause (confirmed)

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli It looks like the bob-cli-t1 epic bead has caused some preview rendering bug
with the capture panel? See the ~/tmp/screenshots/20261202_140709.png screenshot for
context. Can you help me confirm/deny my suspicion, diagnose the true root cause, and
fix the issue?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm tracing the suspect commit — `eb6d9ef4 feat(capture): hold the last-good preview card across keystrokes` (t1.10) in bob-mac-capture, which matches the "what's new" line in your screenshot.

Confirmed the culprit commit; now checking existing hosted view tests so the fix can carry a layout regression test.

Diagnosis is complete. Now loading the planning skill and the decisions roster the plan must cite.

Diagnosis is done. Writing the plan now: a small tale scoped to `PreviewPane` in bob-mac-capture, plus a layout regression test.

Validation passes. Proposing the plan.

Your suspicion is right about where it came from, but the bug isn't in bob-cli itself. It's in the Mac view code from one of the epic's phases, `bob-cli-t1.10` (bob-mac-capture commit `eb6d9ef4`, "hold the last-good preview card across keystrokes"). That's the bob-mac-capture "what's new" commit at the bottom of your screenshot. I haven't changed any code yet; the fix plan is waiting for your approval.

**Root cause.** The preview pane builds its content from many separate sibling pieces: item cards, dividers, budget meter, task blocks and Pomodoro blocks. It used to stack them in a vertical container. To add the dim-and-spinner effect for a held card, t1.10 wrapped them in a SwiftUI `ZStack`, which layers its children on top of each other instead of stacking them. So every piece of a multi-part preview is painted in the same spot.

- In your screenshot, the "Close BUILD" card is drawn on top of the "Completed · line 60" and "Queued · line 63" Pomodoro blocks. All the text is correct; only the layout is wrong.
- It's not a timing problem. It happens on every multi-part preview, settled ones included, not just while a card is updating.
- The phase's tests missed it because they only check model state. The one test that renders the pane uses a close fixture that has no Pomodoro blocks.
- I checked the epic's bob-cli commits: none of them change the close-preview or Pomodoro-block JSON.

**The plan** (small, single-agent, only in bob-mac-capture):
1. **Fix:** replace that `ZStack` with a vertical stack using the pane's old spacing, and add the updating spinner as an overlay in the top-right corner. Dimming and the spinner behave exactly as you chose for the epic; the hold logic and the guards against submitting a stale preview are untouched.
2. **Regression test:** renders the pane with the close fixture that has Pomodoro blocks (the same shape as your screenshot) three ways: no blocks, two blocks, and four blocks. If the pieces stack, adding blocks grows the height by the same amount each time. If they overlap, it doesn't, so the test fails whichever piece is taller. It runs for both a settled card and a held one.
3. **Verification:** the repo's normal checks, a compile on the Mac, then watching the macOS CI run to green. The agent also leaves a note on the epic so its Mac acceptance phase (`bob-cli-t1.14`) re-tests a close preview with blocks.

Once it lands and you reinstall, typing `x` with a Pomodoro running should show the close card with the blocks underneath it.
