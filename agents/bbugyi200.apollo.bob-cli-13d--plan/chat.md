# Chat History - ace-run (bob-cli-13d--plan)

- **TIMESTAMP:** 2026-12-22 14:00:06 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-13d--plan

**Plan:** /home/bryan/.sase/plans/202612/gmail_review_group.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/gmail_review_group.md`

> # Plan: GMAIL review group, walked before NEW
> ## Outcome
> This delivers the Bob task `^gmail-gtd-review-group` (bead `bob-cli-13d`). Today email
> tasks are scattered across the morning review: mostly NEW and TICKLER, sometimes ROTTEN,
> PENDING or NEXT. They get one group of their own:
> ```text
> PRE → GMAIL → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST
> ```
> What Bryan sees in Obsidian (`✉` is a small drawn envelope):
> ```text

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli
%id(bob-cli-13d, bead=bob-cli-13d)
%m:@xlarge
Can you complete the work for task bead bob-cli-13d by running the `sase bead read bob-cli-13d -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close bob-cli-13d --note "<what you verified>"` command?

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `bob-cli-13d` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open bob-cli-13d` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read bob-cli-13d -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.

If you discover genuinely distinct follow-up work that is outside this task, use `/sase_new_task` with details
identifying the current bead; it will corroborate a duplicate, attach a causally related active-epic issue, or
create a sized task as appropriate.
I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

The Gmail indicator already has one careful definition of an "email task" and its order, which the new group should reuse. Next I'm reading how the walk, footer and answer keys use tiers.

Everything is checked, so I'm writing the plan now. It will be an epic, like every earlier change to the walk's groups, because it spans three repos and the order they deploy in matters.

The GMAIL review group plan is staged for your approval. It passed validation, but nothing is built yet, and bead `bob-cli-13d` stays open until the work lands.

**What you'd get:** the `]s` review walk becomes PRE → **GMAIL** → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST.

- **Where email tasks are today:** you were right that they mostly land in NEW or TICKLER. Some also turn up in ROTTEN, PENDING or NEXT.
- **What changes:** the new group only gathers email tasks that are already due. Nothing becomes due or stops being due, and every answer key works as it does now.
- **Why it follows PRE:** your PRE chores include reading and importing mail, so new email tasks are ready to review right after.
- **How it looks:** GMAIL gets a small drawn envelope and the same red as the footer icon. Rows show who wrote and why the task is up, such as `↩ Ada · 9d`. The footer icon itself doesn't change.
- **Where it shows:** the Obsidian review footer and walk, `bob freshness`, `bob walks` and Bob Mac Capture.

The work is split into five phases across bob-cli, bob-plugins and bob-mac-capture. The `bob freshness` JSON moves to schema 17, which is marked as a breaking change.

**Your decisions in the plan:**
1. **Should email tasks that are only stale walk in GMAIL too?** The default is yes, because the footer icon already counts them. The catch is that they become commitments near the start instead of optional upkeep near the end.
2. **When should a due Next or In Progress email task walk in GMAIL?** The default is only when a newer reply is waiting, so your daily Next and WIP review stays whole. The other choices are always or never.
3. **Should the decision records be updated?** The default is yes. It adds a record for the GMAIL group and marks two older ones as partly superseded.
4. **Should the two glossary entries be corrected?** The default is yes, because their group order would become wrong.

The plan is at `~/.sase/plans/202612/gmail_review_group.md`.
