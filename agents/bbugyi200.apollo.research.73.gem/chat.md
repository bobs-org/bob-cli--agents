# Chat History - ace-run (research.73.gem)

- **TIMESTAMP:** 2026-12-01 13:59:10 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.73.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_133127.md`

## Prompt

%id(gem, clan=research.73)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.73.cdx`, `research.73.cld`, `research.73.grk`, `research.73.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to have the capture panel's task type completion (triggered by typing `#`,
for example) start expanding (i.e. selecting the corresponding task type) after the
minimal number of characters have been typed to uniquely identify a particular
configured task type.

- See the ^type-cmpl-in-one-key task in the ~/bob/bob.md file for context.
- We should do something very similar for the `=` and `x=` capture syntaxes, both of
  which trigger task type completion (these should not insert a space after the task
  type name on expansion).
- This might require that we start disallowing custom pomodoro names, which are a
  historical artifact anyway (i.e. an old architecture choice that I was too afraid to
  fully migrate away from at the time, but I'm ready now).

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

Completed independent research and wrote the full report to [capture_type_prefix_expansion__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_19/sase/repos/research/202612/capture_type_prefix_expansion__gem.md), registered as SASE artifact `explicit:ce6ecdddd84f7a1245c9358f` (`research:202612/capture_type_prefix_expansion__gem.md`).

### Verdict & Summary

- **Good idea? Yes — with targeted refinements.** Every one of your 7 configured `types:` (`BUILD`, `CHORE`, `FIX`, `MEET`, `PLAN`, `READ`, `WRITE`) has a unique 1-character prefix, and across **738 Pomodoros in the last 36 days (2026-10-28..2026-12-01)** you had **0** custom Pomodoro names and **0** `plan.inventory_labels` (last custom name: 2026-10-19; last inventory label: 2026-09-29; 3 composites).
- **Disallowing custom Pomodoro names is structurally coupled with eager `=` / `x=` expansion** (otherwise `=foo` turns into `=fixoo` and `=f` silently creates `- [ ] (..) — F`). Enforce `type_not_configured` strictly on **writes/creation/naming when `types:` is configured** across `bob-cli` and `bob-plugins`, while preserving read-only historical support (265 historical entries), unconfigured vaults, component-validated composites (`BUILD + FIX`), and `bob gcal sync` (`MEET`). Retire commit-time prefix fallback in `select_named` when `types:` is configured (strict exact match like `#<type>`, flagged `!` per `decisions:bob-cli-releases-ride-a-daily-train`).
- **Recommended architecture (Option 2): `bob capture-rewrite --cursor --expand-types` + Mac Capture's `CaptureTypeAheadHold`.**
  - Runs un-debounced (~10.5 ms median vs 70–160 ms debounced `capture-complete`), reads only `config.yml` (zero vault scan), reuses `capture_language::completion::completion_field_at_with` (preserving `decisions:mac-capture-is-a-thin-client`), chains cleanly with `CaptureTypeAheadHold` for fast chords (`=f2`, `x=f-0930`, `\f`, `Buy milk /f`), and stays 100% version-skew safe via the opt-in `--expand-types` flag (`GRAMMAR_REVISION` 40 → 41).
- **Key requirement adjustments called out in the report (A1–A10):**
  1. **Strict prefix-only matching** (never substring — avoids `capture-complete`'s `#o` → `CHORE` match).
  2. **Reserved clock-tag competition** (`#off`, `#on`, `#offclock`, `#off-clock`, `#untracked`) in `#<type>` only.
  3. **Preserve `capture.type_leads`** (5/7 types = 84% of usage) via 2 native undo edits + **2-step Backspace** (`deleteTypeLeadInEditableTextView` peels `"Fix "` → `#fix `, 2nd Backspace reverts `#fix ` → `#` and reopens completion).
  4. **Generalize Backspace revert to trigger minus 1 char** (`#` for `#f`; `#bu` for multi-char `#bui` so filtered menus reopen without re-expansion loops).
  5. **Muscle-memory assists:** consume 1 untouched immediate `Tab` (prevents `applyTabEditorAssist` focus loss); absorb remaining suffix letters on `=`/`x=`/`@r:id#` **only** (never letters on `#<type>`, where prose starts immediately; absorb at most 1 redundant `Space` on trailing-space `#<type>`).
  6. **Static config uniqueness** (immune to `=f`'s child-task-link match on `CHORE` and `x=fix`'s running-session filter); Backspace reverts `=f` → bare `=` (no hijacking menu), `=#f` → `=#` (reopens menu), `x=f` → `x=` (reopens menu).
  7. **Trailing `#<type>` (`Buy milk #f` → `Buy milk #fix`)** omits trailing space and keeps completion closed; **quoted (`#"`, `=#"`, `x=#"`), escaped (`\#`), template (`%t`), paste, and mid-token edits** never auto-expand (preserving `=#"BUILD + FIX"` composites).
  8. **Extend to `@route:id#` / `@route:id=`** (`PomodoroName`) and narrow `\` / `/` alias holds; **exclude** `=/` and `=*`.
