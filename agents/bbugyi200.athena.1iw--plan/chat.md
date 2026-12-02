# Chat History - ace-run (1iw--plan)

- **TIMESTAMP:** 2026-12-02 06:31:20 EST
- **MODEL:** claude/opus
- **AGENT:** 1iw--plan

**Plan:** /home/bryan/.sase/plans/202612/type_expansion_types_the_lead.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/type_expansion_types_the_lead.md`

> # Plan: Unique-prefix type expansion must not drop the type lead
> ## Context
> Bryan's vault task `~/bob/bob.md ^fix-task-type-leads` ("Fix task type leads!") embeds a
> screencast. In the screencast he opens an empty Mac capture panel and types `\`. The
> type menu opens, and its rows preview their leads (`FIX  Fix…`). He then types `f`. The
> draft becomes `#fix ▌`, the menu closes, and the preview fails with "`#fix` needs a
> task". No `Fix` lead appears. He suspects that the single-key type expansion broke type
> leads.
> ## Diagnosis
> The suspicion is **confirmed**. The cause is the expansion's own design on the Mac. It

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Single key task type expansion in the capture panel seems to have broken type
leads. See the ~/tmp/screencasts/20261202_061623.mp4 screencast for context. Can you
help me confirm/deny my suspicion, diagnose the true root cause, and fix the issue?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Short screencast: `\` opens the task-type picker, `f` expands to `#fix `, and the preview then errors with "`#fix` needs a task". I'm reading the capture code next to find the root cause.

I've opened the Mac capture client. Next I'm tracing how it handles the auto-expansion "armed" state and inserts type leads.

Oops: `bob capture complete --help` isn't a subcommand, so it wrote a real task ("complete --help") into the vault's `mac_inbox.md`. I'm reverting that now before continuing.

Undoing the accidental vault write: I'm removing just the two lines it added to `mac_inbox.md`, then I'll go back to diagnosing.

The vault is back to its pre-accident content; sync will commit the revert. To be safe, I'll only call completion through the exact subcommand name taken from the source.

Bob's completion reply for `#f` is correct: the auto-applied FIX row includes its `Fix` lead. So the problem, if real, is on the Mac side or in the design. Checking the type-lead decision next.

Tab after expansion should work on paper, since Bob's reply carries the lead. Now checking what `\` does on the Mac, in case the alias path changes the state.

Before writing the plan, I'm reading the menu path that already inserts a lead as two undo groups, so the fix can reuse it.

Diagnosis is done. Before writing the plan, I'm loading the memory-write skill, because the fix requires superseding part of the `capture-expands-unique-type-prefixes` decision record.

I've pinned down the root cause. Checking the Mac repo's agent rules and bob-cli's check commands so the plan's gates are accurate.

Writing the plan now.

The validator flagged label lengths, missing title/goal, and the memory-toggle shape. Fixing those now.

The validation passed, but the YAML double quotes turned `\f` into a form-feed character in the choice labels. Switching to single quotes.

The plan is valid, and vault sync has already committed the `mac_inbox.md` revert (`abb34c65f`). Proposing the plan now.

Your suspicion is right: the single-key type expansion is what broke type leads. The cause is a design choice in the Mac panel, not a code slip, and Bob is fine. I proposed a plan to fix it (it's staged for your approval); nothing has been changed yet.

**What happens in the screencast:** you type `\`, the type menu opens and shows each lead (`FIX  Fix…`). You type `f`, the draft becomes `#fix ▌`, the menu closes, and the preview says "`#fix` needs a task". No lead appears.

**Root cause:**
- **Bob still sends the lead.** I ran `bob capture-complete … -- '#f'` with your config, and the reply marks the FIX row for auto-expansion and includes its `Fix` lead.
- **The Mac panel applies only the `#fix ` part.** It then closes the menu, which was the only place the lead was shown. The lead is kept invisibly and only gets typed if you press Tab, or Return within 0.35 seconds. A slower Return tries to capture `#fix ` and fails with "needs a task"; pressing nothing leaves exactly what the screencast shows.
- **This was written into the decision `capture-expands-unique-type-prefixes`.** It says "Expansion is marker-only" and rejects expanding with the lead. That effectively made every lead "press Tab to keep it", which the earlier type-lead research had rejected for leads you've configured.
- **No test could catch it.** None of the Mac test data includes a lead, and the one test for "Tab inserts the lead" adds the lead by hand.

**The plan** (one coding agent, medium size), with one choice for you when you approve it:
- **Lead typed by the expansion (my default):** `\f` gives `#fix Fix ▌`. One Backspace removes the lead, a second goes back to `#` and reopens the menu; ⌘Z undoes them in the same order. While the lead is untouched, Return, ⌃Return and ⌘Return do nothing, so you can't accidentally capture a one-word "Fix" task. A Space right after the lead is absorbed.
- **Alternative, Tab hint:** keep `#fix ▌`, show a "Tab types Fix" hint, and let Return type the lead at any speed.

Either way, the plan adds test data and Mac tests that use a real lead, a bob-cli test pinning that Bob sends the lead with the expansion, and doc updates in both repos. A second toggle (on by default) records the new behavior as a decision and marks the old decision partly superseded.

**Accidental vault write:** early on I ran `bob capture complete --help`, which isn't a real subcommand, so it captured a task "complete --help" into `~/bob/mac_inbox.md`. Vault sync committed it before I noticed. I removed the line, confirmed the file matches its previous version exactly, and sync has committed that fix (`abb34c65f`).
