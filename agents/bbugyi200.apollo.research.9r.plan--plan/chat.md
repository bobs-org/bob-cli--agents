# Chat History - ace-run (research.9r.plan--plan)

- **TIMESTAMP:** 2026-12-18 16:08:12 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9r.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_150403.md`

**Plan:** /home/bryan/.sase/plans/202612/choice_field_rules_and_root_albums.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/choice_field_rules_and_root_albums.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md][1] | Consolidated design and architecture report for choice-field rules, FieldKind::Area, root albums, cross-surface UX, and vault migrations. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md
> <!-- sase:links:end -->
> # Choice-Field Rules and Root Albums
> Implements the software, UX, test, probe, documentation, and memory work for
> `~/bob/bob.md#^choice-field-rules` and `~/bob/bob.md#^root-albums` across `bob-cli`,

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9r) %m:@xlarge
%wait:research.9r.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9r.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^choice-field-rules and the ^root-albums tasks in the ~/bob/bob.md
file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Staged the **Choice-Field Rules and Root Albums** epic proposal derived from `research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md` (read via `file:explicit:fdfbd8923bcd28a639315637`).

### Epic Structure (8 Phases)

1. **`choice-rules-schema-eval`** (`medium`, `bob-cli`) — Schema parsing (`rules: { set, require }`, `always_sets`), static invariants, `editor_coverage` parity, pure `records/rules.rs` evaluator, and integration into `records/plan.rs`, `update_batch.rs`, `check.rs`, and `show.rs`.
2. **`choice-rules-capture-and-album-ops`** (`medium`, `bob-cli`, depends on 1) — Backward-compatible `CaptureRecordField` (`source: "rule"`, additive `rule_by`), hypothetical choice evaluation in `capture_complete/records.rs`, `albums/update/` `choice.add|set` & `field.add|set` support with referential guards and dry-run impact counts, shared album capability list (`album_choice_rules_v1`), and `scripts/dev/bench_capture` check.
3. **`root-albums-area-field-and-identity`** (`medium`, `bob-cli`, depends on 2) — `FieldKind::Area` (`values: area`) with lazy `AreaGraph` + `!is_inbox_note` validation, exact `root.md` parent invariants across `AlbumRegistry::from_snapshot` and `resolve_route_head`, `bob albums create root <stem>`, `root_album_area_locked`, and hierarchical capture + shell completion.
4. **`root-albums-walk-slices-and-probes`** (`medium`, `bob-cli`, depends on 3) — `walk_by: false` + automatic `AreaGraph`-ordered `area` walk, per-area JSON `slices[]`, Root group + `-a/--area` (`Kind::AreaNote`) in `bob albums list`, `album_area_field_v1` / `root_albums_v1` capabilities, and `choice-field-rules` / `root-albums` probes in `scripts/dev/bob-host-currency`.
5. **`plugins-schema-and-record-cards`** (`medium`, `bob-plugins`, depends on 4) — Capability-gated Schema Card rule pills, inline `When selected` rule builder (`r` / Add Choice `always_sets`), `area` kind and `walk_by` controls; Record Card 1-digit life-area picker, rule glosses, atomic cascade/Undo, locked-row jump, inline `require` stage, and `area` walk groups + area-hued rail pill; deployed via `bob plugins sync`.
6. **`plugins-area-cabinet-and-docs`** (`medium`, `bob-plugins`, depends on 5) — Render-time `🌳 ROOT` slice rows in Area Card Albums cabinets (including zero-owned areas), Root Card `Branches` verification, `bob-choice-rules-root-albums-v1` bundle marker, plugin docs updates, and `bob plugins sync`.
7. **`mac-capture-rules-and-area-ui`** (`medium`, `bob-mac-capture`, depends on 4; parallel with 5–6) — Tolerant `CaptureCore` decoding of `rule_by` and area candidate metadata, `RecordCardView` presentation, fixtures/tests, latency verification (`Scripts/capture-perf-report`), `Scripts/macos-ci-check`, and exact-SHA macOS CI watch.
8. **`cli-docs-and-memory`** (`small`, `bob-cli`, depends on 4, 6, 7) — Updates to `docs/records.md`, `docs/capture.md`, and `docs/areas.md`, approved memory edits via `/sase_memory_write` + `sase memory init`, and `just docs-gen` / `just docs-check`.

### Embedded Plan Decisions (5)

- **`area_field_root_only`** (default: `strict_root_only`) — Exclude inboxes and restrict `values: area` to root albums in v1.
- **`root_album_area_tracks`** (default: `choices_only_tracks`) — Keep `tracks:` Choices-only rather than minting `<album>/tracks/area/*.md` pages.
- **`memory_glossary_root_album`** (`glossary:root-album`, default: `false`) — Add the new `root album` glossary strand (listed in `~/bob/bob.md#^root-albums`).
- **`memory_glossary_album_note`** (`glossary:album-note`, default: `true`) — Correct `glossary:album-note`'s `parent` sentence once vault-root parents land.
- **`memory_decision_records`** (`decisions:album-choice-field-rules`, `decisions:root-albums-hang-from-vault-root`, default: `false`) — Optional decision records proposed by the report.

### Post-Rollout Follow-Up

Live vault migrations (`~/bob/sase_blog_zettel.md`, `~/bob/question.md`, and `~/bob/podcasts.md`, carrying the two migration-specific defaults for `question.md`'s `topic` requiredness and `podcasts/ted_radio_hour.md`'s target area) are split into a post-rollout follow-up gated by `scripts/dev/bob-host-currency --probe choice-field-rules --probe root-albums --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1` so older `bob` binaries on `apollo`, `athena`, and Mac never see unsupported schema keys first.

`sase final context -f json` confirmed no commit declaration is required (`submission_required: false`, `unscanned_writes: []`, `staged_ref: 32631501-3139-4232-bf61-e8fe3b6a5b3b`).
