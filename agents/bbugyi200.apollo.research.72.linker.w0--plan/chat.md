# Chat History - ace-run (research.72.linker.w0--plan)

- **TIMESTAMP:** 2026-12-01 12:10:49 EST
- **MODEL:** claude/opus
- **AGENT:** research.72.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202612/capture_clip_line_owned.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capture_clip_line_owned.md`

> # Plan: Line-owned `%c` — the clipboard lands where you type it
> ## Context
> The 2026-12-01 screenshot shows this draft in Bob Mac Capture:
> ```text
> @bob+gap-time
> - [ ] Fix issue %c
> ```
> The intent is clear: add the requirement "Fix issue" to `^gap-time`
> (`decisions:task-reqs-are-met-with-their-task`) and put the copied evidence under it.
> Instead, every surface disagrees:

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I would like to allow the `%c` capture directive to be used in many more
contexts. Can you help me implement this?

- It is fairly limited by what contexts it is allowed to be used in currently.
- See the ~/tmp/screenshots/20261201_083916.png screenshot for an example.
- Review the capture_clip_line_owned.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.72.linker

## Response

Reading the `%c` research report from the research sidecar, then I'll trace the capture code paths before planning.

Tracing the capture language, planner, completion, and Mac preview code paths that the research cites.

Mapping the planner myself; in parallel I'll open the Mac repo and send two read-only explorers at the Mac preview and the completion/editor-parse surfaces.

Still reading the planner seams (requirement Notes drawer, dry-run JSON fields) and the three related beads.

Now checking which memory notes state `%c` facts this work would falsify, so the memory decisions are precise.

Reading the gem swarm report's Phase 2 designs (record notes, notebooks, Work Logs) to decide how far the epic should go.

Checking how the Mac's task-block card is fed and what dry-run JSON bob emits for notes, so the preview-rows contract is designed against the real shapes.

Design is taking shape. Checking the bead lifecycle rules (so phases can resolve `bob-cli-so`/`-sp`/`-gk` correctly) and the plan schema.

Phase graph is settled in my head; now verifying exact memory-note wording for the memory decisions' `corrects:` quotes.

I have enough to design. Checking the epic plan schema before authoring.

The revalidation passed with 0 warnings. Submitting the plan.

I've written the plan for line-owned `%c`, it passes validation, and it's submitted for your review; nothing runs until you approve it.

**The design.** One rule replaces the allowlist: **`%c` puts the clipboard under the line you type it on, and a bullet that holds only `%c` is replaced by the clipboard lines.** Today Bob treats `%c` as applying to the whole item, so a draft with several notes can't tell which note gets the paste and refuses. That's the cause of your screenshot. Under the new rule your draft writes the clip under the new `Fix issue` requirement on `^gap-time`. Lines that write nothing (closes, operators, templates, list headers) still refuse, but the `%` menu shows them as disabled rows before you type. The sentence is the same in the menu, the editor, the preview and the commit, and it uses your own route and text instead of `@foo+bar`.

**The one breaking change.** In a draft like `Fix thing` / `- child note %c`, the clip now lands under the child note instead of under `Fix thing`. To keep the old result, put `%c` on the parent line.

**The 14 phases:**
- **Fixes that ship first (not breaking):**
  - One shared rule for where `%c` is allowed, used by the menu, the editor, the preview and the commit. This closes `bob-cli-gk`.
  - A fix for the clipboard that's silently dropped on `@route+id [ ] text %c` (`bob-cli-so`).
  - Fixes for the two notebook defects (`bob-cli-sp`).
  - Bob sends the exact preview lines, so the requirement Notes-drawer preview matches what gets written.
- **The grammar change:** one phase makes `%c` line-owned and bumps the grammar to 41. It's the only breaking commit. It can't make any context that accepts `%c` today start refusing it, apart from three deliberate new refusals:
  - `- [ ] %c`, because a requirement needs its own text;
  - a bare `- %c` where a bullet would create a task;
  - a bare `- %c` with nested children.
- **New places `%c` works, run in parallel:**
  - existing tasks and links, which includes your screenshot;
  - notebooks;
  - project-note task rows and Pomodoro notes;
  - Work Logs;
  - record notes.
- **Polish:**
  - The menu row names where the clip will land, for example "→ under “Fix issue” · requirement".
  - A capture refuses if the clipboard changed since the preview you saw.
- **Two Bob Mac Capture phases:**
  - Clips show tinted where they will land.
  - A refusal appears once, with no Retry button.
  - The Clip card names its target, and several clips share one card.

**Your decisions when you approve:**
1. **Bare `x %c`:** each clipboard line logs as its own Work Log entry (my default), or it's refused and asks for entry text.
2. **A `*` Work Log entry with `%c`:** every task's copy of the entry gets the clip (default), or only the first.
3. **Clipboard checkbox lines in record notes:** escaped so the capture succeeds (default), or refused.
4. **Memory:** add a new decision that `%c` is line-owned, and mark the two older capture decisions it partly replaces.
5. **Memory:** correct the Project Note Capture glossary, which would otherwise wrongly say project drafts refuse every `%c`.

Both memory changes default to off, as you asked. If you leave them off, the last phase only writes down the proposed wording as a follow-up note.

Things I left out, following the research:
- choosing a specific history entry per bullet;
- `%c` on the project parent line, which stays refused until you decide where it should go;
- `%c` in templates;
- any new spelling for `%c`.
