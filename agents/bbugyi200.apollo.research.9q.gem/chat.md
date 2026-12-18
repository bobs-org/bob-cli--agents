# Chat History - ace-run (research.9q.gem)

- **TIMESTAMP:** 2026-12-18 13:30:28 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9q.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_131030.md`

## Prompt

%id(gem, clan=research.9q)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.9q.cdx`, `research.9q.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^automatic-task-type-expansion task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I have completed independent research and design analysis for `^automatic-task-type-expansion` (including frame-by-frame and WebVTT keystroke inspection of `~/bob/vid/20261218_095201.mp4`, live `~/.config/bob/config.yml` and `bob types list` inspection, and full audits of `bob-cli`, `bob-plugins`, and `bob-mac-capture`).

### Report & Registered Artifact

- **Report:** [obsidian_automatic_task_type_expansion__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/obsidian_automatic_task_type_expansion__gem.md)
- **SASE artifact:** `explicit:ae8f7fbb3241374cf03404ba` (`research:202612/obsidian_automatic_task_type_expansion__gem.md`)
- **Stored snapshot:** [obsidian_automatic_task_type_expansion__gem-37c812c2976a.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261218131034/obsidian_automatic_task_type_expansion__gem-37c812c2976a.md)

### Summary of Findings & Critique

- **Verdict — Strong Yes (and exposes 5 root-cause bugs today):** On your live 9-type catalog (`BUILD`, `CHORE` [`c`], `CLEAN` [`l`], `FIX`, `MEET`, `PLAN`, `READ`, `TEST`, `WRITE`), **6 of 9 single-letter queries** (`b`, `l`, `f`, `m`, `r`, `t`) currently leave `Use default` selected at row 0 on `sase.md` because `fuzzyMatchesText` matches detail prose (`"use default BUILD from dev"`, `"Today"`, `"Recent"`), there is no tiered ranking, `bob-ledger-tools` strips `themes[].accelerator` when decoding `bob themes list -a -f json`, pills show no accelerator cues, and unconfigured `L`/`C`/`CL — New type` rows still appear despite a closed `types:` vocabulary.
- **Requiring `Enter` is the right call:** Instant one-key commit would hide the live Pomodoro link-relocation preview, endanger counted/linked batches, behave inconsistently on multi-char prefixes, and risk leaking a habitual `Enter` into the editor behind the closed modal.
- **Key Requirement Adjustments Called Out:**
  1. **Canonical `CLEAN` in the input (not literal `#CLEAN`), plus tolerant leading `#` stripping:** Matches the selector's pills and `taskCardThemeCanonicalName`, while still letting `#l` expand cleanly if typed out of Mac Capture habit.
  2. **Expand both claimed `capture.type_accelerators` and unique configured prefixes:** Full Capture parity across all 9 types (`decisions:capture-expands-unique-type-prefixes`, `decisions:type-accelerators-claim-one-letter`, `decisions:theme-hide-is-recent-only`).
  3. **Shadow-literal overtype + seamless redirect (`c` → `CHORE` → `cl` → `CLEAN`):** Absorbs full-word typing (`build`, `fix`, `chore`), redirects cleanly across claimed letters (`cl` → `CLEAN`, matching your `00:08.4` screencast gesture), un-expands cleanly on literal misses (`lx` instead of `CLEANx`), and peels back in one `Backspace` with suppression.
  4. **Identity-only tiered ranking + closed-vocabulary `New type` cleanup:** Fixes non-expanded queries (ambiguous prefixes, post-peel state, pastes, unconfigured vaults) and removes bogus `L`/`C`/`CL — New type` rows when `types:` is configured.
  5. **Scoped to Task Card Type stage (`Space` → `t`) for v1:** Reusable helpers on `api.themes` enable an easy Phase 2 for Property Card `task_type`, while Pomodoro pickers (Today-entry collisions + composite `+` / `=split`) stay a separate Phase 3 and Themes Manager stays out of scope.

### Recommended Solution

Implement **Armed Canonical Expansion with Shadow-Literal Overtype/Redirect (Option A4)** backed by **cached `bob types list -a -f json` + a pure JS mirror in `bob-ledger-tools` pinned to `bob-cli` via `pomodoro_themes/vectors.json` (Option B1)**:

- **Zero `bob-cli` JSON breaking change** (works day 1 on your installed `bob`, which already returns `configured_themes[]`, `themes[].hidden`, and active `themes[].accelerator`), plus persisted last-good cache in `bob-ledger-tools` so cold starts and mobile start warm.
- **0 ms synchronous keystroke state machine** in a new `bob-navigation-hotkeys` fragment (`315a-task-card-theme-expansion.js`, keeping all fragments under the 1000-line cap).
- **Cohesive, Mac-Capture-aligned visual craft:** In-pill accelerator underlines (`B̲UILD`, `C̲HORE`, `C L̲EAN`), a hue-tinted armed search bar with quiet `l → ⌫` cue and reduced-motion-safe 160 ms confirmation pulse, dynamic `↵ Apply CLEAN · ⌫ Undo expansion` footer hints, and immediate live-link consequence preview before `Enter`.
