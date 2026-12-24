# Chat History - ace-run (bob-cli-15e--plan)

- **TIMESTAMP:** 2026-12-23 18:28:22 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-15e--plan

**Plan:** /home/bryan/.sase/plans/202612/capture_agenda_todo_marks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capture_agenda_todo_marks.md`

> - **BEAD:** bob-cli-15e
> # Paint task TODOs in the capture panel's agenda the way Obsidian does
> Task bead: `bob-cli-15e`. Repositories: `bob-cli` first, then `bob-mac-capture`.
> `bob-plugins` is read only here, as the source of the colors.
> ## The problem
> The agenda row in the screenshot reads
> `2026-12-23 17:12 — TODO: athena + apollo configured` in plain gray. In Obsidian the
> same note has a gold `TODO:` with warm italic text after it, and its task line ends in a
> `TODO 1` pill.
> Nothing is broken in the drawing code. `bob capture-pomodoros --tasks` sends that note

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli
%id(bob-cli-15e, bead=bob-cli-15e)
%m:@xlarge
Can you complete the work for task bead bob-cli-15e by running the `sase bead read bob-cli-15e -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close bob-cli-15e --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `bob-cli-15e` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open bob-cli-15e` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read bob-cli-15e -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.

If you discover genuinely distinct follow-up work that is outside this task, use `/sase_new_task` with details
identifying the current bead; it will corroborate a duplicate, attach a causally related active-epic issue, or
create a sized task as appropriate.
I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll start by reading the bead and the planning skill.

Understood: I'll split slow work into independent parts and run them side by side. Next I'll read both linked repos' instructions, the TODO doc and the governing decision.

The working directory moved, so I'll use absolute paths from here. Next: how the note text gets from bob-cli to the panel, and how Obsidian paints the marker.

The detector is Bob's own and the Mac app only parses inline Markdown. Next I'll read the agenda builder, the detector API, the Obsidian CSS and the Mac styling code.

The roster has a rule that fits this: the Mac never parses, it paints what bob returns. I'll read the decisions that govern this, then check the other panel surfaces that show task text.

The shape is clear: bob emits TODO spans and the Mac paints them. I need the details on offset conventions, text cleaning, the dry-run block lane and other places the panel draws task text.

I've proposed a plan for the TODO highlighting, and it's waiting for your approval. No files have changed, and `bob-cli-15e` stays open until the work lands.

**Cause:** nothing is broken in how the panel draws text. `bob` sends that agenda note to the Mac app as plain text, so the app never learns it contains a TODO.

**What you'd see in the agenda:**
- `TODO:` in bold navy on gold, with the text after it in warm italic. The colors come from the Obsidian plugin's stylesheet, for both light and dark.
- A small gold `TODO 1` pill after the task's title, or `⚠ TODO 1` if the task is tagged `#agent`. It stays visible when the agenda folds the notes away.
- Faded marks in closed tasks, as in Obsidian.

**How it works:** `bob` already has the TODO detector, so it would send the exact positions and the app would only paint them. That way the agenda marks what Obsidian marks. For example, this task's own title says "TODO" without a colon, so it stays plain. A TODO written under a Pomodoro in the daily note also stays plain, because it isn't part of a task.

The work is one medium-sized job: `bob-cli` first, then `bob-mac-capture`. You'd need to update both on your Mac to see it.

**Decisions for you when you approve:**
1. **Should the title row show the count pill?** I'd say yes, because the agenda folds notes away first and would hide the TODO with them.
2. **Should I file a follow-up task for the live preview and the draft you're typing?** I'd say yes. This plan covers only the agenda, where your screenshot is. The other two need extra data from commands that run on every keystroke, so they should be measured separately.
