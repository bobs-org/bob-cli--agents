# Chat History - ace-run (bob-cli-18w.1.6)

- **TIMESTAMP:** 2026-12-27 17:07:15 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-18w.1.6

## Prompt

%auto
#gh:gh_bobs-org__bob-cli
%id(6, clan=bob-cli-18w.1, bead=bob-cli-18w.1.6)
%model:@medium
%w(bob-cli-18w.1.1, for_epic=false)
%w(bead=bob-cli-18w.1.1)
Can you complete the work for bead bob-cli-18w.1.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-18w.1.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-18w.1.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-18w.1.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-18w.1.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-18w.1.6 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-18w.1.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-18w.1.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Nothing for this phase has landed yet. I'll read the memory that applies and the code to build on.

The split engine and the merge and requirement contracts are clear. Next I'm opening the research report and merge's planner, which the demote planner has to share.

The shape is clear. A few facts left to check before I write the contract: what the snapshot holds, how blocks end, what link repair counts, and how field, email and settle helpers work.

I'll re-open the code I'm going to share before writing the contract.

Now apply the same helper in split, and share its duplicate-ID wording.

Note: almost all of that was waiting for a compile slot on the shared machine. I'll write the rest of the code before building again, then run independent checks side by side. A few last facts first.

The planner and its tests are written. Now I'm writing the vector cases and the contract page, then I'll build everything once.

Built. Now the test groups run in parallel from the one binary, along with the page registration that failed.

Round one reads right. The rest of the vectors:

The repo keeps `proptest-regressions`, but mine is a seed for a generator I'm about to change, so I'll remove it once that's fixed. Next, the frontmatter count and the row code.

Phase .1.7 is waiting on this one and nothing has changed upstream. A look at how status names resolve, then I'll make all the fixes in one batch.

Now the batch: lanes in the test settings, snake_case records as split's vectors have, the generator word, real unit tests in place of the temporary fill, and the documented limits.

The build is clean, and the docs just need their generator run. I'll do that alongside the test groups.

The full gate passed. The docs check got past the URL stage and failed two unit tests:

Both are snapshots of the contract list: a count of 73 and a hash of the table. Adding a page has to update them. I'll confirm that's how earlier pages were added, then update them.

All checks pass. Closing the bead.

The demote planner, its contract page and its test vectors are finished, and I closed bead `bob-cli-18w.1.6`. No command calls the planner yet; adding `bob task demote` is the next phase, `bob-cli-18w.1.7`. The host commits the work after this turn ends.

**What it does:** the planner takes a task back to the `[>]` row it left, under a task you choose with `--into`, or to an exact row with `--row`. The task keeps its block ID and everything under it. Priority, schedule, type, lane and other fields are dropped, and the plan names each one. A Pomodoro link on any day stops the demote, as you decided.

**Where things are:**
- The contract is `docs/task-demote.md`, and the planner is in `src/native/task_demote/`.
- There are 66 vectors, DM01–DM66. A test checks that every documented refusal has at least one.
- Two property tests promote and then demote generated tasks and expect the same bytes back.
- Move and split now share the code that carries rows between notes. Their existing tests still pass.

**Checks:** the full `sase tool run check` passed. `just docs-check` passed every stage except its unit tests, which failed because they pin the list of contract pages. I updated that list and the whole unit suite then passed; I didn't rerun the earlier stages.

**Limits, both in the contract page:**
- **Inline code:** promoting a row already strips bracketed fields, even inside backticks, so a demote can't bring those back. I recorded this as a proposed follow-up.
- **Frontmatter links:** when a task moves to another note, links in frontmatter follow only if they are intentions, summaries or reflections. Moving a task already works this way.

I also left a note on the bead with what the next phase needs to finish.
