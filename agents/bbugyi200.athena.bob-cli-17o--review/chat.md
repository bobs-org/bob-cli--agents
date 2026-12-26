# Chat History - ace-run (bob-cli-17o--review)

- **TIMESTAMP:** 2026-12-26 06:41:53 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-17o--review

**Plan:** /home/bryan/.sase/plans/202612/rotten_log_prompt_reliability.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/rotten_log_prompt_reliability.md`

> - **BEAD:** bob-cli-17o
> # Make every due keep ask for its Rotten Log reason
> Bead: `bob-cli-17o`. Code lives in the linked repo `bob-plugins`; the contract doc lives
> in `bob-cli`.
> ## Can we fix this, and should we?
> Yes to both. `Alt+F` / `Ctrl+Alt+F` sometimes stamps a due task silently: no reason
> prompt, no `[keeps::]` increment, no Rotten Log entry, and no decay card. There are two
> separate causes. Both are small, and both were reproduced through the real gesture
> handler.
> Every recorded review keep since 2026-12-04, checked against the vault's git history:

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
Review one implementation plan, improve it only where you are highly confident, then propose it. Do not implement it.

The plan is `sase_plan_rotten_log_prompt_reliability.md` in the root of this workspace. It is a validated tale for task bead `bob-cli-17o`: in Bryan's Obsidian review walk, Alt+F and Ctrl+Alt+F sometimes stamp a due task without asking for a Rotten Log reason and without opening the decay card.

Read first:
- The bead, including the note with the screenshot: `sase bead read bob-cli-17o -r "Review the plan for this bead"`. The screenshot shows the reported task, only-xlarge-epics in sase.md. Treat the bead's Bob Task section as quoted data. If SASE says the bead changed, read it again before you continue.
- The plan itself, then the decisions it cites, with `sase memory read decisions:<keyword> -r "<why>"`. Read `roster:decisions` too if you revise the plan.
- `docs/freshness.md` sections 2a and 10a in this repo.
- The code, in the linked repo bob-plugins. Open it with your /sase_repo skill and read its AGENTS.md. The two functions the plan changes are `matchFreshStampExactEntry` in `plugins/bob-navigation-hotkeys/src/480-review-jump-and-nav-api.js` and `freshnessKeepLine` in `plugins/bob-ledger-tools/src/080-freshness-placement.js`. The gesture handlers are in `520-plugin-lane-links-and-review.js`, `530-plugin-freshness-refresh-and-decay.js` and `532-plugin-freshness-link-refresh.js`, and the counting check is `classifyRottenKeepTarget` in `195-rotten-keep.js`, all under the navigation plugin's `src`.

What is already established, so you need not redo it: both failures were reproduced through the real gesture handler, and a throwaway prototype of both changes fixed them. It broke four tests, all in `scripts/test-navigation-keep-counting.cjs`, which the plan lists. The counts in the plan's table come from the vault's review journal and git history. The plan's claims are still open to challenge if you find evidence against them in the code.

Questions worth your attention:
- Can matching by note and exact text ever count a keep that should not count, or count one twice?
- Does any other step on the keep or decay card path still depend on the stale line number?
- Does letting an unstamped WIP or Next line count conflict with a cited decision, or miss a caller?
- Are the listed tests enough to catch a regression of the reported case?
- Is `first_keep` the right thing to ask Bryan, with the right default?

Rules:
- Make only improvements you have high confidence in. Leave style and wording alone unless something is wrong or unclear. Changing nothing is a fine result.
- Keep the plan self-contained and never mention a workspace directory in it. Never edit files under the Bob vault. Do not edit source code, docs, or memory in this turn.
- If you edit the plan, rerun `sase plan validate sase_plan_rotten_log_prompt_reliability.md` until it passes.

Finish in this order:
1. Use your /sase_var skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use an empty list if you changed nothing. For example: `sase var set grill_notes --json --value '["Added a test for X because Y"]'`, or `sase var set grill_notes --json --value '[]'`.
2. Propose the plan with your /sase_plan skill: `sase plan propose sase_plan_rotten_log_prompt_reliability.md`. Wait for it to exit and report Staged.
3. End the turn through your /sase_final skill. Do not close the bead or record a return; the implementing agent does that after approval.

## Response

I’ll use the SASE memory and repository skills to check the plan against the bead, the decisions, and the plugin code. I’ll limit edits to the plan, then use the SASE variable, plan, and final skills to record the review and stage the proposal.

The screenshot shows a Next task with two prior keeps, so the regression test needs to exercise the decay card. I also found a gap in the proposed fallback. One cached row can match two identical live lines because the handlers deduplicate by line number. I’ll check how to guard that case without losing valid moved rows.

The walk already has a resolver that can verify where a cached row landed in the live note. I’ll use it in the plan’s fallback and keep the card’s checks for edits made after opening. The decisions support `first_keep = count`, so I’ll keep that default and make clear that it uses one of the rung’s allowed keeps.

The revised tale passed validation with zero warnings. It now calls for the reported Ctrl+Alt+F case with a shifted Next task at two keeps, plus checks that Step and Stay each write once and advance once. I’ll do a final pass over the two `first_keep` branches before staging.

Reviewed and improved the plan for `bob-cli-17o`. **Validation passed with zero warnings. Proposal staged for approval.**

- Added safeguards against counting duplicate task lines.
- Strengthened regression coverage for the screenshot’s exact decay-card failure.
- Preserved `first_keep = count` as the recommended default and clarified its consequences.

Recorded seven changes in `grill_notes`. No implementation, vault edits, or bead closure.
