# Chat History - ace-run (research.7a.plan--plan)

- **TIMESTAMP:** 2026-12-19 10:21:46 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7a.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261219_092528.md`

**Plan:** /home/bryan/.sase/plans/202612/bob_snippets_obsidian.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_snippets_obsidian.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md][1] | Consolidated critique, architecture, Tab precedence, Prose Guard, and UX design for bob-snippets. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md
> <!-- sase:links:end -->
> # Plan: `bob-snippets` — Snipstop Snippets in Obsidian
> ## Goal & Provenance
> Implement `~/bob/bob.md#^snipstop-snippets-obsidian` by shipping **`bob-snippets`**, a

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7a) %m:@xlarge
%wait:research.7a.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7a.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^snipstop-snippets-obsidian task in the ~/bob/bob.md file. I want you
to lead the design on this one. Make sure you design this feature so it is intuitive,
reliable, and (last but not least) beautiful!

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

Staged the validated **`epic`** plan for `^snipstop-snippets-obsidian` (**Ship `bob-snippets` for Snipstop snippets in Obsidian**, derived from `research:202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md` via audited snapshot `file:explicit:3f3985a09cc382fdb68744ee`, staged ref `5c2ebea6-8773-45f2-8329-fb516f61a300`).

### Plan Summary

- **Baseline architecture:** Standalone desktop-only plugin `bob-snippets` (`isDesktopOnly: true`) in `bob-plugins`, backed by async strict-validated UTF-16 JSON snapshots (`snipstop check --scope obsidian --strict --json` + `snipstop export --scope obsidian --format json --offsets utf16`), `Prec.high` `Tab`/`Shift-Tab` below `bob-ledger-tools`'s untouched `Prec.highest`, AST + lexical + Bank Month Row Prose Guard, Vim-aware two-stage `Esc`/`Ctrl+[` with 1-char stepback grace, zero-shift tabstop decorations + idle-hidden status pill, fixed 5-row Snippet Picker with plain-DOM preview well (`decisions:q-and-ctrl-bracket-mirror-esc`), frozen `api.snippets` v1 seam, and zero `snipstop` CLI edits in v1.
- **Verified codebase constraints folded into the plan:**
  - Confirmed `bob-ledger-tools` `Prec.highest` `Tab` binding (`170-plugin-lifecycle.js:163`), `hasSingleCursor` returning `false` on non-empty selections (`300-plugin-vim-and-snippets.js:336–348`), and `bankExpansionGuardTripped` (`241k-plugin-bank-actions.js:823`).
  - Confirmed `bob-plugins/package.json` includes only `@codemirror/state` and `@codemirror/view` in `devDependencies`; `010-load.js` defensively loads `@codemirror/language` and `@codemirror/commands`/`@codemirror/history` with test injection.
  - Confirmed `scripts/docs-inventory.mjs` requires static literal `addCommand` ids/names, `PURPOSES`/`PAGE_DESCRIPTIONS` entries, and generated doc markers, plus updating `bob-plugins/README.md` (`twelve` → `thirteen`) and keeping `scripts/plugin-bundle-budgets.json` updated from Phase 1 onward.
  - Confirmed `snipstop/fixtures/golden_vectors.json` tests raw `advance()` while interactive `Tab` needs `advanceForEditor()`, so `030-session.js` implements both.
  - Confirmed `bob plugins sync` gates on `chezmoi`'s `plugins.sync`, warns on missing `~/bob/.gitignore` and `~/bob/.obsidian/community-plugins.json`, and requires `chezmoi update -a --force` after `chezmoi` commits land.

### Phases

1. **`core-engine`** (`medium`) — Scaffold `plugins/bob-snippets/`, vendor `snipstop/fixtures/golden_vectors.json`, implement catalog/session/Prose Guard/async strict store, unit + golden-vector tests, initial bundle budget, and generated docs inventory.
2. **`cm6-editor-and-pill`** (`medium`, depends on `core-engine`) — CodeMirror 6 `Prec.high` extension, Vim two-stage `Esc` + 1-char grace, `O(1)` idle `StateField`, zero-shift tabstop decorations, shimmer, status-bar pill, and CM6 + `bob-ledger-tools` coexistence tests.
3. **`picker-settings-api`** (`medium`, depends on `cm6-editor-and-pill`) — Fixed 5-row Snippet Picker modal, plain-DOM preview well, `q`/`Ctrl+[`/`Esc` parity, toggleable `Ctrl+G S`/`R` Scope leader, Settings tab, literal palette commands, frozen `api.snippets` v1, and unit tests.
4. **`obsidian-e2e`** (`medium`, depends on `picker-settings-api`) — Headless real-Obsidian CDP E2E suite (`Source` & `Live Preview`, `vimMode` on/off, `@replit/codemirror-vim` `${1:default}` selection probe, `bob-ledger-tools` & `bob-emoji` coexistence, Picker/`Ctrl+G S`) + `npm run smoke:obsidian`.
5. **`docs-and-rollout`** (`small`, depends on `obsidian-e2e`) — Final `bob-plugins` docs + `npm run docs:check`, `chezmoi` `plugins.sync`, `~/bob/.gitignore` + `community-plugins.json`, `bob plugins sync` rollout, and optional memory strand if accepted.

### Embedded Plan Decisions (5)

1. **`english_word_direct_tab`** *(default: `follow_snipstop`)* — Honor `snipstop`'s `direct_tab` with empty local denylist and 1-step Undo vs. pre-seeding the 12 common English words vs. suffix-and-allowlist mode.
2. **`ctrl_g_leader`** *(default: `enabled`)* — Enable the conflict-free `Ctrl+G S`/`R` leader by default (excluding Visual mode/modals) vs. command-palette-only until toggled on.
3. **`em_dash_coexistence`** *(default: `coexist`)* — Keep `bob-ledger-tools` lone `-` → `— ` alongside `bob-snippets` attached `word--` → `word—` vs. pre-seeding `--` into `directTabDenylist`.
4. **`reload_failure_policy`** *(default: `retain_and_fallback`)* — Keep last-good snapshot marked `Stale` on reload failure + built-in `--` → `—` when CLI is missing vs. clearing on failure.
5. **`record_obsidian_decision`** *(memory toggle, default: `false`)* — Whether to create `sase/memory/decisions/obsidian-snippets-use-warm-snipstop-snapshots.md` in `bob-cli` (defaults off so companion strands remain tracked under `~/bob/sase.md#^snipstop-decisions`).
