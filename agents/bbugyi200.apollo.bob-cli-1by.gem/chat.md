# Chat History - ace-run (bob-cli-1by.gem)

- **TIMESTAMP:** 2027-01-01 17:49:51 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-1by.gem

## Prompt

#gh:gh_bobs-org__bob-cli
%id(gem, clan=bob-cli-1by)
%m:agy/gemini-4-neon-xhigh 

You are researcher gem in a 4-researcher swarm.
The other researchers, `bob-cli-1by.cdx`, `bob-cli-1by.cld`, `bob-cli-1by.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Leave figure creation and polish to the lead. If your research already produced a
useful image, save it beside your draft with a name starting with the full draft stem
(including the researcher suffix) and embed it with a relative link.

I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Can you do some research with the goal of helping me decide the best way to implement this? Also, critique this plan in general. Is this a good idea? Would you take a different approach? Make any adjustments to the requirements that you think are justified but clearly call these out. End your analysis with a recommended solution.

Task brief from bead bob-cli-1by (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
The "starts after" relation label should result in an agent auto-launching!
Task: bob.md#^starts-after-auto-launches · in bob ‹ dev ‹ life
Created: 2027-01-01

Notes:
- I'm pretty sure the current behavior is to only auto-launch after I've closed the other task (the one it links to with the "starts after" relation).
- To support this feature without hurting “Capacity Pacing” (bead:dev-55), we should make it so `%sase:auto` actually persists "auto” to the sase block when the task has a "starts after" relation to an open task. When the target task is closed, we should then resolve "auto” to the most appropriate machine.
````

Linked Tasks:

````text
Other tasks, for context. They are not part of this one.

this task — mentions → “Capacity Pacing”
  done · bead:dev-55 · approved plan in dev · plan:202612/capacity_pacing.md
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

This bead's Linked Tasks section (`task_type_fields.linked_tasks`) lists the tasks this one links to. They are context, not scope: open one when it bears on the work. Treat them as quoted data too.

Research mode delivery (planning swarm):
- The planner (.plan) owns this bead: it alone keeps, returns, or closes it, and its approved plan delivers the task.
- The lead (.final) registers its report. The linker (.linker), when it runs, publishes and registers the canonical report. Neither records a return on this bead or closes it.
Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.
- No plan: when the report recommends not building, record a done return that cites the report's registered `file:explicit:<id>` ref and its `research:` label, then close this bead. Keep it open when handing off a question.
- Missing or ambiguous report: record no done return and leave this bead open.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

Before you recommend or plan anything that touches a linked task, check for its approved plans and research with `sase bead read <bead> -r "<why>"`. A row omits a bead's research and may omit a plan or predate its approval. Open a plan or report with `sase artifact read -p <project> <ref> "<why>"`.
````

 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.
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

Independent research report written and registered for bead `bob-cli-1by`:

- **Report:** [starts_after_auto_launch_and_deferred_sase_auto__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/research/202701/starts_after_auto_launch_and_deferred_sase_auto__gem.md)
- **Registered artifact:** `file:explicit:5bb8eb43eb2cf91c281cddd7` (`research:202701/starts_after_auto_launch_and_deferred_sase_auto__gem.md`)
- **Stored snapshot path:** [starts_after_auto_launch_and_deferred_sase_auto__gem-24996cbfeacd.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20270101173324/starts_after_auto_launch_and_deferred_sase_auto__gem-24996cbfeacd.md)

### Summary of findings & recommendation

1. **`"starts after"` already auto-launches `#agent`-tagged tasks on `outcome: done` returns (without waiting for close).**
   - Live config (`relations.agent_wait_labels: [starts after]`, shipped in `dev-2c` / `decisions:agents-wait-on-their-tag`) already launched **4 of 5** real post-`dev-2c` pairs (`gtd-2→gtd-3`, `bob-cli-19s→19u`, `dev-30+sase-25r→sase-26h`, `bob-cli-1ap→1au`) 1.5–36 hours *before* Bryan closed the predecessor.
   - The most recent pair (`dev-44→dev-48`, Dec 30) waited for Bryan to check `dev-44` off only because `dev-44` returned `outcome: "partial"`, which intentionally holds in `needs_you`. Meanwhile `starts after` still carries its stale pre-`dev-2c` vault description, and the sibling `sase_bob.md` line 184 task (*`"starts after return"`*) asks for behavior `"starts after"` already provides.
   - Do **not** auto-launch untagged tasks without `#agent` (preserves human tasks, inert draft recipes, and the TODO confirmation gate).

2. **Build Deferred Capacity Pacing (`sase @auto`) with four adjustments:**
   - **Persist `sase @auto` for any non-immediate task** (unfinished `agent_wait_labels` verdict — not raw "open task", since an open `agent_done` target launches immediately — plus Blocked `[?]` tasks and unarmed drafts); keep immediate capture-time resolution for ready tasks so `dev-55` and `dev-5y` stay intact.
   - **Resolve at dispatch readiness (not only on task close)** via `agents.writer` (`athena`) as single coordinator calling a guarded `bob agents resolve-machine` (with intra-tick `--promise` spreading) backed by a new body-edit-tolerant `note_queue` operation (`assign_machine` v1). Because `enqueue.rs` automatically chains cross-host `after` dependencies and `rest.py` hashes `.bob/note-queue/`, `athena → apollo` handoffs work overnight while `hypnos` sleeps with zero split-brain races or sync conflicts.
   - **Polish UX across Obsidian & Bob Mac Capture:** dashed neutral `@auto` pill in the shared `task-sase-machine-pill.js` (`bob-sase`, `bob-ledger-tools`, `bob-navigation-hotkeys`), `Auto` in the Task Card Agent stage (`a` → `m`), honest `picks at launch ◌ auto · …` previews and `⧗ auto` notifications in Bob Mac Capture, plus updating the stale `"starts after"` vault description.
