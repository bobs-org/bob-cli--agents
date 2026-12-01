# Chat History - ace-run (research.71.linker.w0--plan)

- **TIMESTAMP:** 2026-12-01 11:48:41 EST
- **MODEL:** claude/opus
- **AGENT:** research.71.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202612/task_anatomy_marks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/task_anatomy_marks.md`

> # Plan: Task anatomy marks — only note bullets wear the dot
> ## Why
> Today the plugins replace the bullet only on requirements (diamond) and drawer headers
> (tray). Every other row under a task still wears Obsidian's dot: managed link lines, log
> headers, and log rows. In the reference screenshot
> (`~/tmp/screenshots/20261201_101300.png`) the dot sits on `🪢 linked from`, on both log
> headers (next to their emoji), and on every log row. In the live vault only about 14% of
> dotted rows under tasks are notes. So the dot says "some line", and machine history
> drowns out authored prose. `docs/task-requirements.md` §4 already promises "a square for
> a task, a ring for a Task Link, a diamond for a requirement, a tray for a drawer, a dot

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli We currently replace the standard Obsidian bullet symbol with a custom icon for
task reqs and drawers. I would like to build upon this functionality by requiring that
the only task sub-bullets that use the default Obsidian bullet symbol are "note
bullets", which are are bullets that can go in a drawer (i.e. not a task req, link
bullet, drawer header bullet, or log bullet). Note bullets can only be top-level if the
task has no reqs (these are implicit members of the "Notes" drawer). All other bullets
should have their bullet symbol replaced with an appropriate symbol of some sort. Can
you help me implement this?

- The goal of this change is to make the different components of a task (i.e. the groups
  of sub-bullets under a task that make up its "anatomy") visually clear at a glance.
- As a part of this change we should add an excellent new glossary term for "note
  bullet".
- We should also add a new decisions memory strand that describes a task's expected
  "anatomy". This decisions memory strand should include the most important decisions we
  have ever made (not just this particular change) related to a task's "anatomy". Think
  hard about getting this decisions memory strand right.
- See the ~/tmp/screenshots/20261201_101300.png screenshot for an example of what these
  different task sub-bullet groups look like now.
- Review the task_anatomy_marks.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.71.linker

## Response

Reading the research report on task anatomy marks before I plan.

Checking the two prerequisite classifier beads the research flagged.

Now reading bob-cli's task-child classifier and layout code.

Still exploring: checking how the Rust layout rules are shared with the plugin twins (conformance vectors).

Checking how bob-cli already annotates req/drawer lines for the Mac client.

Checking the Mac client's current bullet rendering to scope a parity phase.

Writing the epic plan now.

The epic plan passes validation with no warnings. Submitting it now.

I've written the epic plan and submitted it for your review. It passed validation with no errors or warnings. Nothing is implemented yet; the phases start after you approve it.

**The core rule:** inside a task block, a bullet keeps Obsidian's default dot only if Bob treats that line as a note bullet. Every other sub-bullet gets a quiet, single-color icon in the same style as the req diamond and drawer tray. Each icon is a line-drawn version of the emoji you already associate with that line:

| Line | Icon |
| --- | --- |
| DEPENDS ON | chain |
| BLOCKS | brick wall |
| LINKS / LINKED FROM | arrow out ↗ / arrow in ↙ |
| MOVED | reroute arrow ↪ |
| Cancel log header | circle-slash ⊘ |
| Schedule log header | calendar |
| Work log header | wrench |
| Rotten log header | wilted stem |
| Reopen log header | reopen loop ↺ |
| Gmail link bullet (the one that keeps a thread watched) | envelope |
| Every row inside a log | one faint vertical tick, so logs read as a timeline |

- **Quieter history:** log headers and managed link lines fade toward the background, and notes and reqs stay loudest. The inline emoji hides when the cursor isn't on the line, so each line shows one icon, not two. A folded log shows its row count, like a folded drawer.
- **Display only:** no file bytes change. The cursor line shows the raw source. A new "Toggle task anatomy marks" command turns it all off, and the existing req and drawer toggles are unchanged.
- **Reliable:** one classifier in bob-cli decides what each line is. The plugins copy its shared test cases exactly, so they can't drift. Any line it doesn't recognize keeps the dot.

**The seven phases:**
1. bob-cli fixes two existing bugs: tidy files the Reopen log into Notes, and it moves the Gmail link bullet into Notes, which silently stops the thread watch. This absorbs `bob-cli-rt` and `bob-cli-sn`, so don't launch those separately.
2. The plugins get the same two fixes, then both beads close.
3. bob-cli gets the classifier module, its shared test cases, and a new `docs/task-anatomy.md` page. This can run in parallel with phase 2.
4. The ledger-tools plugin gets its copy of the classifier, checked against those test cases.
5. The toggle and log icons, with automated screenshot tests in real Obsidian.
6. The link-line and Gmail icons, plus a fix for the stray dot above "linked from" in your screenshot. That fix applies with the toggle on or off. This phase also publishes before/after screenshots.
7. The two memory entries you asked for.

**Your calls at approval:**
- **New glossary term "Note Bullet":** on by default (you asked for it). The full text is in the plan.
- **New decisions entry on task anatomy:** on by default. It covers the most important past decisions, not just this one: reqs, drawers, the Depends-On line, logs, the Gmail link, the six-zone child order, where notes live for each kind of task, capture and promotion following the same structure, and the new icon rules. Each earlier decision is cited rather than restated, and the full text is in the plan for you to edit.
- **Edit to the existing Task Drawer glossary entry:** off by default, since nothing in it becomes false.

**Calls I made as design lead:**
- **Log-row mark:** the vertical tick, not the fancier timeline-node option from the research.
- **Icon set:** one icon per kind, not the two-icon fallback; arrow direction tells LINKS from LINKED FROM.
- **Reopen log position:** with the other logs at the end of the task.
- **Toggles:** kept separate.
- **A note typed at the top level of a task that has reqs:** keeps a plain dot until tidy moves it, with no warning color.

**Left out of this plan:**
- **Mac capture app:** it doesn't use Obsidian's dot and already styles log lines its own way. The last phase records a follow-up proposal for it.
- **Collapsing logs by default:** also recorded as a follow-up idea only.
- **`bob-cli-ry`:** stays its own bead.
