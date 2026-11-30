# Chat History - ace-run (gk.1--plan)

- **TIMESTAMP:** 2026-11-30 08:33:11 EST
- **MODEL:** claude/opus
- **AGENT:** gk.1--plan

**Plan:** /home/bryan/.sase/plans/202611/blank_before_prj_task.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/blank_before_prj_task.md`

> # Always separate the property card from the `^prj` task with a blank line
> Bob task: `^blank-before-prj-task` in `~/bob/bob.md` ("Start always adding a blank line
> between property cards and `^prj` tasks!", type FIX). Its screen recording shows Bryan
> opening the freshly created `abby_connect_four.md` and adding the blank line between the
> closing frontmatter `---` (rendered as the Project Card) and the `^prj` task by hand.
> Governing decisions: `decisions:projects-block-from-prj-line` (the `^prj` line is the
> project's interaction point, and `bob projects sync` owns its machine-managed hygiene)
> and `decisions:bob-cli-releases-ride-a-daily-train` (no `Cargo.toml` version or
> `CHANGELOG.md` edits; this change is additive, so it carries no `!`).
> ## Root cause (already investigated)

*See full plan file for details.*

## Prompt

%id:@.1
#gh:gh_bobs-org__bob-cli Can you help me complete the work associated with the ^blank-before-prj-task task in the ~/bob/bob.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Still tracing which writer created that note without the blank line — checking the vault's git history and the bob-plugins repo next.

Opening the bob-plugins repo to find the Obsidian-side "task → project" writer that produced the note.

Reading the project-note contract docs and checking whether any reader assumes `^prj` sits on the line directly after the frontmatter.

`bob projects sync` runs every 15 minutes via `bob tick`, so it's a natural enforcement point. Reading its edit engine to see how a layout repair would slot in.

Checking that no plugin reader (Project Card, project reversal) treats a blank line between frontmatter and `^prj` as a problem.

Readers scan the whole body, so a blank line is safe everywhere. Now checking docs that show the project-note shape, plus the CLI/docs rules memory.

I have the full picture. Loading the planning skill to author the plan.

Writing the plan now: vault-template fix plus a `bob projects sync` spacing repair (with an embedded decision on whether to enforce/backfill).

Shortening the decision text to fit the validator's limits and adding `title`/`goal`.

The plan passes validation. Submitting it.

I've submitted a plan for `^blank-before-prj-task`. It passed validation and is staged for your approval; I haven't changed any files yet.

**Where the missing line comes from.** Your clip shows `abby_connect_four.md`, created at 07:35 by Bob Navigation Hotkeys' *Create project note from task*. That command fills in the vault template `~/bob/_templates/new_project.md` without changing its bytes, and in that template the closing `---` is followed directly by the `^prj` placeholder line. Every note made from Obsidian therefore starts with no blank line. Notes made with `bob capture` already get the blank line, and that spaced layout is the one `docs/capture.md` shows. In the vault right now, 86 project notes have `^prj` directly under the frontmatter and 22 have the blank line.

**Nothing that reads project notes is affected by the extra line.** The Project Card, project reversal and bob-cli's project scan all look through the whole note and skip blank lines, so bob-plugins needs no changes.

**The plan is a medium-sized single-agent job with two changes:**
1. **Fix the template:** add one blank line after the closing `---` in `~/bob/_templates/new_project.md`, changing nothing else. The vault's own sync service commits the edit.
2. **Have `bob projects sync` add the line:** it already runs every 15 minutes through `bob tick`. When `^prj` sits directly under the frontmatter, sync inserts one blank line. It never removes or merges blank lines, keeps Windows-style line endings, and running it twice changes nothing. It reports each fix as "would add blank line above ^prj" and in JSON output as a new `prj_spacing` event, which is an addition, not a breaking change. The plan also covers tests, updates to `docs/projects.md` and the `projects sync` help text, and a read-only `--dry-run` against the real vault. That dry run should show about 86 fixes and nothing else. Those existing notes get fixed by the first scheduled sync after the daily release ships this, not by a live run from the development build.

**One choice for you when you approve (`enforce_in_sync`):**
- **`enforce`** (my default): make both changes, so existing notes get fixed and any new note missing the line is caught.
- **`template_only`**: only fix the template. New notes start with the blank line, but the 86 existing notes stay as they are until you edit them by hand.
