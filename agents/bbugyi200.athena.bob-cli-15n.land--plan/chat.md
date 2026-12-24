# Chat History - ace-run (bob-cli-15n.land--plan)

- **TIMESTAMP:** 2026-12-24 10:29:19 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-15n.land--plan

**Plan:** /home/bryan/.sase/plans/202612/live_todo_preview_latency_1.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/live_todo_preview_latency_1.md`

> # Finish live TODO previews within the Mac latency budget
> This is the remaining work from landing `bob-cli-15n`. The draft and both preview paths
> are already implemented in bob-cli `380623569` and `d3f6c2a63` and bob-mac-capture
> `97f43478`. Preserve their behavior. Read `plan:202612/capture_live_todo_marks.md`
> through `sase artifact read` and the landing notes on `bob-cli-15n` for the original
> contract. The standalone feature is `bob-cli-15f`.
> This plan was first staged at 08:25 on 2026-12-24, but a SASE update broke the land
> agent before the proposal reached review. A second landing pass at 10:30 confirmed the
> code gaps below in bob-cli `2f94598b8` and bob-mac-capture `f2189e95` and timed the CLI
> case again. It did not repeat the Mac timings. Mac master CI run 51594005430 is green on

*See full plan file for details.*

## Prompt

%id(land, clan=bob-cli-15n, bead=bob-cli-15n)
%auto
#gh:gh_bobs-org__bob-cli
%m:@xlarge 
%w(bob-cli-15n.1,bob-cli-15n.2,bob-cli-15n.3, for_epic=false)
%w(bead=bob-cli-15n.1)
%w(bead=bob-cli-15n.2)
%w(bead=bob-cli-15n.3)
You are the land agent for epic bead bob-cli-15n: verify the epic is truly complete, integrate it with changes
that landed since it started, then close it out. If SASE says your bead changed, read it before you continue.

Do not run `just check-full` unless this prompt or the user explicitly tells you to. File-change verification is
`just check`. A `just check` pass with a `just check-full` failure is a test-infrastructure bug, not remaining
epic work.

1. Verify. Run `sase bead read bob-cli-15n -r "Need the epic scope, children, and linked plan file"`, review the epic bead's own notes, then
   run `sase bead read <child-id> -r "Need the child scope and notes"` on every child and review every child note. Confirm each note was addressed, and confirm the work honored the epic's DECISIONS, and read the
   actual source code and the epic's commits (bead IDs appear in commit messages) to confirm the work previous
   agents reported complete really is. While reviewing child beads, collect every `PROPOSED FOLLOW-UP:` note entry.
   Also audit every `NO COMMIT (<kind>): <detail>` child note: confirm the phase truly needed no commit, and treat
   a `blocked`, `incomplete`, or `unexplained` one as unfinished epic work until you verify otherwise.

2. Integrate. Changes committed since this epic started could not integrate with this epic's feature while it was
   incomplete. Find them (e.g. `git log` since the first commit mentioning bob-cli-15n, excluding the epic's own
   commits; in a PR workflow also review commits on the base branch) and update anything that should now use what
   this epic added or that duplicates or conflicts with it. This integration is part of the epic's work.

3. Land. Unresolved issues caused by this epic remain epic work: plan and finish them before closing. For each
   genuinely distinct follow-up that is not caused by the epic, use `/sase_new_task` with details identifying the
   proposing bead; it will corroborate a duplicate, attach a causally related active-epic issue, or create a sized
   task as appropriate. Record every outcome, including why any proposal was declined, in your close note. Before
   closing, run `sase bead epic-symbols bob-cli-15n`. Every listed `--epic-symbol` entry is keyed to this epic
   or one of its phases and goes stale the instant that bead closes. For each entry, either resolve the symbol
   (wire it up, privatize it, add a non-test pragma, or delete it per the Symvision epic-whitelist policy) or,
   only when a still-open later bead still needs the exemption, re-key the Justfile line to that open bead. Do not
   leave that judgment for the next agent. `sase bead close` refuses while any of these entries remain. If `sase bead read bob-cli-15n` shows a linked `task` `parent_bead` with `close_requires_return` and `close_on_delegated_child`, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>` (or `--no-evidence "<why>"` if non-artifact/non-commit) before closing `bob-cli-15n` so delegated parent close can roll up the task in the same step. Close the
   epic with `sase bead close bob-cli-15n --note "<what you verified in steps 1-2>"`. After closing, run
   `just symvision` if available to confirm the whitelist is clean. Finally, set `status: done` in the frontmatter
   of the epic's plan file (the PLAN path shown by `sase bead read`). If the close is rejected because leftover
   `--epic-symbol` entries remain, finish that cleanup and close again. If the close is rejected because named
   phases were never completed: finish or reopen them, or record the outcome deliberately with
   `--force --reason ... --resolution canceled|superseded`. Never force merely to make the command succeed, and
   never use `--force` to advance a successful nested landing.

If steps 1-2 uncover remaining work, use your /sase_plan skill to plan it and complete the skill's tier-aware
validate/revalidate/propose loop. Plan only the remaining work. Prefer `tier: tale`: choose a tale whenever one
coding agent can finish the remaining work directly (`xsmall`, `small`, or `medium` per the SASE size guidance).
Author a child `epic` only when the remaining work genuinely needs multiple agents or phases, or is too large
(`large`/`xlarge`) for one agent to implement directly. A tale has no land agent of its own and nothing resumes
this landing after its coder finishes, so a lander-authored tale must finish the landing itself. The tale's
closeout must never wait for, or be ordered after, a step that needs this work's own commit (its SHA, push, or
CI result): closing the epic in the same turn as the final code is the normal landing. After proposing, finish
through `/sase_final` so this lander's integration edits commit before the host adopts the proposal. Before
proposing the tale, finish the step-3 follow-up triage yourself: for each genuinely distinct follow-up that is not caused by
the epic, use `/sase_new_task` with details identifying the proposing bead, and record every outcome, including why
any proposal was declined, with `sase bead note bob-cli-15n "..."`. The tale's final step must be this epic's
closeout, written concretely so the coder needs no other context: resolve or re-key every
`sase bead epic-symbols bob-cli-15n` entry, then close the epic with
`sase bead close bob-cli-15n --note "<verification>"`, run `just symvision`, and set `status: done` in the
epic's plan file (the PLAN path shown by `sase bead read`); when the epic has a `parent_bead`, handle that parent
as described in the final paragraph below, using the concrete parent ID. The step-3 rules still apply in the tale:
never use `--force` merely to make the close succeed, and never use `--force` to advance a successful nested
landing. For the child-epic path: Do not include this epic's close, symvision pass, or plan-file status update
as a child phase; the child epic's `parent_bead` link is the handoff that lets its land agent resume this
interrupted landing after the child lands.

After the current epic closes, inspect the linked `parent_bead` from `sase bead read bob-cli-15n -r "Need the parent link"`. If there is
no parent bead, finish normally. If the parent is a phase bead, verify this child plan completed the work required
by that phase, close only that parent phase normally with `sase bead close <parent-bead> --note "<what you
verified>"`, and leave the containing epic to its already-waiting land agent. If the parent is a task bead,
check whether it was already closed automatically by delegated parent close or still remains open (for example,
when delegated rollup was withheld until its return is recorded or it did not set `close_on_delegated_child`): verify
this child plan completed the work required by that task, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>`
if `close_requires_return` is true and no return is recorded yet, and close `<parent-bead>` normally with
`sase bead close <parent-bead> --note "<what you verified>"`. If the parent is a plan bead, review
the parent's previous landing note, all descendants and notes, linked plan file, and post-child drift; rerun
descendant and linked-plan readiness checks before closing it. When the parent plan is still complete, retire any leftover `--epic-symbol`
entries first (`sase bead epic-symbols <parent-bead>`), close it normally with
`sase bead close <parent-bead> --note "<what you rechecked>"`, confirm with `just
symvision`, mark its linked plan file done, and then repeat through directly parented plan ancestors
while each remains fully complete. Stop at the first incomplete or ambiguous parent, record a note on that parent describing the blocker,
and report it in your final response.

## Response

I'll start with the epic bead and its children.

An earlier landing review left blockers and mentioned a child plan. I need to know what happened to it.

The earlier landing reviewed everything and named a child plan. I'll check whether that plan was proposed, rejected or lost.

The earlier turn staged a child epic, `live_todo_preview_latency.md`, but no child bead exists. Next: read that draft and find what happened to its proposal.

Mac master CI is now green on `f2189e95`, which includes the epic's Mac commit. That clears the bundle-stamp question. Next I'll confirm the drafted gaps are real in the current source.

Rust findings confirmed: `drawer_line_map` rebuilds the line spans and Markdown index for every task, and `mark_new_tasks` compares the text and walks the note once per task. Next is the Mac side.

Valid. One wording fix, because I confirmed the code gaps but did not re-measure the Mac timings. Then I'll record the note and propose.

The proposal is staged. Last, I'll clean up my scratch files and make the final declaration.

**The epic can't land yet.** `bob-cli-15n` and `bob-cli-15f` stay open because Mac previews miss the plan's limit of 150 ms at p95. I've staged a two-phase child epic to fix that; it goes to approval when this turn ends.

The earlier landing pass had already staged this child epic, but a SASE update broke that agent before the proposal was adopted. Nobody rejected it. I rechecked its findings and proposed it again with today's facts.

**What works**
- All three phases are committed: bob-cli `380623569` and `d3f6c2a63`, and Mac `97f43478`.
- Mac master CI is green on `f2189e95`, which includes the epic's Mac commit. The earlier CI gap is closed.
- Two bob-cli commits landed since the last review, and neither needs an integration patch.

**What blocks landing**

These Mac timings come from the third phase; I didn't repeat them:

| Case | Preview p95 |
|---|---:|
| New task | 186 ms |
| Edit in a 45-line note | 305 ms |
| Edit in a 335-line note | 358 ms |
| Edit in a 1,014-line note | 438 ms |

- **Slow previews in large notes:** Bob re-reads the whole note for every task in it. On athena, an edit in a 1,500-line note takes 355 ms when the lines are sibling tasks and 41 ms when they are plain bullets. This cost was there before the epic, but the plan still requires the limit.
- **Possible stale TODO colors:** the draft editor doesn't check that the TODO marks it paints come from the current parse, as the approved plan requires.

**The child epic**
1. Remove the repeated note scans in bob-cli.
2. Fix the stale-color check and the app's scheduling, then prove the 150 ms limit on the Mac. That phase needs the Mac awake with its lid open or a roost session running. If a case still misses, only you can accept a slower limit.

**Follow-ups:** the four proposals from the phases were already filed, and there are no new ones. They are `bob-cli-13t`, `bob-cli-xk`, `bob-cli-147` and the new bug `bob-cli-15s`.

This turn changed no code. To see the TODO marks, you need both the updated Bob and the updated Mac app.
