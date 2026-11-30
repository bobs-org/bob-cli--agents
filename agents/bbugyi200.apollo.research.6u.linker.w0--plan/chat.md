# Chat History - ace-run (research.6u.linker.w0--plan)

- **TIMESTAMP:** 2026-11-29 18:08:18 EST
- **MODEL:** claude/opus
- **AGENT:** research.6u.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202611/gap_time.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/gap_time.md`

> # Gap Time: see and shrink the untracked time inside each day
> ## Goal
> Bryan wants to start tracking the "untracked" time between the first and last Pomodoro
> of each day, so that untracked time shrinks over time. He wants it shown in daily notes,
> period notes, the Stats Dash, and the capture panel's idle view, visible live through
> the day, with a new glossary term and every other objectively useful supporting feature.
> The research report `research:202611/gap_time_tracking/gap_time_tracking.md` (five
> independent researchers plus a lead synthesis) found the problem is real and growing.
> Two full-vault audits agree that **the median day has a ~6h hole** no session covers
> (~58% of the day's span), and November's median was **9h 00m** (~35% coverage). The

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I would like to start tracking all "untracked" time in-between the first
pomodoro of my day and the last. Can you help me implement this?

- The goal of tracking this untracked time would be to increase the amount of time that
  I track (i.e. decrease the amount of "untracked" time over time).
- We should show an excellent (and visually appealing) representation of untracked time
  in daily files, period notes, stats dash, and in the capture panel's default view
  (shown when there is no capture panel input).
- I should ideally be able to visualize untracked time throughout my day (i.e. not just
  in past daily files).
- As a part of this change, we should add an excellent new glossary term for "untracked
  time".
- Think hard about what other features we could add to support untracked time tracking.
  Implement any objectively useful functionalty you can think of.
- Review the gap_time_tracking.md file in the research sidecar repo for context and
  inspiration before planning. I agree with all of the requirements recommended in that
  research file (except for any sase memory file changes, which should only be
  implemented if I approve them or explicitly asked for them in this prompt), but keep
  in mind that you are responsible for planning and splitting up this work
  appropriately.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.6u.linker

## Response

I'm reading the `gap_time_tracking.md` research report before planning.

I've read the research report and the relevant decisions. Next I'm surveying the four repos (bob-cli engine, plugins, Mac capture, Hammerspoon) in parallel so the plan's phases point at real code.

I'm checking how `x=` fills can link existing tasks, which decides how gap fills can be recorded off-clock.

Still in discovery: I'm checking how the Stats Dash picks its tiles, to decide where the new metrics get opted in.

Checking whether an `x=` fill can already link an existing task (this decides the off-clock fill design).

I have the shape of the design. Now I'm looking at a past epic plan in the plans sidecar to match its format before writing this one.

I have the format. Running the validator's `--explain` on a stub first to get the exact schema.

The validator caps a plan at five decisions, so I'm grouping the memory changes. Checking the raw glossary strand text for a claim to quote verbatim.

Next I'm checking the docs layout so the plan puts the new Gap Time contract page in the right place.

I've finished discovery. Writing the epic plan now: 12 phases across bob-cli, bob-plugins, bob-mac-capture, chezmoi, and memory, with one shared engine and one visual language for every surface.

Validation passed with one warning: the new-strand path in the body isn't matched to its memory decision. Checking that line.

The plan validates with no warnings. Submitting it.

I've written and submitted the Gap Time plan for your approval: a 12-phase epic that passed validation with no warnings. Nothing has been implemented yet; work starts once you approve it.

**Naming.** Following the research, the feature is called **Gap Time**, because "untracked" already means off-clock in Bob. That's the opposite of this feature, where recording lunch off-clock *reduces* the number. "Untracked time" stays as a glossary search alias only.

**What it measures.**
- **The span:** from the day's first timed Pomodoro start to its last end, on either clock.
- **Gap Time:** the part of the span no session covers, with overlapping sessions counted once.
- **Coverage:** tracked ÷ span. This is the number you'd watch go up.
- **Open gap:** the time since your last session ended, shown live (`┄ +35m open`). It only counts once your next session starts, so the number never grows all evening and drops back at midnight.
- **Days with no Pomodoros** show nothing, never zero.

**What you'll see.** Every surface paints the same calm "day ribbon": sessions are coloured beads, gaps are bare thread, off-clock sessions are dashed, and only the three largest gaps get a quiet duration label. No red, no streaks, no goals. It appears in:
- **Daily note:** a sixth Gaps fact plus the live ribbon.
- **Period notes:** a Gaps fact, plus a new "When" chart view; on week notes that's seven day ribbons on one hour axis.
- **Stats Dash:** Coverage and Gaps tiles, bars showing each day's span, a pinned-day panel listing the biggest gaps, a gap-size breakdown, and an hour-of-day profile. I added these two tiles to your own config rather than the built-in default, so the default dash doesn't shift for anyone else.
- **Capture panel idle view:** one live ribbon row under the title.
- **Menu bar:** a Gap Time line in the dropdown. The `φ Nm` reminder will count from your last session's end, so it equals the open gap.

**Filling gaps.** The research found that seeing gaps alone won't shrink them, so filling must be cheap:
- The `x=` suffix reserved for a clock time becomes a clock pin: `x=~1130` fills the whole gap starting at 11:30, and every gap carries that exact fill token.
- Clicking a gap in Obsidian copies its token, and the capture picker gains "whole gap" rows.
- Off-clock life (meals, family, errands) can be filled off the clock in one capture by linking a task in `love.md`.

**Extras from the research:**
- A check that flags Pomodoros left open on past days; there are about 15 in your vault, silently turning real work into fake gaps.
- A fix so auto-recorded off-clock calendar events include their travel/prep buffers instead of leaving 10–30 minute gaps around them.
- Gap Time numbers fed to the weekly period drafts.
- A test that every surface reports the same totals.

**What you'll decide at approval:**
- **Off-clock fills:** links to off-clock tasks only (the default), or also a no-task off-clock marker. The marker reopens two of your accepted clock decisions.
- **Memory, defaulting on:** the new Gap Time glossary strand (you asked for it), and corrections to four existing glossary strands that this work would make false.
- **Memory, defaulting off:** four new decision records. You said memory changes need your approval, so these only happen if you turn them on.

**Order.** The engine phase and the buffer fix start immediately and in parallel. Then come the fill grammar, stats and the capture-agenda data, and periods. Plugin, Mac, and menu-bar phases follow once their data exists, and the memory phase runs last so it describes what actually shipped.

Files are in the plans sidecar:
- `sase_plan_gap_time.md`
