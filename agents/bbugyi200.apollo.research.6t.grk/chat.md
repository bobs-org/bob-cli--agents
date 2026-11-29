# Chat History - ace-run (research.6t.grk)

- **TIMESTAMP:** 2026-11-29 13:30:07 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** research.6t.grk
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261129_131022.md`

## Prompt

%id(grk, clan=research.6t)
%m:grok/grok-4.6@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher grk in a 5-researcher swarm.
The other researchers, `research.6t.cdx`, `research.6t.cld`, `research.6t.mus`, `research.6t.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__mus.md` and `__gem.md`. Your report will end in `__grk.md`.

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
`__grk` suffix, i.e. `<stem>__grk.md` (double underscore before the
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

I'll start by opening the research repo and reading the skills that govern this work, then investigate capture directives independently.

I'll record the skills in use, open the research checkout, and pull the capture/freshness memory I need before digging into the code.

The research repo is still opening. I'll wait on that while I pull the truncated memory and the capture-related decisions.

Research checkout is open. Next I’ll scan the 202611 directory and pull the capture-grammar and freshness decisions.

I’ll read the governing capture and freshness decisions next, then map the existing grammar in code and docs.

I’ll map the existing `%` directives, `s:`/`z:`/`$` syntax, and freshness behavior in the capture code and docs.

The grammar is `%` for how-to-capture. Next I’ll inspect schedule, snooze, priority, freshness, and directive completion in detail.

I'll finish the independent `%f` / how-directive research, then write and register the `__grk` report. First I'll record the mermaid skill and confirm remaining grammar, completion, and freshness details.

I'll record the mermaid skill, then pull the remaining grammar, completion, and freshness sources the report needs.

No `__grk` collision for this topic. Next I’ll read the governing decisions, glossary, and capture grammar so the design is grounded in current code.

I’ll pull the governing decision strands and the capture grammar sources next so the recommendation matches current policy.

I’ll read the grammar, completion, and planner sources next so the design can cite actual token shapes and write paths.

I have the grammar and walk rules. Next I’ll render two figures, then write the independent report.

Figure 2 is too wide for the PDF. I’ll tighten it to a two-question tree and check both renders.

Both figures fit. I’ll write the independent report next.

**Yes: ship `%f`, and migrate schedule, snooze, and priority onto the `%` how-family in the same grammar revision.** Default `%f` must mint Next *and* stamp `[fresh:: today]`; a Next task with no stamp still walks today.

Independent report: `research:202611/capture_fresh_how_directives/capture_fresh_how_directives__grk.md`  
Snapshot: `file:explicit:3985540f1a279c64ed015272`

### Why `%f` is the right gesture

Bare capture is Ready and unstamped, so it is NEW. Colon-link skips review by making the task Today. `z:` skips it by parking a same-day wake. There is no “this is real Next work, not today, don’t make me confirm the wording this morning.”

The walk evaluator makes the two writes load-bearing:

- Ready, no stamp → NEW today
- Next, no stamp → NEXT today (`lane_due` is true when `fresh` is missing)
- Next, stamped today → skip until tomorrow (`next_interval`, default 1)
- Ready, stamped today → READY pool (`%f0`)

`%f<N>` as a refresh interval would be a mistake. `[refresh:: N]` is a different field, and a future-dated `[fresh::]` already lints as unstamped.

### How-family migration

`@` is where, `#` names, `%` says how. Clip, note, template, and listen already live on `%`. `s:` / `$` / `z:` are the same question in a second dialect. Canonical forms:

| Typed | Meaning |
| --- | --- |
| `%f` | Next + `[fresh:: today]`, no Today link |
| `%f0` | Ready / implicit P0 + stamp |
| `%s` / `%s<N>` | schedule; bare `%s` is tomorrow |
| `%p` / `%p<N>` | priority; bare `%p` is P1; `%p0` is invalid |
| `%z<when>` | snooze; bare `%z` opens the existing picker |

Keep `s:` / `$` / `z:` as silent aliases (terminal-region, byte-identical). Do not hard-retire them the way `p:` was retired. `%p2` is also the shell-safe spelling.

### Adjustments I would make

- `%f` only on a new task. Existing tasks already have Alt+F.
- `%f` + colon-link with body is allowed (stamp the Today-linked Next task). `%f0` + colon-link is refused.
- Refuse `%f` with `%s` / `%p` / `%z`. Compose `%f` with `%c`.
- Glued forms only: `%s3`, `%z1530`. `%s:3` is a teaching error.
- Grammar 35; JSON schema 1 additive; mark `!` only if the aliases are dropped.
- Amend freshness docs and the Task Freshness glossary: creation stamps only on explicit `%f` / `%f0`.

Full conflict matrix, completion copy, planner sketch, and test list are in the report.
