# Chat History - ace-run (research.9s.plan--plan)

- **TIMESTAMP:** 2026-12-18 20:31:21 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9s.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_194104.md`

**Plan:** /home/bryan/.sase/plans/202612/flagged_bank_row_groups.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/flagged_bank_row_groups.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md][1] | Consolidated design, vault evidence, requirement adjustments, codebase traps, and defaults for flagged bank row groups. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md
> <!-- sase:links:end -->
> # Plan: Flagged Bank Row Groups (`bob#^flagged-bank-row-groups`)
> Implement end-to-end marking and flagging of single or multi-row bank transaction groups
> across `bob-cli` and `bob-plugins` (`bob-ledger-tools` and `bob-navigation-hotkeys`).

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9s) %m:@xlarge
%wait:research.9s.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9s.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^flagged-bank-row-groups task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Staged the **Flagged bank row groups** epic plan (`sase_plan_flagged_bank_row_groups.md`, validated with 0 warnings) derived from `research:202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md` (`derives-from` link attached).

### Epic Structure (5 Phases)

1. **`cli-read-and-import-guard`** (`medium`, `bob-cli`): Guard `bob bank import` `filtered_learned` against `#^` / `|⚑` links, parse `|⚑` flag links in `bank/grammar.rs`, add bounded `O(referenced notes)` task-status resolution (covering active notes and `done/` archives), wire additive `flag_tasks[]` + active `flagged` semantics + `report` `navigation.flagged` + `bob bank list -F/--flagged` (fixing `output::print_list` when `waiting == 0`), and update `bob bank check` (`bank_flagged` / `bank_flag_task_missing`).
2. **`cli-flag-writer`** (`medium`, `bob-cli`, depends on `cli-read-and-import-guard`): Implement `bob bank flag` (new-task and `-a/--append` workflows, duplicate-ID refusal, destination task-home validation, non-netted smart titles, Zone-4 context note + Zone-5 `- **Flagged rows**` drawer via `canonicalize_new_task_block`, Ready `[fresh::]`/`[keeps::]` reset on append, round-trip re-parse verification, bounded 5s vault maintenance lock + `write_staged_files_guarded`, `-d` diffs, and `write_images` JSON for guarded undo).
3. **`plugin-basket-card-chips`** (`medium`, `bob-plugins` / `bob-ledger-tools`, depends on `cli-flag-writer`): Add the per-session mark store, `Alt+M` / `Alt+Shift+M` (`event.code === "KeyM"`), cursor-persistent amber gutter rail (emitted outside the `!cursor` guard in `241p-plugin-bank-marks.js`), floating staging pill, `BankFlagCardModal` (with `nav.api.proseField`, `bobCardWireCloseKeys` `Esc`/`Ctrl+[`/`q` parity, `view.save()` flush, and postimage-verified `[Undo]`), Live Preview + Reading `BankFlagChipWidget`, and `|⚑` exclusion in `task-link-marks` (`284`/`285`).
4. **`plugin-card-nav-and-cards`** (`medium`, `bob-plugins` / `bob-ledger-tools` + `bob-navigation-hotkeys`, depends on `plugin-basket-card-chips`): Wire Category Card `!` marking, macOS-safe `Alt+F` handoff, and end-of-walk summary review; bump `api.bank` to v3 (`claimRowFlag`, `toggleRowFlagMark`, `stagedFlagSummary`) with `bob-navigation-hotkeys` `refreshTaskFreshness` delegation plus non-Normal bank-note fallback; upgrade Month Card `N flagged` to an interactive button, add Queue Card flag chips, and show `⚑ N marked · Alt+F flag` in the `b` Walker Footer hint slot.
5. **`docs-memory-e2e`** (`small`, `bob-cli` + `bob-plugins`, depends on `cli-flag-writer` and `plugin-card-nav-and-cards`): Update `docs/bank.md`, `docs/guides/acknowledge-bank-transactions.md`, and `bob-plugins/docs/`, apply any accepted memory decisions via `/sase_memory_write`, and run all three cross-repo end-to-end acceptance gates.

### Embedded Plan Decisions (5 Total, 2 Memory)

- **`editor_trigger_key`** (default: `alt_f`): Delegate `Alt+F` on bank notes via `api.bank` v3 (alternatives: `alt_shift_f`, `vim_gf`).
- **`default_destination_home`** (default: `fixed_cash`): Always default to `cash` with `kelly`/recent homes one `Tab` away (alternative: `remember_last`).
- **`overlap_policy`** (default: `warn_allow_second`): Refuse same-task duplicates and warn in the Flag Card while allowing a second inquiry if confirmed (alternative: `hard_refuse`).
- **`update_glossary_bank_row`** (memory, default: `true`): Corrects the two-edit claim in `glossary:bank-row` to include `bob bank flag`.
- **`add_flagged_bank_row_decision`** (memory, default: `false`): Optional new `decisions:flagged-bank-rows-link-to-flag-tasks` strand carved out per policy.

### Code Verification Deltas Captured in the Plan

- `execute_ack` (`src/native/bank/cli.rs`) does not take the vault maintenance lock; because `bob bank flag` edits both bank statements and task homes, Phase 2 explicitly acquires `ob::acquire_lock_waiting` (5s bounded wait) before `write_staged_files_guarded`.
- `182-reload-history.js` lives in `bob-navigation-hotkeys` and already guards external disk reloads globally; `192-bank-row-guard.js` lives in `task-status-cycler` and checks `version >= 2` (compatible with `api.bank` v3).
- `bob-navigation-hotkeys`'s capture-phase `Alt+F` listener (`540-plugin-decay-picker-and-cancel.js`) only runs in Vim Normal mode, so Phase 4 pairs it with a bank-note fallback in `bob-ledger-tools` for Visual/Insert/non-Vim and `bank.md` Reading focus.
- Added `report::Navigation.flagged` and fixed `output::print_list`'s `waiting == 0` early return in Phase 1 so Month Cards and `bob bank list -F` work when all rows are acknowledged.
