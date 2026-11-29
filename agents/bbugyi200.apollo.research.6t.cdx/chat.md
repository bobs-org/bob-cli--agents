# Chat History - ace-run (research.6t.cdx)

- **TIMESTAMP:** 2026-11-29 13:23:13 EST
- **MODEL:** codex/gpt-6-astra
- **AGENT:** research.6t.cdx
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261129_131022.md`

## Prompt

#gh:gh_bobs-org__bob-cli
%id(cdx, clan=research.6t)
%m:gpt-6-astra %q(1.5x, w=0.25)

You are researcher cdx in a 5-researcher swarm.
The other researchers, `research.6t.cld`, `research.6t.grk`, `research.6t.mus`, `research.6t.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cld.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cdx.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to add support for a new `%f` (fresh) directive to captures.

- This directive will only be valid when capturing a new task and will allow me to
  specify that the new task should be given a `fresh` property, so that it is doesn't
  show up in the GTD review walk right away.
- By default, this directive should result in the task being created using the next
  status, but we should also support `%f0`, which should be able to be used to specify
  that the task should have a ready (i.e. P0) status instead.
- As a part of this change, I would like to migrate some other capture functionality to
  new directives.
  - The `s:<N>` syntax should be migrated to a new `%s<N>` (schedule) diretive, where
    `<N>` defaults to 1 if not specified.
  - The `z:<Z>` syntax should be migrated to a new `%z<Z>` (snooze) directive.
  - The `$<N>` syntax should be migrated to a new `%p<N>` (priority) directive.
- Make sure each of the new directives that we add have excellent completion support and
  descriptions associated with them.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202611/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cdx` suffix, i.e. `<stem>__cdx.md` (double underscore before the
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

I’ll investigate the capture grammar, freshness rules, and completion surfaces independently, then write a report with a recommended design. I’m using the SASE repository and memory skills to ground the research in the project’s current contracts.


The code already has a shared `%` directive lexer, which makes this a good fit structurally. The main design issue is semantic: freshness defers review, while scheduling, snoozing, and priority already change status or dates. I’m tracing those interactions so combined directives have predictable results.


Two findings shape the design: `%f` should mean “I’ve reviewed this task at capture time,” and Next tasks normally return for review sooner than Ready tasks. Also, today’s priority marker rolls a scheduled date, so `%p` needs completion descriptions that make that effect clear.


The existing completion protocol already carries names, summaries, details, disabled reasons, and cursor positions, so the UI can stay compact. I also confirmed an edge case to fix alongside this work: while typing a second directive, the parser can report an unrelated duplicate error. I’ll recommend preserving the existing picker behavior and giving incomplete directives their own precise feedback.


My recommendation is to adopt the four directives, while keeping confirmation distinct from scheduling and Today links. The report will specify how combinations resolve, make `%f0`’s Ready/P0 promise explicit, and recommend a migration period with actionable warnings for the old spellings.


The report is written. It recommends the new syntax and completion design, with three explicit refinements: preserve priority’s date-roll behavior, keep `%z` incomplete until a time is chosen, and initially reject fresh-plus-schedule/priority combinations to avoid inventing lane-restoration rules. I’m checking and registering the durable snapshot now.


The report’s durable snapshot is registered and verified. I’m using the SASE finalizer to preserve the research checkout changes.


Wrote the independent [research report](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202611/fresh_capture_percent_directives_design__cdx.md), covering semantics, conflicts, completion, migration, and implementation checks.

Recommendation: adopt the `%` family with explicit confirmation semantics and a compatibility transition.

Registered and verified [durable snapshot `explicit:d85f0c5563b3adb8cc883ae0`](/home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261129131022/fresh_capture_percent_directives_design__cdx-4ec887fac9bc.md).
