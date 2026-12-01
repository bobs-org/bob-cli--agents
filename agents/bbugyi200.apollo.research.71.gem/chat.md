# Chat History - ace-run (research.71.gem)

- **TIMESTAMP:** 2026-12-01 10:45:57 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.71.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_102428.md`

## Prompt

%id(gem, clan=research.71)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.71.cdx`, `research.71.cld`, `research.71.grk`, `research.71.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

We currently replace the standard Obsidian bullet symbol with a custom icon for task
reqs and drawers. I would like to build upon this functionality by requiring that the
only task sub-bullets that use the default Obsidian bullet symbol are "note bullets",
which are are bullets that can go in a drawer (i.e. not a task req, link bullet, drawer
header bullet, or log bullet). Note bullets can only be top-level if the task has no
reqs (these are implicit members of the "Notes" drawer). All other bullets should have
their bullet symbol replaced with an appropriate symbol of some sort.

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
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

Research complete and written to [task_anatomy_bullet_symbols__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/research/202612/task_anatomy_bullet_symbols__gem.md).

### Artifact Registration
- **Artifact ID:** `explicit:c1e03224c7d299643db3d414` (`file:explicit:c1e03224c7d299643db3d414`)
- **Label:** `research:202612/task_anatomy_bullet_symbols__gem.md`
- **Stored Snapshot:** [task_anatomy_bullet_symbols__gem-38944cb19e07.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261201102433/task_anatomy_bullet_symbols__gem-38944cb19e07.md)

### Summary of Findings & Recommendation
- **Verdict:** **Yes** — reserving Obsidian's default bullet dot (`•`) exclusively for **note bullets** completes Bob's existing shape grammar (`square` = task, `ring` = Task Link, `diamond` = requirement, `tray` = drawer, `dot` = note) without altering a single byte of stored Markdown.
- **Recommended visual design (display-only, `bob-task-anatomy-marks`):**
  - Replace the bullet marker slot (`0.95em`, `16×16` monochrome stroke SVGs at `~0.10em` rendered stroke matching `◇` and the drawer tray) on **managed links** (`DEPENDS ON` chain, `BLOCKS` bricks, `MOVED` reroute arrow, directional `LINKS` `↗` / `LINKED FROM` `↙`, legacy `SUB-PROJECTS`), **direct link-only Gmail wire bullets** (envelope), and all **five managed log headers** (`CANCEL`, `SCHEDULE`, `WORK`, `ROTTEN`, `REOPEN`, plus folded `· n` entry counts), suppressing redundant leading source emojis on non-active lines while keeping caret-line and plugin-off raw Markdown intact.
  - Mark every **log entry** with a quiet **vertical timeline commit-node (`╵◦╷`)** (and a subtle `╰` elbow for nested continuation lines under a log entry) in a softer archival register so history visually recedes behind live requirements and notes.
- **Five key adjustments & verified codebase findings called out in the report:**
  1. **Keep `•` on requirement child notes and `bob task split` stubs** (matching [20261201_101300.png](file:///home/bryan/tmp/screenshots/20261201_101300.png)), while treating direct link-only Gmail wire bullets (`- [[mail/…]]`) as non-note wire bullets (since moving them into a drawer breaks watch in `src/native/gmail/sync/scan.rs:465-469`) and documenting the `^prj` `## Notes` exception.
  2. **Suppress duplicate inline emojis at rest** instead of doubling icons beside emojis (with a CSS-only `.bob-link-label-emoji` handoff for chip widgets).
  3. **Fix the Live Preview `.bob-relation-row.is-labelled` wrap bug** (`278-plugin-relation-model.js:294-298` + `styles.css:1564-1566`) that leaves an orphaned `•` floating above `🪢 linked from` in the screenshot, and restore quiet row labels in Reading View.
  4. **Close the verified `📬 **REOPEN LOG**` registry gap** across `bob-cli` (`ManagedTaskLogKind`, `ManagedLogKind`, `reserved_drawer_keys`, `task_reqs`, `capture_pomodoros_agenda`) and all four `bob-plugins` twins so `bob task tidy` / first-req scoop cannot misclassify `REOPEN LOG` as an authored note.
  5. **Keep transient `NoteOutsideNotes` layout drift as `•`** during active editing (honoring `bob task tidy --settle 10m`) and keep `## Pomodoros` bullets out of scope.
- **Memory drafts included:** Ready-to-author SASE memory strands for `sase/memory/glossary/note-bullet.md` and `sase/memory/decisions/task-block-anatomy.md` synthesizing Bob's complete task-block anatomy across headline, six child zones, registries, and visual shape grammar.
