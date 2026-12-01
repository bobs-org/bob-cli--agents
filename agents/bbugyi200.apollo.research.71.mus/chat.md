# Chat History - ace-run (research.71.mus)

- **TIMESTAMP:** 2026-12-01 10:31:09 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** research.71.mus
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_102428.md`

## Prompt

%id(mus, clan=research.71)
%m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher mus in a 5-researcher swarm.
The other researchers, `research.71.cdx`, `research.71.cld`, `research.71.grk`, `research.71.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__mus.md`.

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
`__mus` suffix, i.e. `<stem>__mus.md` (double underscore before the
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

Done. Research report written and registered:

- Report: `202612/task-note-bullet-anatomy__mus.md` in the research repo (`__mus` suffix, no overwrite).
- Artifact: `sase artifact create -p … -l "research:202612/task-note-bullet-anatomy__mus.md"` succeeded (`explicit:4abe3cb4b19a45eaf6ebbf7d`).

Verdict in the report: build it with adjustments — reserve `•` for note bullets (drawer notes, req-child notes, loose notes on req-less tasks), keep existing req diamonds and drawer trays unchanged, add a quiet chain/knot for managed link lines (muted variant for LINKED FROM/MOVED), per-family log-header glyphs plus one quiet tick for all log entries, display-only behind a body gate with Mac parity named. Includes a draft "note bullet" glossary term and a "task anatomy" decisions-strand outline.
