# Chat History - ace-run (1j8--plan)

- **TIMESTAMP:** 2026-12-02 15:34:43 EST
- **MODEL:** claude/opus
- **AGENT:** 1j8--plan

**Plan:** /home/bryan/.sase/plans/202612/command_mode_status_chip_regression.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/command_mode_status_chip_regression.md`

> # Restore the Command Mode status-bar chip broken by s9.14.1.5
> ## Verdict
> Bryan's suspicion is **confirmed**. One s9 change made a visible UX regression in
> Command Mode and command chips, although s9 was meant to change only performance.
> - Culprit: bob-plugins commit `85c49bff` ("feat(bob-command-mode): poll the status chip
>   only while a run is live"), phase `bob-cli-s9.14.1.5` (under `bob-cli-s9.14`, "Plugin
>   startup and background work").
> - It is the only s9 commit that touched `plugins/bob-command-mode`.
> - The bob-chips s9 commits (`dd116906`, `78dcf65f`) changed Live Preview widget
>   rendering only. They do not touch the run or status path.

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Command mode (and command chips) are much less responsive after the bob-cli-s9
epic bead finished some of its work. Namely, the footer doesn't show right away. I
wasn't expecting (or asking for) any behavioral changes (i.e. changes the user can see)
from the bob-cli-s9 epic bead. It should have only made optimizations which do not
change UX behavior. Can you help me confirm/deny my suspicion, diagnose the true root
cause, and fix the issue?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Opening the bob-plugins repo to look at Command Mode and command chips, since those plugins live there.

Reading the status-chip scheduling code from the suspect commit (`85c49bff`, s9.14.1.5) to see whether it delays when the chip first appears.

Still tracing the status-chip code. Next I'm reading the render function, which decides when the chip becomes visible.

I'm still working out which "footer" the regression affects. Checking the user's recent beads and chats for related reports.

Root cause looks clear from code plus the Chromium probe. Next I'll confirm it inside the real Obsidian Electron renderer, reusing the existing Command Mode e2e launcher in a scratch vault.

I have enough for the plan. Quick check of the build/test commands the plan will name.

Writing the plan now.

The plan passes validation. Proposing it.

Your suspicion is right. One s9 change made a visible regression, but it's a bug, not a deliberate behavior change. "The footer" is the status-bar run indicator, and since the change it either never appears or appears late.

**Culprit:** bob-plugins commit `85c49bff` from phase `bob-cli-s9.14.1.5` ("poll the status chip only while a run is live"). It's the only s9 commit that touched `bob-command-mode`. Command chips run through the same engine, so they light the same indicator and are hit too. The bob-chips s9 commits only changed how chips are drawn in the editor.

**Root cause:** the new code in `commandModeChipTimerHost()` (`plugins/bob-command-mode/src/090-plugin.js`) stores the global `setTimeout`/`setInterval` on a plain object and calls them as `host.setTimeout(...)`.
- Obsidian's renderer uses the browser's own timer functions, which reject that kind of call with `TypeError: Illegal invocation`.
- So the timers that reveal the chip, tick its clock and fade it out are never set.
- The error is swallowed by a "must never break finalization" `catch`, so nothing shows in the console.
- The unit tests missed it because they always inject fake timers, and Node's timers accept that kind of call anyway.

**Confirmed in real Obsidian 1.15**, using a scratch vault and a stub `bob` whose command sleeps 2 s:

| | Before the change (`85c49bff^`) | Current deployed build |
|---|---|---|
| Single run | chip at ~590 ms, clock ticks, ✓ settles, hides at ~3.9 s | **chip never appears** |
| Two-step `&&` chip | chip at ~580 ms, clock ticks every second, fades at ~5.8 s | chip first appears at **~2.0 s** (only when step 1 finishes), **clock frozen** at 0:02, **✓ never fades** |

There's also an edge case: reloading Obsidian while a `bob` run is still going makes the plugin's startup throw, so that run's "adopted after reload" indicator never shows. I checked the other s9 timer changes in `bob-ledger-tools` and `bob-navigation-hotkeys`; none has this bug.

**The plan** (a single-agent plan, size small) is staged for your approval; nothing has been changed yet. It:
1. Fixes the timer calls so they work in Obsidian, keeping the s9 saving of zero timers while idle and changing no timings.
2. Logs a one-time warning instead of failing silently, and protects plugin startup from the same error.
3. Adds a unit test that rejects these calls the way Obsidian does, so it fails before the fix.
4. Adds a real-Obsidian test script, `scripts/obsidian-command-mode-status-chip-e2e.cjs`, that checks a single run and an `&&` chip.
5. Runs the tests and deploys with `bob plugins sync`.
6. Adds a note to `bob-cli-s9` so its in-progress before/after acceptance phase (`bob-cli-s9.18`) knows about the regression. The s9 performance checks measured CPU, not whether the chip shows, which is why they missed it.
