# Chat History - ace-run (research.6v.gem)

- **TIMESTAMP:** 2026-11-30 08:07:30 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6v.gem
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261130_074019.md`

## Prompt

%id(gem, clan=research.6v)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6v.cdx`, `research.6v.cld`, `research.6v.grk`, `research.6v.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Bob operations in Obsidian have been running particularlly slowly on my macbook lately.
Can you do some research with the goal of helping me speed up bob operations in
Obsidian? End your analysis with a ranked list of optimizations that you think I should
consider making. 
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

I completed an independent performance investigation across `bob-cli`, `bob-plugins`, `bob-mac-capture`, `chezmoi` macOS automation, and the synced `~/bob` vault.

### Research Report & Registered Snapshot
- **Report:** [obsidian_bob_macos_performance__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/research/202611/obsidian_bob_macos_performance__gem.md) (`research:202611/obsidian_bob_macos_performance__gem.md`)
- **Registered SASE Artifact:** `file:explicit:06057f956e90a28a25e14056` ([stored snapshot](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130074024/obsidian_bob_macos_performance__gem-a785b69a6647.md))

---

### Why Bob in Obsidian Slowed Down on Your MacBook *Lately*

1. **Massive recent `bob-plugins` growth + a Nov 28 document-wide `MutationObserver`.** Over the last 60 days, `bob-plugins` grew by `+461,584` insertions (`+401,997` in November across 847 commits) to **17.35 MB of unminified custom JS** (`22.14 MB` total with third-party plugins), **102 CodeMirror 6 extensions** (`86 ViewPlugin`s + `16 StateField`s; 46 in `bob-ledger-tools` alone), **32 Markdown post-processors**, **102 event listeners in `bob-ledger-tools`**, and **6 `MutationObserver`s** — including a Nov 28, 2026 global observer on `document.documentElement` ([240wg-plugin-cabinet-absorb-editor.js](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins/plugins/bob-ledger-tools/src/240wg-plugin-cabinet-absorb-editor.js#L454-L479)) that synchronously traverses the whole Obsidian DOM with `document.querySelector(...)` on every DOM mutation anywhere in the app.
2. **`DATE=gdate` spawns 210 external `gdate` child processes in `bob projects list` + 2×–3× uncached full-vault scans across `bob-cli`.**
   - `chezmoi` exports `DATE="gdate"` on macOS ([dot_profile](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/chezmoi/home/dot_profile#L141)); `bob_env::current_datetime()` ([env.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/src/native/env.rs#L483-L496)) shells out to `gdate` and re-parses `config.yml` on every call, and `parse_project()` ([scan.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/src/native/projects/scan.rs#L139)) calls it inside the per-project loop (**210 child spawns / `4,621` `execve`s** per `bob projects list`). Unsetting `DATE` alone cut Linux `bob projects list` from **770 ms → 350 ms**; on macOS with Homebrew `gdate` + AMFI/XProtect it saves ~1–3 s per call.
   - Almost every `bob` subcommand called by Obsidian/Mac Capture re-scans **6,000–20,000 vault files** uncached and mostly single-threaded (on Linux `apollo`, warm page cache — 2.5×–5× slower on macOS APFS): `bob props show bob.md` (**1,457 ms**, **18,882 opens = 3× vault**), `bob ref list` (**865–1,241 ms**, **19,988 opens = 3× vault**), `bob plan` (**750–858 ms**, **15,474 opens = 2× vault, incl. 2,382 `_generated/` opens**), `bob walks` (**890–1,031 ms**, **8,107 opens incl. 1,211 `_generated/`**), `bob stats show -a` (**470–569 ms**, **6,757 opens**, `523 KB` JSON). By contrast, `bob logs list` has an XDG mtime cache ([log_history/scan.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/src/native/log_history/scan.rs#L1-L110)) and drops from **6,234 ms → 70 ms (89× speedup)**.
3. **macOS-only polling, lock contention, and unfiltered vault indexing.**
   - Mac-only `com.bbugyi.bob-vault-sync` ([plist](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/chezmoi/home/Library/LaunchAgents/com.bbugyi.bob-vault-sync.plist)) runs `bob vault-sync -q` **every 15 s** (vs. Linux's `inotifywait`) on a **2.3 GB `.git` repo** (`3,495` loose objects / `109 MiB`, `31` packs), holding `bob_sync.lock` across `git status` and network `git ls-remote` (`899 ms` on wired Linux, `1–2+ s` on Mac Wi-Fi) — stalling Obsidian `bob` writes (`LOCK_WAIT = 3s`).
   - Mac-only `bob tick` (`*/5 * * * *`) and `bob-mac-capture` `FSEvents` (`bob walks` every `2 s` visible / `10 s` hidden) pile concurrent scans onto every Obsidian save.
   - `~/bob/.obsidian/app.json` has **no `userIgnoreFilters`**, indexing `10,174` files (`4.7 GB`, incl. `old_lib/` `1.4 GB`, `lib/` `839 MB`, `_generated/` `1,131 .md`, `2023–2025/` `2,442 .md`). Obsidian Tasks/Dataview/Metadata Menu also index `done/` (**4,067 archived tasks = 67% of all tasks** vs. `612` active open tasks), deprecated `bob-copy-chips` (`174.5 KB`) is still enabled alongside `bob-chips`, and `obsidian-linter` runs `lintOnSave: true` for a single rule.

---

### Ranked List of Optimizations

| Rank | Optimization | Layer | Effort | Impact |
|---:|---|---|---|---|
| **1** | Fix `DATE=gdate` subprocess storm (`env.rs:483-496`), cache `configured_timezone()` in `OnceLock`, and hoist `today` out of `parse_project()` (`projects/scan.rs:139`) | `bob-cli` | Trivial (~20 LOC) | **Very High** (2–5× faster `projects list` on Mac; eliminates 210 `gdate` spawns) |
| **2** | Replace the Nov 28 global `documentElement` `MutationObserver` in [240wg-plugin-cabinet-absorb-editor.js](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins/plugins/bob-ledger-tools/src/240wg-plugin-cabinet-absorb-editor.js#L454-L479) with a claimed-view-scoped observer + clean teardown | `bob-plugins` | Trivial (~30 LOC) | **Very High** (stops full-DOM `querySelector` on every keystroke/paint) |
| **3** | 15-minute Vault/Obsidian/macOS cleanup: add `userIgnoreFilters` (`old_lib`, `_generated`, `_meta`, `ref_history`, `xmind`, `_conflicts`), disable dead `bob-copy-chips`, exclude `done/`/`_generated/`/`old_lib/`/`2023–2025/` in Dataview, Tasks, and Metadata Menu, disable Linter `lintOnSave`, exclude `~/bob/.git` & `old_lib` from Spotlight | Vault / Obsidian / macOS | Trivial (15 min) | **Very High** (drops 67% archived tasks + >1.4 GB from live indexing) |
| **4** | Eliminate 2×–3× duplicate vault scans & `_generated/` scans in `bob-cli` (`props show`, `plan`, `walks`, `ref list`, `projects list`) + parallelize `VaultSnapshot::load` & `RichTaskIndex::read` via `worker_threads.rs` | `bob-cli` | Low–Med (1–2 d) | **Very High** (`props show` 18,882→<5 opens for non-records; `plan` 2×→1×; `ref list` 3×→1×) |
| **5** | Build a shared incremental `(mtime_ns, size)` vault cache in `bob-cli` (modeled on `log_history/scan.rs` & `pomodoro_themes/cache.rs`, plus immutable-year stats caching) | `bob-cli` | Medium (3–5 d) | **Transformational** (`400–1,450 ms` Linux / `1.5–5 s` Mac → **`20–80 ms`** across all `bob` commands) |
| **6** | Replace Mac's 15 s `launchd` `bob vault-sync` poll with FSEvents watch + check `git status`/`ls-remote` *before* taking `bob_sync.lock` + SSH `ControlMaster` + `git gc`, `commit-graph`, `core.fsmonitor=true`, `core.untrackedCache=true` on `~/bob/.git` | `chezmoi` / `bob-cli` / Git | Low (2–4 hr) | **High** (eliminates periodic `1–2 s` `bob_sync.lock` stalls every 15 s) |
| **7** | Viewport-scope the 13+ full-doc `doc.toString()`/`doc.lines` CM6 `ViewPlugin`s, gate the 10+ `selectionSet` rebuilders, and consolidate ~25 per-line mark `ViewPlugin`s in `bob-ledger-tools` into 1–2 shared visible-range passes | `bob-plugins` | Medium (2–4 d) | **High** (snappier typing, Vim `j`/`k`/`h`/`l` motion, and scrolling) |
| **8** | Gate background `bob` spawns to visible views only, add scoped `bob stats show --days N` (avoiding `523 KB` payloads for Day Strip), stop eager 3 s auto-`sync` commits (`projects`/`notebooks`/`albums`), and raise `props update -d` debounce (`250 ms` → `500–600 ms`) | `bob-plugins` / `bob-cli` | Low–Med (1–2 d) | **High** (eliminates edit/tab-switch subprocess & lock storms) |
| **9** | Fix startup thundering herd (`171-relation-index-lifecycle.js`: stop publishing 136× during cold scan, exclude archive dirs, yield via `requestIdleCallback`), stagger startup `bob` prefetches, and minify/strip `bob-plugins` `main.js` (`17.35 MB` → `~6–7 MB`) | `bob-plugins` | Low (1 d) | **Med–High** (faster Obsidian startup & reload) |
| **10** | Unify 25+ uncached synchronous `fs.readFileSync(config.yml)` calls into one mtime+TTL cached loader; pause `bob-command-mode`'s `250 ms` timer and `bob-ledger-tools`'s `5 s` `rerenderPlanBlocks()` timer when idle | `bob-plugins` | Low (0.5–1 d) | **Medium** (cuts main-thread micro-stutters and MacBook idle CPU/battery) |
| **11** | Replace serial `await vault.cachedRead` full-vault loops in `task-status-cycler` & `bob-navigation-hotkeys` with bounded concurrency + narrower dir exclusions (`done/`, `old_lib/`, `lib/`, `2023–2025/`), and guard `editor-change` dependency normalizer with a cheap `[id::`/`[dependsOn::` check | `bob-plugins` | Medium (1–2 d) | **Medium** (eliminates freezes on `Ctrl+Enter` closes & `Ctrl+Shift+B/L`) |
| **12** | Optimize `dash.md` `dataviewjs` (pre-filter `!t.isDone`, use `Set`-based `O(1)` blocked checks instead of twice-repeated `O(N)` `t.isBlocked(all)`) and raise Dataview `refreshInterval` (`2500 ms` → `5000–10000 ms`) | Vault | Trivial (1 hr) | **Medium** (faster `dash.md` renders & less background CPU) |
| **13** | Dial back hidden-panel `bob walks` refreshes in `bob-mac-capture` (`WalkAttentionRefreshPolicy.hiddenDebounce` → lazy-on-show or `60 s`) and add cheap mtime gates to `bob tick` `snooze`/`tidy` steps | `bob-mac-capture` / `bob-cli` | Low (2–3 hr) | **Medium** (less macOS background contention while working in Obsidian) |
| **14** | Add `lto = "thin"`, `codegen-units = 1`, `strip = "symbols"` to `[profile.release]` in [Cargo.toml](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/Cargo.toml) (`88 MB` → `~15–25 MB`) | `bob-cli` | Trivial (5 LOC) | **Low–Med** (faster macOS dyld/AMFI binary startup & ~5–15% faster Rust parsing) |
| **15** | *(Evaluate only after measuring #1–#5 on MacBook)* Lazy local `bob serve` Unix-socket worker with idle timeout | `bob-cli` / clients | High (1–2 wk) | **Conditional High** (only needed if `20–50 ms` cached CLI spawns still lag interactive previews/completions) |

Full measurements, syscall breakdowns, exact source locations, and implementation specs for each item are in [obsidian_bob_macos_performance__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/research/202611/obsidian_bob_macos_performance__gem.md).
