# Chat History - ace-run (1hv.3--plan)

- **TIMESTAMP:** 2026-11-29 10:53:18 EST
- **MODEL:** claude/opus
- **AGENT:** 1hv.3--plan

**Plan:** /home/bryan/.sase/plans/202611/fix_alt_p_inbox_route.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/fix_alt_p_inbox_route.md`

> # Plan: Fix Alt+P (and Task Card priority) routing out of inbox notes
> Completes `^fix-alt-p` in `~/bob/bob.md`: "Fix `<alt+p>` (and priority setting in the
> task card) keymap in [[inbox]] files!" Its screen recording is
> `~/bob/vid/20261129_094010.mp4`.
> ## What Bryan sees
> In `gkeep_inbox.md` (an inbox area note), the cursor is on this ID-less task:
> ```
> - [ ] #task Take abby to a Funplex somewhere! [💡](https://keep.google.com/u/0/#NOTE/1a223b41e9c.baee9b9014be605b "Open in Google Keep") [created::2026-11-28]
> ```
> 1. He presses `Alt+P`. The route picker opens with the title `Route out of gkeep_inbox`

*See full plan file for details.*

## Prompt

%id:@.3
#gh:gh_bobs-org__bob-cli Can you help me complete the work associated with the ^fix-alt-p task in the ~/bob/bob.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I found the task: `<alt+p>` priority setting misbehaves in inbox files. I'm checking the attached screen recording now.

I've confirmed the bug from the recording: Alt+P sets P1 but the move fails with "Routed tasks changed". I'm reading the decisions roster now, then I'll trace the code.

The error comes from the plugins, not bob-cli. Opening the linked bob-plugins repo.

The failing check is in bob-plugins' inbox-route code. I'm tracing the two callers (the editor's Alt+P gesture and the Task Card) to see why the task changes before the move check.

Both Alt+P paths (editor and Task Card) share one `commitInboxRoute` check. I'm confirming which status changes regroup tasks, so the fix covers Alt+N too.

I have the root cause and the fix design. Last check: how plugin fixes bump versions, plus the docs rules, before I write the plan.

Validation passed. Submitting the plan.

I wrote a plan for `^fix-alt-p` and submitted it for your review. No files were changed. The plan is a single-agent ("tale") fix, sized `small`. It passed validation and is waiting for your approval.

**What's wrong (confirmed from your recording and the vault's git history):** In an inbox, `Alt+P` (or a Task Card priority key) shows the route picker, and you choose a destination. Then two steps run in order:
1. Bob writes the priority change in place. Setting P1 also schedules the task about a week out, so it becomes Blocked `[?]`.
2. Bob tidies the note by moving the task under a new `### Blocked` heading, two lines lower.

The move step then looks for the task at its old line number and finds the heading instead. So it refuses with *"Routed tasks changed; nothing was moved · still in gkeep_inbox"*, and the priority change stays in the inbox.

Alt+N and Ctrl+Shift+Enter in inbox notes have the same bug, because a Next commit regroups the task under `### Next & In Progress`. All of them go through one function, `commitInboxRoute` in bob-plugins' navigation plugin.

**The fix:**
- **Find the task by identity, not line number.** The move step will look for the task by its block ID, or by its text if it has none, wherever the write left it. It will only consider open tasks. If two open inbox tasks without block IDs have the same text, it refuses rather than guessing, so it can never move the wrong one.
- **Tests:** they use your exact gkeep task line from before and after the write, the task moving under `### Blocked`, the Alt+N case, two-task runs, and the existing check that a changed task is refused.
- **Ship it:** bump the plugin's patch version, build, run `npm test`, then `bob plugins sync`.
- **Docs:** update `docs/projects.md` (inbox routing; it also adds `Alt+P` to the gestures that route) and one clause in `docs/task-dependencies.md` §9.

Once it's deployed, the one thing an agent can't check is pressing keys in Obsidian. To confirm: put the cursor on an inbox task, press Alt+P, then Enter on an area. The task should land there as P1, and the toast should read "Moved to <area>".
