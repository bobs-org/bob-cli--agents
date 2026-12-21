# Chat History - ace-run (research.a1.cdx)

- **TIMESTAMP:** 2026-12-21 15:28:27 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** research.a1.cdx
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_151311.md`

## Prompt

#gh:gh_bobs-org__bob-cli
%id(cdx, clan=research.a1)
%m:codex/gpt-6.3-astra@xhigh %q(1.5x, w=0.25)

You are researcher cdx in a 4-researcher swarm.
The other researchers, `research.a1.cld`, `research.a1.grk`, `research.a1.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__cdx.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^on-apollo task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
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

I’ll use the SASE repository and memory skills to open the research checkout, then read `^on-apollo` and trace the workflows it affects. I’ll keep the research independent and use the SASE artifact skill to register the finished report.

I’ll use the read-only Bob query skill to find the task and its surrounding notes.

The task asks for machine selection in capture and a reliable way to launch on Apollo. I’ll use the SASE beads skill to check the referenced `dev-1e` work, then trace how Bob, the Mac client, and `sase-bob` hand a task off to an agent.

I found a constraint that changes the design. Bob pins dispatch writes to one host, and `sase-bob` keeps its request ledger locally. I’ll check how to preserve that single writer while letting Apollo run the work. The `dev-1e.1` epic is still in progress, so I’ll distinguish its planned behavior from what’s available now.

I tested the installed parser. It accepts `%sase:apollo #plan` today and treats `apollo #plan` as recipe text. That creates a wrong-host risk during rollout. I’ll cover how to prevent older clients and dispatchers from silently treating a targeted request as local work.

A second test exposed a storage hazard. With the current Bob release, both `sase machine=apollo` and `sase:apollo` fence headers produced an eligible `#agent` request with the recipe marked absent. I’ll make reader compatibility and a safe rollback part of the recommendation.

Both launch paths converge on the same SASE task launcher. That gives the design one place to enforce the machine choice for manual approvals and automatic launches. I’ll recommend sending the approved task to Apollo before SASE builds its workers, and requiring Apollo’s own evidence before Bob shows it as running.

The report now covers the user experience, the parser tests, and four architecture options. I’m detailing when `%o:a` can safely open the picker, especially for an existing task whose recipe might have changed since the last preview.

I’ve specified the picker, keyboard behavior, and how to preserve the machine through edits. The remaining section covers rollout and recovery, including the case where Apollo accepts a launch but Athena loses the reply.

I’ve drafted the recommendation and rollout checks. I’ll verify the report’s examples and references, create it without overwriting an existing file, then register the snapshot and use the SASE final skill to declare the research change.

The report is saved, and SASE registered the durable snapshot. I confirmed the source stayed in the research checkout. I’ll compare the stored snapshot with the report before I finish.

[Read the independent research report](./sase/repos/research/202612/on_apollo_task_placement__cdx.md)

**Recommendation:** Build the machine picker with `p` for Apollo and `t` for Athena. Keep Athena as the sole dispatch writer, and let Apollo execute the entire approved task.

I found two compatibility hazards that could silently launch work on the wrong machine. The report covers both, along with the interaction design, implementation architecture, migration strategy, and failure recovery.

I verified the parser behavior and snapshot contents. Live remote execution remains untested.

**Durable snapshot:** [`file:explicit:a3875309385c4c692d46656c`](/home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261221151311/on_apollo_task_placement__cdx-3f7bab63b045.md)
