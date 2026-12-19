# Chat History - ace-run (research.9u.plan--plan)

- **TIMESTAMP:** 2026-12-18 22:01:28 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9u.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_210930.md`

**Plan:** /home/bryan/.sase/plans/202612/today_walk.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/today_walk.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/today_walk/today_walk__final.md][1] | Consolidated Today Walk (]t) design research, trade-off analysis, visual spec, and TW1-TW16 conformance vectors informing this epic |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/today_walk/today_walk__final.md
> <!-- sase:links:end -->
> # Today Walk (`]t`) in Obsidian
> Implement the **Today Walk (`t`)** bracket-walk family in Obsidian
> (`~/bob/bob.md#^today-walk`) based on the consolidated lead research report

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9u) %m:@xlarge
%wait:research.9u.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9u.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^today-walk task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I have authored, validated (`0 warnings`), and staged the **Today Walk (`]t`)** epic implementation plan derived from `research:202612/today_walk/today_walk__final.md` (`staged_ref: 27e48180-c256-4c50-8dc1-92088c2f4c24`).

### Plan Summary (`tier: epic`)

- **Phase 1 — `today-walk-queue-api` (`medium`):** Enrich `bob-ledger-tools`'s `todayCache` with pre-sort open-entry spans (`endLine`), `hasSection`, unresolved counts, and synchronous budget summary; fix `rebuildTodayCache` / `rebuildSnoozedCache` so details-only changes schedule status-bar repaints; add `072-today-walk-model.js` (`todayWalkQueueFromTasks` with local O(N) task duplicate detection + metadata-cache/live-editor non-task duplicate-`^id` guards, avoiding `freshnessEnsureMemo()` on the 50 ms paint lane); expose memoized `api.todayWalk` v1 via a new `180a-plugin-today-walk.js` mixin; and add `TW1`–`TW6` oracle-parity tests against `bob plan -f json`.
- **Phase 2 — `today-walker-footer` (`medium`, depends on `today-walk-queue-api`):** Add `123a-today-walker-footer.js` (`todayWalkerFooterView` + DOM paint helpers), wire mode `"t"` into `122-walker-footer-host.js`, `121-freshness-footer-paint.js`, and `240-plugin-freshness-status.js` (including `onThemesChange` subscription and click routing to `repeat-next-bracket-walk`), add OKLCH `--bob-review-ink-l` hue contrast and crossfade rules in `bob-ledger-tools/styles.css`, and add footer unit tests.
- **Phase 3 — `today-walk-nav-and-selector` (`medium`, depends on `today-walk-queue-api`, `today-walker-footer`):** Add `bob-navigation-hotkeys` 5-tier origin/anchor-gap planner (`544a-today-walk-model.js`), Pomodoro-hue landing toast (`544b-today-walk-notice.js`), runtime mixin (`544c-plugin-today-walk.js` with `reviewWalkBusy()` entry guard, `findUniqueLinkPickerTargetLine` stale verification, and `]s` isolation), 4 commands, `[[ s t w n b ]]` selector (`walkMode` v8, calm active ink, attention restricted to `s`/`w`/`b`), `TW7`–`TW15` tests, and updates to existing 4-family / `walkMode` v7 tests.
- **Phase 4 — `today-walk-preview-docs-and-rollout` (`medium`, depends on `today-walk-nav-and-selector`):** Extend Chromium visual/contrast previews (`TW16`), bump plugin manifests and re-baseline `scripts/plugin-bundle-budgets.json` if `bob-ledger-tools` crosses its 27 KB remaining headroom, update `bob-plugins/docs/` and `bob-cli/docs/` (passing `npm run docs:check` and `just docs-check`), deploy via `bob plugins sync`, add `]t`/`[t`/`]T`/`[T` mappings in [obsidian_vimrc.md](file:///home/bryan/bob/obsidian_vimrc.md), and apply accepted SASE memory updates.

### Embedded Plan Decisions (5)

1. **`running_behavior`** (default: `running_entry`): Keep pure ledger order with cold forward `]t`/`]T` entering the running Pomodoro first vs. always starting at `entries[0]` (`pure_ledger`) vs. hoisting the running Pomodoro to the top (`hoist_running`).
2. **`daily_pomodoro_origin`** (default: `dive`): Open linked task / Pomodoro head directly from `## Pomodoros` vs. `step_past` vs. `ignore`.
3. **`memory_glossary_today_walk`** (default: `true`, `requested`): Create `glossary:today-walk` (requested on [bob.md](file:///home/bryan/bob/bob.md#L68-L75)) and run `sase memory init`.
4. **`memory_glossary_walker_footer`** (default: `true`, `corrects`): Update `glossary:walker-footer` for five bracket walks (`s`/`t`/`w`/`n`/`b`) and run `sase memory init`.
5. **`memory_decision_today_walk`** (default: `false`): Optionally author `decisions:today-walk-is-ledger-navigation` and run `sase memory init`.

### Codebase Constraints Incorporated

- **1,000-line fragment limits:** Kept edits to `290-plugin-today-and-location.js` (1,000 lines), `180-plugin-plan-and-ready.js` (982 lines), `121-freshness-footer-paint.js` (974 lines), and `700-exports.js` (1,000 lines) within limits via helper delegation and new dedicated mixin/export fragments (`180a-plugin-today-walk.js`, `398-today-walk-exports.js`, `762-today-walk-exports.js`).
- **Bundle budget headroom:** Flagged that `bob-ledger-tools/main.js` currently sits 27,022 bytes below its checked-in ceiling so Phase 4 explicitly checks and re-baselines per policy if needed.
- **Mounted plugin docs & test registration:** Scoped plugin doc edits to `bob-plugins/docs/` per [mounts.yml](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/docs/_meta/mounts.yml) and included explicit `package.json` `test:unit` registration plus updates to `test-navigation-bracket-mode-indicator.cjs`, `test-navigation-bracket-repeat.cjs`, and `test-navigation-period-links.cjs`.
