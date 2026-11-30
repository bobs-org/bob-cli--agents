# Chat History - ace-run (gi--plan)

- **TIMESTAMP:** 2026-11-30 02:02:41 EST
- **MODEL:** claude/opus
- **AGENT:** gi--plan

**Plan:** /home/bryan/.sase/plans/202611/capture_offclock_directive.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/capture_offclock_directive.md`

> # Plan: capture `%o` — tag a new task off-clock
> Today the only way to make a captured task off-clock is to type the clock tag itself
> (`Walk the dog #off`). This tale adds `%o`, a line-owned **task directive** in the `%`
> "how" family. It writes the canonical `#off` tag onto the new task its own line creates,
> and it shows up in the `%` menu with the other task directives. `%o` is sugar for an
> edge `#off` and nothing more. It adds no new clock rule, field, or JSON contract: once
> written, the tag means exactly what a typed `#off` means under
> `decisions:off-clock-note-defaults-filter-by-task-type`.
> Template: the s3 epic's `%f` work (commit `4904aca6`, completion `6ddb94c9`, plan
> `plan:202611/capture_percent_task_directives.md`). Thread `%o` through every seam `%f`

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Can you help me add a new `%o` (offclock) capture directive that adds the
special `#off` tag to an appropriate location in the new task that is created?

- This directive should only be valid when capturing a new task.
- See the bob-cli-s3 epic bead for an example of some recently added capture directives.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %wait(bead=bob-cli-s3)

## Response

Reading the s3 epic and the relevant decisions before exploring the capture code.

Now tracing how capture currently handles edge `#off` tags so the plan can reuse it.

Mapping where capture builds the new task line, so the plan can say exactly where `#off` goes.

Checking actual output shapes for typed `#off` with a quick dry run.

Checking the Mac client briefly to decide whether this plan needs a Mac step.

Back to bob-cli; reading docs/CLI memory and the relevant glossary terms.

Plan design is settled. Before writing it I need the memory-write rules, since this work reverses a rejected alternative in `decisions:capture-reserves-clock-tags`.

Deciding the last open scope point: what `%o` should do on a new-project capture.

Writing the plan file now.

Validation flagged a YAML colon issue and missing `title`/`goal`; the memory decision also has to be a toggle. Fixing the frontmatter.

Validation passes. Re-reading once to fix two inaccuracies I spotted: `[type::]` actually lands before a typed `#off`, and `%z`'s child-line error uses a different code.

Validation passes. Submitting the plan.

I wrote a plan for `%o` and submitted it for your review. It's a single-agent plan of medium size. I haven't changed any code yet.

**What `%o` does.** It writes the canonical `#off` at the end of the new task's text, before the fields bob adds (`[created::]`, priority, `[scheduled::]`, the fresh stamp, the block ID). It does this whichever end of the line you type `%o` at. The plan's main rule is that `Walk the dog %o` writes exactly what typing `Walk the dog #off` writes today, so the result is identical in every new-task case.

- **Placement:** I checked this spot against a dry run of a typed `#off`. It also matches the layout synced calendar tasks already use.
- **Tags:** it always writes `#off`, never one of the old aliases like `#offclock`.
- **Combines with:** `%f`, `%s`, `%p`, `%z`, `%c`, `%t`, `#type`, `@route^id`, dependencies and relations, list bullets, template rows, and new Pomodoro-linked tasks.
- **Limits:** none by task kind or destination. Recurring tasks, PRE/POST rows, hidden tasks and daily notes all accept it.

**Where it's refused** (each with an explanatory error):
- Anything that edits an existing task. This reuses the existing `clock_tag_on_existing_task` code.
- Anything that writes no task: notes, references, records, notebooks, moves, Pomodoro notes.
- A note line under a task, and a list header.
- `%o` twice on a line, or `%o` on a line that already has `#off` or an alias.
- `%o` with `#on` on the same line. This gets a new error code, `off_clock_conflict`, because `#on` would win and `%o` would silently do nothing.
- Mistyped forms: `%off`, `%o1` and similar get a one-click fix to `%o`. `%on` points you to typing `#on` instead.

**Also in the plan:**
- **Menu and completion:** a `%o Off-clock` row after `%p` in the `%` menu and in shell completion. It shows as disabled, with the same error text, wherever it would be refused.
- **Version number:** the capture grammar version goes from 36 to 37. This isn't a breaking change.
- **Docs:** the capture pages, CLI help and search tests get updated.
- **Mac:** Bob Mac Capture gets a color for the new `%o` highlight in the editor and the menu, checked against its macOS CI. Without it, the Mac shows `%o` uncolored, like plain text.

**Two decisions for you at review:**
- **`%o` on a new project (`@route^id@`):** the default is to refuse and point you to setting `offclock: true` in the new project note. The alternative tags each line's task, which on the project line would make only the `^prj` task off-clock, not the project's other tasks.
- **Memory (default yes):** your decision record `decisions:capture-reserves-clock-tags` lists "a `%` directive for clock selection" as a rejected option, so this feature reverses it. The plan writes a new decision record and marks the old one as partly superseded.

One thing I noticed: a `#off` or `#type` typed after a directive stops the directive from counting as at the line's end, so `Walk %o #off` would be saved as plain text. That's how the existing directives behave too, and the plan leaves it out of scope.
