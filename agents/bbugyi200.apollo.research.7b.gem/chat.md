# Chat History - ace-run (research.7b.gem)

- **TIMESTAMP:** 2026-12-02 07:51:06 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7b.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261202_071317.md`

## Prompt

%id(gem, clan=research.7b)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.7b.cdx`, `research.7b.cld`, `research.7b.grk`, `research.7b.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

The capture panel is way too slow. I would like to make it faster.

- In particular, completion (e.g. of tasks when using `+` or of task types when using
  `#` or `=`, for example) and preview (of the new tasks / task links that will be
  added, for example) is much slower than it needs to be.
- As a part of this change, we should add an excellent decision memory that helps make
  sure that future agents keep performance in mind when working on the capture panel.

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

Research is complete, registered as a SASE artifact, and declared for commit in the research repository.

### Report & Artifact
- **Report:** [capture_panel_performance__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/research/202612/capture_panel_performance__gem.md)
- **Registered Artifact Label:** `research:202612/capture_panel_performance__gem.md`
- **Artifact ID / Ref:** `explicit:00e71fbcb12ce455f7756833` (`file:explicit:00e71fbcb12ce455f7756833`)
- **Stored Snapshot:** [capture_panel_performance__gem-06935bbf7097.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261202071322/capture_panel_performance__gem-06935bbf7097.md)
- **Finalizer Declaration:** Submitted (`commit` for `sdd:research`).

### Key Empirical Findings
Subprocess spawning is **not** the primary bottleneck (`bob` spawns and returns warm JSON in **6.8–11.8 ms** on Bryan's M1 MacBook Pro). Production `OSSignpost` traces (911 events) paired with controlled Mac benchmarks and Linux `strace`/`gdb` profiling pinpoint **seven root causes** across both `bob-cli` and `bob-mac-capture`:

1. **Post-commit drawer cache deletion + unconditional `capture-parse` rebuild (`bob-cli`):** Every capture commit deletes the drawer catalog cache file (`src/native/capture/commit.rs:92`), forcing a **5,981-file / 2.75 s** scan on the next keystroke — causing a **7.4 s typing livelock** (17 consecutive `SIGTERM`-cancelled parses) during active typing.
2. **$O(L^2)$ mention scanning in `capture --dry-run` (`bob-cli`):** Previews on `@bob new` (**985 ms**) and `@sase new` (**1,639 ms**) run `plan_mention_mirrors` whenever the existing note contains `#^` anywhere (even when the draft adds none), and `comment_spans` re-scans from line 0 on every task line (`src/native/task_relations/mentions.rs:129,348`).
3. **Uncached 686-file root-area scans in task-link previews (`bob-cli`):** `@bob:speed-up-capture` takes **236 ms** (**2,269 vault opens**) due to repeated uncached `scan_root_areas` via `Catalog::load`, full-vault `NoteCatalog::walk`, and redundant `CloseVault` builds.
4. **Uncached ~6,000-file scanners & 2.75 MB payloads in `capture-complete` / `capture-related` (`bob-cli`):**
   - `+`, `:`, `/`, and `@` take **134–201 ms** because `capture_link_tasks` calls `scan_capture_targets` (statting 6,265 files and reading ~250 `Record` notes) only to discard `Record` and `Notebook` rows.
   - `&`, `*`, `!`, `~`, `((`, and `[[` bypass `vault_cache` completely (**250–837 ms**, **6,100–7,500 opens**, up to **2.75 MB / 5,701 rows** including ~5,100 closed `done/` tasks).
   - `capture-related` takes **267–549 ms** (**13,564 `statx`**), regressing **5×–11× past its 50 ms reopen gate** in `decisions:similar-tasks-are-a-settled-heads-up`.
5. **60–90 ms `@MainActor` SwiftUI rebuild on every `parse` (`bob-mac-capture`):** `CapturePanelModel` (26,827 lines, 94 `@Published` properties) blocks `@MainActor` during `applyParse`, turning even a **10 ms** `#`/`=` `bob` call into **64–71 ms** and delaying preview start.
6. **Alias double-debounce + duplicate `captureComplete` + missing warm caches (`bob-mac-capture`):** `applyNativeRewrite` calls `scheduleAnalysis` without `debounceNanoseconds: 0` (`CapturePanelModel.swift:23130`), inserting a **125–144 ms** gap after `/` → `#` (~200–260 ms total warm). Fast typing into pickers fires a second unfiltered `captureComplete`, and `#`/`=#` and `+`/`:`/`/` lack the app-memory warm caches `@` and `//` already have.
7. **Show-time layout cost & hidden `refs-refresh` storms (`bob-mac-capture`):** `panel-order` costs **186 ms p50 (303 ms max)** on hotkey show, and `RefsLibrary.handleWatcherChange()` runs a **1.90–2.50 s** `bob ref list` + Spotlight sweep even while the Refs panel is hidden.

### Plan Critique & Called-Out Adjustments
The goal is well-motivated, with four justified adjustments documented in [capture_panel_performance__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/research/202612/capture_panel_performance__gem.md):

1. **Broaden scope beyond `+`/`#`/`=` + preview** to the entire capture hot loop (`capture-parse` post-commit livelock, `&`/`*`/`!`/`~`/`((`/`[[`, `capture-related`, `panel-order`, hidden `refs-refresh`).
2. **Coordinate changes across both `bob-cli` and `bob-mac-capture`** — fixing only one repo leaves 130–1,640 ms stalls in the other.
3. **Upgrade the decision memory into hard p95 budgets + structural invariants paired with mechanical CI guardrails:** Prose guidance alone decays (as `decisions:similar-tasks-are-a-settled-heads-up`'s 10× regression shows). Add `decisions:capture-panel-stays-within-latency-budgets` alongside CI read/scan-count tests (extending `FULL_ROOT_SCAN_COUNT` / `THEME_CATALOG_LOADS` / `catalog_walks`), 1,000-line-note tests, and per-context Mac signposts.
4. **Defer a persistent daemon (`bob capture-serve`) behind a measured post-fix gate** rather than building one first, preserving `decisions:mac-capture-is-a-thin-client` and avoiding cache-coherence and resident-RAM overhead on the 8 GB M1 MacBook.

### Recommended Solution
- **Root-cause fixes across both repos (zero breaking contract changes):** Patch drawer/relation caches on commit instead of deleting and load drawers lazily in `capture-parse`; make mention scanning $O(L)$ and edit-scoped; cache/scope root-area scans and deduplicate preview catalog reads; use task-only read-only targets for `+`/`:`/`/` and `vault_cache` for `&`/`*`/`!`/`~`/`((`/`[[` and `capture-related`; split hot SwiftUI state off the 94-`@Published` monolith, pass `0 ms` debounce after native rewrite, mark `RefsLibrary` dirty while hidden, and slim `panel-order`. Ship `decisions:capture-panel-stays-within-latency-budgets` with CI guardrails in the same effort.
- **Warm thin-client snapshots & bounded payloads:** Extend `NoteGotoSnapshotStore`'s stale-while-revalidate caching to `#`/`=#` and open tasks (`+`/`:`/`/`) for **< 16 ms** picker opens; default `&`/`~`/`((` to open tasks first (~250 KB vs 2.75 MB) with lazy closed-history opt-in.
- **Conditional daemon gate:** Re-measure Mac `OSSignpost` p95 after the above; only introduce a stdio `bob capture-serve` worker (amending `decisions:mac-capture-is-a-thin-client`) if measured p95 still misses the budgets.
