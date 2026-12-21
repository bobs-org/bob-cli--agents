# Chat History - ace-run (research.7f.gem)

- **TIMESTAMP:** 2026-12-21 08:09:40 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7f.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_074802.md`

## Prompt

%id(gem, clan=research.7f)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.7f.cdx`, `research.7f.cld`, `research.7f.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^local-dep-capture-syntax task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I completed independent design research for `^local-dep-capture-syntax` and wrote the full report to [local_dep_capture_syntax__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/local_dep_capture_syntax__gem.md) (registered as `file:explicit:2cf9eda2c654d049e3c942cc`, label `research:202612/local_dep_capture_syntax__gem.md`).

### Summary of Critique & Recommended Solution

1. **Verdict & Key Adjustments:** The goal is strongly worthwhile—today `CaptureBatchPlanner` already stages notes sequentially so `&route:id` technically works for earlier explicit-ID tasks, but forcing manual `^id` invention, route repetition, and pickers completely blind to draft tasks creates too much friction. Four adjustments are called out in the report:
   - **A1 (UX-first):** Make the existing `&`/`*`/`~`/`~~` pickers draft-aware (`In this draft` pinned above `This note`) rather than treating this as syntax alone.
   - **A2 (Unified relationship family):** Share one draft-local target syntax across `&`, `*`, `~`, and `~~` (so goal-first `*^` and soft-successor `~^|"starts after"` work symmetrically).
   - **A3 (Bare trailing `^<id>` on blank-line tasks):** Match `@route` list bullets and project-note bullets so `@@route` and unrouted inbox batches can name tasks without repeating `@route`.
   - **A4 (Phase project-note capture `@route^id@` as Phase 2):** Keep identical syntax while deferring `CaptureKind::ProjectNote` `## Tasks` bullet dependencies to a fast follow-up phase.

2. **Recommended Syntax (`GRAMMAR_REVISION = 53`):**
   - **`&^`** (and `*^`, `~^`, `~~^`): targets the **immediately preceding item** in this draft (2 chars, zero IDs, auto-rewires chains on insert/delete; strict adjacency avoids silent jumps over non-task items).
   - **`&^<block-id>`** (and `*^<block-id>`, `~^<block-id>[|label]`, `~~^<block-id>[|label]`): targets any draft task with explicit `^<id>` or `:<id>`, **earlier or later** (supports arbitrary DAGs and forward refs without silent index drift; `&:id` gets a teaching `DiagnosticRewrite` to `&^id`).
   - Positional indices (`&:1`, `&#1`, `&1`), `&&`, `->`, and `1.` lists are rejected due to silent edit drift, picker query collisions (`&1` vs `"1password"`/`"401k"`), fast `..` escape collision, or breaking list/batch equivalence.

3. **Mac Capture UX & Visual Craft:**
   - Opening `&` (via `.` on a routed task or list bullet) puts **`In this draft`** first with the previous task preselected (`↑ previous`). **2 keystrokes (`. ↵`)** or continuation key `^` inserts `&^`.
   - Picking a **non-adjacent ID-less draft task** performs an **atomic two-edit splice (one `⌘Z` Undo)** via `--draft-edits`: stamps Bob's top collision-checked SB suggestion (`^id`) onto the target and inserts `&^id` at the cursor—zero modal friction and safe backward compatibility across release trains.
   - Soft per-sigil chip washes in `CaptureEditorPalette` and `this draft` pills in preview relationship rows make local links immediately legible.

4. **Batch Planner, Latent Bug Fix & Latency Budget Compliance:**
   - **Two-phase local planning:** A zero-I/O lexical pre-pass resolves local refs, catches local cycles, marks `locally_referenced` tasks for deterministic birth-time `^id` minting, and flags `forward_blocked` `:id` tasks to avoid transient Pomodoro links; Pass 1 creates items and wires backward edges inline; optional Pass 2 wires forward edges.
   - **Latent bug fix:** Guard `stamp_fresh` in `plan_existing_task_dependencies` ([dependencies.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/src/native/capture/dependencies.rs)) with `!planner.task_was_created(...)` so batch-born tasks blocked by `*` or forward `&` stay unconfirmed `NEW`.
   - **Latency budgets (`decisions:capture-keystrokes-have-latency-budgets`):** Reuse `discovered.used_block_ids` in `capture-complete` (0 extra file reads), skip `DependencyGraph::build` / `ensure_discovered()` completely for purely local Ready chains, and cache the base on-disk `DependencyGraph` once per `DependencyContext` with staged-only overlays for mixed batches (eliminating the current `K × O(vault)` scan).

### Open Decisions Highlighted in the Report
- Whether to include `~^`/`~~^` alongside `&^`/`*^` in Phase 1 (recommended) or defer relations to a follow-up.
- Confirmation on allowing bare trailing `^<id>` on ordinary blank-line tasks (symmetric with `@route` lists).
- Confirmation on keeping `@route^id@` project-note bullet dependencies in Phase 2 vs. folding them into the initial epic.
- Confirmation on silent atomic `^id` auto-stamping (one Undo) when picking non-adjacent ID-less draft tasks in the `&` picker.
