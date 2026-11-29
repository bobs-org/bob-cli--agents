# Chat History - ace-run (gg--plan)

- **TIMESTAMP:** 2026-11-29 16:12:30 EST
- **MODEL:** claude/opus
- **AGENT:** gg--plan

**Plan:** /home/bryan/.sase/plans/202611/past_segment_dot_alias.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/past_segment_dot_alias.md`

> # Alias `.` to `~` after `<M>` in `x=<M>=<N>` past captures
> ## Goal
> In Bob Mac Capture, typing `x=build1.` should give `x=build1~` with the caret after `~`.
> That turns the draft into "record a 5-minute BUILD session starting where the last
> closed Pomodoro ended" and opens the segment picker. Today the `.` stays literal, and
> bob reads it as part of a bare Pomodoro name. The vault task `^tilde-capture-alias`
> ("Add `.` capture alias for `~` after `x=<type><N>`!") includes a screenshot of that
> failure: the draft `x=build1.` offered a new `BUILD1.` Pomodoro and failed with "would
> take all of CHORE 1515-1525".
> The new rule matches the existing past-segment dash alias exactly. Anywhere `-` becomes

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Can you help me have the `.` capture alias expand to `~` when after `<M>` in
the `x=<M>=<N>` capture syntax? See the ^tilde-capture-alias task in the ~/bob/bob.md
file for context.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Reading the existing `x=` past-token grammar and the `-`→`~` dash alias code before drafting the plan.

Still exploring: I've found the existing `-`→`~` past-segment alias in `rewrite.rs` and am now checking the typing-tip logic and Mac Capture coupling.

Opened the Mac Capture repo; now checking how it handles alias keys (double-tap escape, Return hold) for `.` vs `-`.

Still in the Mac Capture repo: checking whether an applied `.` alias arms the fast `..` double-tap escape, which would conflict with `x=build1..`.

Confirmed current behavior (`x=build1-` → `x=build1~`, but `x=build1.` stays literal and parses as a session named `BUILD1.`). Reading the relevant decision records next.

Mac Capture has fake-bob fixtures and Return-hold tests for the `-` alias; checking how those fixtures are generated to decide sequencing between repos.

Now loading the memory-write skill, since the plan must correct the `capture-alias` glossary strand.

Confirmed no Obsidian plugin uses `capture-rewrite`, so only bob-cli and Mac Capture are affected. One last check of Mac test helpers, then I'll write the plan.

I have what I need. Writing the plan now.

Validation passes. Submitting the plan.

I wrote a tale plan for the `.` → `~` alias, it passed validation, and `sase plan propose` staged it for your review. No code has changed yet.

**What I found:**
- `x=build1-` already becomes `x=build1~`, but `x=build1.` stays literal. bob reads it as a session named `BUILD1.` because a bare `x=` name is allowed to contain a dot. That's why your screenshot offered a new `BUILD1.` Pomodoro and then failed with the overlap error.
- No other `.` alias fires inside an `x=` token today, so the new rule doesn't take anything away.
- Mac Capture already applies any alias bob returns, so it works there with no app change.

**What the plan does:**
- **bob-cli:** generalize the existing dash alias so `.` behaves exactly like `-`. That gives `x=build1.` → `x=build1~`, `x=2.` → `x=2~`, `x=.` → `x=~`, and `x=~.` → `x=~~`.
- **Where `.` stays literal:** the same places `-` does — after a `#name` like `x=#deep.`, after an index, after `!`, and in the task part after the second `=`. A session name with a dot is typed as `x=#sase.md`.
- **Unchanged commands:** `bob capture` and `capture-parse` still treat the text literally. The alias reuses the existing `past_segment` id, so the JSON change is additive. It ships as a plain `feat(capture):` commit with no version or changelog edits.
- **Tests and docs:** unit and CLI tests for both the rewrite and literal cases, plus updates to `docs/capture.md`, the `capture-rewrite` help text, and the regenerated reference docs.

**Two decisions you'll answer when approving (both default to yes):**
- **`mac_hold`:** Mac Capture holds Return after a `-` in an `x=` draft until bob answers. Without the same hold for `.`, typing `x=build1.` and pressing Return quickly would capture a literal `BUILD1.` session. The hold only applies to a `.` typed straight after other text on a line starting with `x=`, so the `..` double-tap escape elsewhere isn't affected. This part needs a new test fixture, Swift tests, Mac docs, and a green macOS CI run.
- **`memory_capture_alias`:** update the `capture-alias` glossary entry. It currently names only `x`/`s` and `-` in `x=` as held aliases, which becomes false once `.` is held too.

The vault has one `SASE.MD` session name from October; with this change it would need the `x=#sase.md` spelling.
