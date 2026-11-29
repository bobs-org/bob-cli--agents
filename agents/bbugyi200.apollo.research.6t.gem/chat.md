# Chat History - ace-run (research.6t.gem)

- **TIMESTAMP:** 2026-11-29 13:33:44 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6t.gem
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261129_131022.md`

## Prompt

%id(gem, clan=research.6t)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6t.cdx`, `research.6t.cld`, `research.6t.grk`, `research.6t.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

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

Research report written and registered:

- **Report:** [capture-fresh-and-migrated-directives\_\_gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/research/202611/capture-fresh-and-migrated-directives__gem.md)
- **Durable Artifact:** `explicit:a7d4b792a78001a85121aa79` (`research:202611/capture-fresh-and-migrated-directives__gem.md`)

### Verdict & Critique Summary

Migrating `s:<N>` → `%s<N>`, `z:<Z>` → `%z<Z>`, and `$<N>` → `%p<N>` alongside adding `%f` / `%f0` is a **strong architectural and UX upgrade**:

- **Completes the sigil taxonomy (`decisions:capture-sigils-say-where-what-how`)** by pulling the last three terminal-only "how" lexers into `directive.rs`, unlocking leading-edge placement (`%f Fix bug @dev`, `%s Call mom`, `%z1530 @job:email-dan`) and uniform `\%` escaping.
- **Fixes real footguns** — eliminates bash/zsh `$2` expansion and currency collisions (`Pay Bob $50`), while unshifted `\` → `%` in Bob Mac Capture makes `\f`, `\s`, `\p2`, and `\z1530` *faster* to type than `$2`, `s:1`, and `z:1530`.
- **Closes a major completion gap** — `s:` and `$` currently have no completion, and `CompletionContext::Snooze` is not yet wired into `bob-mac-capture`. Unifying them under `%` brings all four into one two-stage completion pipeline.

### Key Justified Adjustments Called Out in the Report

1. **Surface `%f`'s `next_interval: 1` cadence explicitly:** Keep `%f` (Fresh + Next `[*]`) and `%f0` (Fresh + Ready `[ ]`, P0), and display exact next-review dates in completion and preview — `%f` skips *today's* walk and enters `NEXT` *tomorrow* (`next_interval: 1`), whereas `%f0` skips `NEW` for `freshness.interval` days (3d / 7d) before `ROTTEN`. Record the opt-in human confirmation rule alongside `decisions:ready-is-freshness-gated` and `decisions:task-lanes-are-sticky`.
2. **Make bare `%p` default to `%p1`:** Preserves parity with bare `$` = `$1` and creates one universal numeric-default rule across `%c`, `%s`, and `%p` while still opening the Stage 2 P1–P4 picker at `%p|`. Reject `%p0` with a hint pointing to `%f0`.
3. **Retire `$<N>` selectively so prices (`$50`) work immediately:** Hard-retire `s:<N>` and `z:<Z>` with one-click `DiagnosticRewrite` quick-fixes; immediately release `$5+` and decimals (`$50`, `$19.99`) back to literal prose, keeping a retired quick-fix error only for `$` and `$1`–`$4` (configured range) — and update legacy `p:<N>` teaching copy to recommend `%p<N>` instead of `$<N>`.
4. **Recover colon muscle-memory typos:** Emit dedicated teaching diagnostics + `DiagnosticRewrite` fixes for `%s:2` → `%s2`, `%p:2` → `%p2`, and `%z:1530` → `%z1530`.
5. **Keep `%s0` valid for parity (omitted from default presets)** and reject zero-padded forms (`%s01`, `%p01`).
6. **Fix two pre-existing multi-directive parser bugs first:** `directive::resolve` currently misreports an incomplete/unknown second directive (`Buy milk %f %`) as `duplicate_capture_marker` for `%c`, and `SeenMarkers` in `editor_parse.rs` collapses all `SpanKind::Directive` spans into a single `clip` boolean.
7. **Reuse `bob-mac-capture`'s existing `CandidateContinuation` for two-stage completion:** Routing both Stage 1 (`%`) and Stage 2 (`%f`, `%s`, `%p`, `%z`) through unified `CompletionContext::Directive` with additive `menu_title`, `semantic_kind`, `group`, and `continuation` gives immediate compatibility across Mac Capture and shell completion (`nospace` chaining), followed by thin Swift polish (semantic palette tinting: green `%s`/`%z`, orange `%p`, teal `%f`/`%c`/`%n`/`%t`/`%l`; `Fresh · Next` / `Fresh · P0` preview pills).

### Two Quick Decisions to Confirm

1. **Confirm `%f` daily review cadence:** Does skipping *today's* walk and entering `NEXT` *tomorrow* (existing `next_interval: 1` behavior) match your expectation for `%f`, with `%f0` waiting `freshness.interval` days?
2. **Confirm `$` retirement behavior:** Do you prefer selective retirement (`$5+` immediately literal; `$` / `$1`–`$4` quick-fix teaching error during migration) or full day-one release of `$` to literal prose?
