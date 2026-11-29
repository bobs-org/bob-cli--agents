# Chat History - ace-run (research.6t.cld)

- **TIMESTAMP:** 2026-11-29 13:28:57 EST
- **MODEL:** claude/opus
- **AGENT:** research.6t.cld
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261129_131022.md`

## Prompt

%id(cld, clan=research.6t)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.6t.cdx`, `research.6t.grk`, `research.6t.mus`, `research.6t.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Now the glossary terms most relevant.

Still in the code: now reading how capture builds a new task line (status, schedule, priority, snooze), which is where `%f` would plug in.

Reading the freshness contract (who may stamp, how NEW/NEXT tiers evaluate) to check how a capture-time stamp would behave in the walk.

I'm checking how the Mac capture app renders bob's completion contexts, to see what the new directives would need from it.

Checking whether the Mac panel re-queries completion right after a directive row is accepted. That decides whether `%z`/`%s`/`%p` value pickers can open with no Mac changes.

I'm running dry-run captures in a throwaway temp vault to confirm what the current `z:`/`s:` forms actually write. The first pass printed nothing useful, so I'm dumping the raw JSON.

Almost done gathering facts; I'm reading the docs memory note so the report's docs touch list is right, then I'll write the report.

I have what I need. Computing the real dates for the example completion menus, then writing the report.

Report written. Registering it as a durable artifact.

Registration succeeded. Now the final declaration.

My recommendation is to build `%f` and to move `s:`/`z:`/`$` to `%s`/`%z`/`%p`, shipped together as one breaking grammar change (revision 34 → 35) with teaching errors for the old spellings. The report is at `202611/capture_task_directives_fresh_schedule_snooze_priority__cld.md` in the research repo and is registered as `research:202611/capture_task_directives_fresh_schedule_snooze_priority__cld.md`. I tested current behaviour with dry-run captures in a throwaway vault; none of the proposed design has been built or run.

**Is `%f` a good idea?** Yes. The simplest way to think about it:
- **`%f`** is "Alt+N at birth": the task is created Next and stamped fresh today. Its next review is tomorrow, in the Next group of the walk.
- **`%f0`** is "Alt+F at birth": the task is created Ready and stamped fresh today. Its next review is 7 days out (or the note's refresh interval).

Bob already writes this exact task line: a new task captured with `z:19` is created Next and stamped. `%f` is the same thing without the snooze row. The risk is reaching for `%f` out of habit, which would quietly weaken the review of new tasks. Defaulting to Next keeps that risk small, because the task still comes back the next day.

**Is the migration a good idea?** Yes, at the cost of one more break.
- **Gains:**
  - One `%` menu lists every option.
  - `$` no longer needs shell quoting, and "Pay Bob $3" stops setting priority 3.
  - The directives work at either end of the line.
  - On the Mac, `\` already types `%`, so `\s3`, `\p2` and `\f0` need no shift key.
- **Cost:** this is the third priority spelling since Oct 16, and the old markers appear about 110 times across roughly 20 doc pages.

**Changes I'd make to your requirements:**
- **They configure their own line.** The new directives apply to the task their own line creates, not the whole item the way `%c` does. That keeps today's per-bullet behaviour for list bullets and project-note bullets.
- **The Next in `%f` is only a default.** A schedule, a prerequisite or a priority still starts the task Blocked. When it unblocks it comes back as Ready in the deferred-task (tickler) group rather than as new. Only `%f0` combined with something that forces Next (a Pomodoro link, a snooze) is refused.
- **Retire with teaching errors.** The old spellings get errors like "`s:3` is retired; write `%s3`", following the `p:` precedent. `p:2` would now point to `%p2`.
- **Refuse the meaningless forms.** `%p0` is refused, and so are `%f1`–`%f9`.
- **Bare `%z` has no default.** It opens the time picker instead.
- **`%f` stays off new projects for now.**

**Completion:** typing `%` shows one row per directive; typing the letter expands that directive's choices. Each choice gets a description bob computes, for example "`%s3` Wednesday Dec 2 · starts Blocked, back as NEW" or "`%f` back in Next tomorrow, Mon Nov 30". These come back in the same format the Mac already renders for `%c`/`%n`/`%t`, so the Mac needs no changes.

**Side findings:**
- **The Mac has never shown bob's `z:` time picker.** The app doesn't recognise that kind of completion. Delivering `%z` times as directive rows fixes it.
- **The freshness doc is already wrong.** It says capture never stamps new tasks, but new tasks captured with `z:` are stamped.

**Open questions for you:**
- Should the `$` teaching error eventually expire, so that "Pay Bob $3" becomes plain text?
- Should `%f0` captures count toward the daily `✓ N today` review count?
- Should the `%f` menu row show how full the Next list is (e.g. `Next 9/15`)?
- Should `%f` on a list's header line ever apply to every task below it? I'd wait on this one.
