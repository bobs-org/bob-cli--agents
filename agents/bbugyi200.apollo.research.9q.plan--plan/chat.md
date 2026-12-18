# Chat History - ace-run (research.9q.plan--plan)

- **TIMESTAMP:** 2026-12-18 14:07:25 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9q.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_131030.md`

**Plan:** /home/bryan/.sase/plans/202612/obsidian_task_type_expansion.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/obsidian_task_type_expansion.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md][1] | Consolidated design, catalog audit, and requirement adjustments for Obsidian Task Card Type-stage automatic expansion |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md
> <!-- sase:links:end -->
> # Plan: Automatic Task Type Expansion in Obsidian Task Card Type Stage
> Bring Bob's configured task-type shortcut contract (`capture.type_accelerators` plus
> unique configured-type prefixes) to Obsidian's **Task Card -> Type stage** (`Space` ->

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9q) %m:@xlarge
%wait:research.9q.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9q.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^automatic-task-type-expansion task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Staged the epic plan for automatic task-type expansion in Obsidian's **Task Card -> Type stage** (`Space` -> `t`), derived from `research:202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md` (read via snapshot `file:explicit:2b5a7dfb2147974519670abe`).

### Summary of the Staged Epic Plan

- **Tier:** `epic` (validated with 0 errors, 0 warnings; staged proposal ref `92d5a5f3-5d7b-4a16-9727-0c8c17eb14be`).
- **Phases:**
  1. `cli-type-expand-vectors` (`small`, `bob-cli`): Extract pure configured-type expansion and shortest-prefix/accelerator helpers from `src/native/capture_complete/auto_apply.rs` into `src/native/pomodoro_themes/type_expand.rs` (zero CLI/JSON schema changes), add the `type_expand` suite to `tests/fixtures/pomodoro_themes/vectors.json` and `src/native/pomodoro_themes/tests.rs`, and handle the optional memory decision strand.
  2. `ledger-tools-type-expand-api` (`medium`, `bob-plugins` -> `bob-ledger-tools`, depends on `cli-type-expand-vectors`): Sync both byte-identical `vectors.json` copies (`scripts/fixtures/pomodoro_themes/vectors.json` and `plugins/bob-ledger-tools/scripts/fixtures/pomodoro_themes/vectors.json`), preserve sanitized `accelerator` in `pomodoroThemesDecodeReport`, persist the last-good `bob themes list -a -f json` report in plugin data while keeping `apiThemesSnapshot()`'s direct `ListReport` shape, implement the vectors-pinned pure JS mirror in a new sibling fragment (`<= 1000` lines per fragment), expose additive `api.themes` v1 methods (`typeAccelerators`, `resolveTypeExpansion`, `acceleratorRange`), test, and deploy via `bob plugins sync`.
  3. `nav-task-card-type-expansion` (`medium`, `bob-plugins` -> `bob-navigation-hotkeys`, depends on `ledger-tools-type-expand-api`): Wire the Type-stage expansion state machine, single-pass identity ranker (`historyRows` with empty query + tiered identity ranking), closed-vocabulary `New type` gate, multi-task batch live-link consequence aggregation, in-pill `.bob-cnp-acc` underlines composed inside `.bob-cnp-hl`, hue-tinted armed search chrome, top-anchored modal class on `containerEl` + `modalEl`, W3C combobox/listbox ARIA attributes, `docs/task-card.md` updates, comprehensive state-machine/modal tests, and `bob plugins sync`.
- **Embedded Plan Decisions (5 total, memory decision last):**
  1. `input_expansion_mode` (default: `rewrite` vs `side_pill`)
  2. `closed_vocab_new_type` (default: `true`)
  3. `non_expanding_selection` (default: `first_row` vs `manual_arrow`)
  4. `top_anchor_modal` (default: `true`)
  5. `memory_decision_record` (`decisions:task-card-type-expands-configured-types`, default: `false`)
- **Codebase Verification Notes Captured in Plan:** Dual byte-identical `vectors.json` copies in `bob-plugins`, 1,000-line fragment ceilings in both `bob-ledger-tools` (`279-plugin-task-theme-api.js` at 986 lines; `279-plugin-pomodoro-themes.js` at 904 lines) and `bob-navigation-hotkeys` (`352-picker-task-card-theme-stage.js` at 974 lines), `apiThemesSnapshot()`'s direct `ListReport` return shape, `.modal-container` top-anchoring via `containerEl` + `modalEl`, and preserving existing `taskCardThemeStageItem` and `.bob-cnp-hl` test invariants.
- **Follow-ups (out of v1 scope):** Reusing Phase 2's `api.themes` helpers in Area/Project Property Card's `task_type` stage (`=` -> `task_type`); Pomodoro pickers and Themes Manager remain unchanged.
