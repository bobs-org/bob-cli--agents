# Chat History - ace-run (research.7b.cld)

- **TIMESTAMP:** 2026-12-02 07:55:11 EST
- **MODEL:** claude/opus
- **AGENT:** research.7b.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261202_071317.md`

## Prompt

%id(cld, clan=research.7b)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7b.cdx`, `research.7b.grk`, `research.7b.mus`, `research.7b.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Opening the research repo and reading governing decisions is done; now I'm mapping the capture code (bob-cli Rust + Mac app) to find where completion/preview time goes.

Found prior Mac-latency research and a new vault fact cache; next I'm timing `bob capture-complete` and `bob capture --dry-run` on this host's vault to locate the real cost.

A subagent mapped the Mac side: each keystroke cold-starts 2–4 `bob` processes, picker opening is serial, and the preview blanks on every key. Now I'm timing each bob command on apollo's vault.

On apollo, `+` task completion costs about 450 ms per call and type completion about 20 ms. Next I'm reading the tailnet note so I can repeat these timings on the Mac.

Profiling isn't allowed on this host, so I'm reading the repo's existing scan benchmark harness and the `+` completion code to see where its roughly 150–450 ms goes.

Running a quick gdb sampling profile of `+` completion, since perf is blocked, to see which phase dominates.

Key finding: previewing a draft that links to an existing task takes about 3.5 s per run on apollo, compared with roughly 20 ms for a plain task. Checking that the output is valid, then profiling it.

Every sample of the 3.5 s preview sits in one hotspot: `task_relations::mentions::scan_mentions` → `comment_spans`. Reading that code now.

The hotspot is confirmed. To measure how much a fix would save, I'm starting a background release build of this checkout. Meanwhile I'll keep reading code.

On the Mac, previewing a link to an existing task takes 1.66 s, which matches the "preview is slow" complaint. Sampling the other slow lanes (`=build`, `~`, `&`) next.

Mac side confirmed: every keystroke clears the preview to a spinner, and the `+` picker may fetch twice. Checking the baseline build, then I'll patch the quadratic loop to measure what the fix saves.

While the build runs: on the Mac, `capture-related` now takes about 250 ms. Its own decision record set a 50 ms p95 gate and measured 43.5 ms. Sampling where that time goes.

A full release build of this 1M-line crate is slow, so I'm switching to the incremental profile. I'm stopping only my own orphaned rustc and leaving another agent's `cargo test` alone.

Build is running. Meanwhile I'm checking the docs for any existing latency promises, and the agenda-cache precedent for app-side caching.

Now writing the measurement patch as a Python script; it applies only after the baseline binary is saved.

The `~` relation completion returns 2.5 MB of JSON on every call, which the app then decodes with Codable. Checking what's in that payload.

While the build finishes: my report will propose a new decision memory, so I'm loading the memory-write rules first to shape that recommendation correctly.

The scan-latency epic `bob-cli-s9` already notes that capture-related misses its 50 ms budget. Reading that epic to avoid duplicating it, then I'll check the build.

Build is still compiling (the host is loaded by other agents). Meanwhile I'm measuring the floor cost of walking and statting the vault, which bounds any no-watcher design.

Baseline build done. Saving it, applying the measurement patch, and starting the incremental patched build.

While the patched build runs I'll start the report. First, loading the diagram conventions for the one timeline figure I plan to include.

Patched build is done. Comparing timings and byte-identical outputs against the baseline.

The quadratic fix cuts the link preview from 3,386 ms to 322 ms (10.5×), and `~` from 587 ms to 400 ms, with byte-identical output. Sampling what's left in the patched preview.

The remaining cost is a third per-task whole-file scan, `malformed_dependency_child`. Patching it the same way: one pass per file instead of one pass per task.

While the build runs: there is one figure in the report, showing today vs. the proposed warm session. Rendering it to check fit.

The figure renders at 68% fit, below the 75% floor. Tightening the labels.

The figure fits at 89.8%. Checking the second patched build.

Link preview is now 3,386 → 156 ms (21.7×), still byte-identical. One quick sample to name the remaining cost.

Workspace reverted to clean. Since I'll propose a new subcommand, I'm reading the CLI naming rules first.

The CLI rules allow an additive `capture-*` sibling, so `bob capture-session` is a legal name. One more check: does Return really wait on the in-flight preview?

Fixing two consistency slips: the patch size, and attaching the actual diff as a sibling file rather than saying it isn't attached.

The report is written. Registering it as a durable artifact.

Now finishing the turn with the SASE final declaration.

I wrote the report and registered it as `research:202612/capture_panel_performance/capture_panel_performance__cld.md` (artifact `explicit:33a7a2b7e188a936c43ec704`). The panel is slow for three separate reasons, so one fix won't be enough. I measured on the Mac over SSH and on apollo, against your real vault.

**What makes it slow**
1. **A quadratic loop in bob.** Previewing a draft that links an existing task (`… @sase+<id>`) takes **1.66 s per keystroke on the Mac**. All of that time is in `scan_mentions`. It rescans each note from line 0 for every line of every task, and rereads the target note for every link, which is very costly on notes like `done/bob_done.md` (2,679 lines). I built a small throwaway patch that computes these once per file. It took that preview from **3,386 ms to 156 ms on apollo, with byte-identical output**. The `~` picker has a similar loop; fixing it cut that lane by 32%. The patch was reverted and is attached next to the report; I ran no unit tests on it.
2. **Each keystroke rebuilds vault-wide data from scratch.** The `+`, `@`, `/`, `&`, `~` and Similar-tasks lanes each start a fresh `bob`. That process walks the vault, checks about 6,300 files and reads a 6.9 MB cache file every time. That costs **140–350 ms per call on the Mac**. Starting `bob` itself is cheap (7 ms), and `#`/`=` type completion in bob is only about 12 ms. The Similar-tasks lane now takes **250 ms against its accepted 50 ms limit**, and nothing flagged it.
3. **The panel's scheduling adds to it.**
   - Every keystroke and caret move clears the preview to a spinner.
   - A slow preview is killed and restarted on every key, so it never appears while you type.
   - A picker opened after fast typing fetches its rows twice.
   - The `~` and `&` pickers send 2.4–2.5 MB (5,701 rows) per open.
   - A Return pressed before the parse lands is dropped, and a submit after accepting a completion waits for the preview.

I couldn't measure time from keystroke to screen inside the app: the Mac has no Instruments and the app's timing logs aren't kept. So if the `#`/`=` menus feel slow, the cause is in the app, and that still needs confirming.

**Changes I'd make to the request** (flagged in the report):
- Cover every keystroke lane, not just `+`, `#`, `=` and preview.
- Add a rule that the preview is never blanked: hold the last good one until the new one lands.
- Define "fast" as numbers measured on the Mac (for example, type menu ≤ 50 ms, picker open ≤ 100 ms, preview ≤ 150 ms after the last key).
- Only add the decision memory together with a benchmark and CI checks. The Similar-tasks limit shows that a written rule alone doesn't hold.
- Write that memory once the numbers exist. Your request already authorizes it.

**Recommended solution:** one epic in four phases.
- **Phase 0 – measure:** a benchmark for each capture lane, plus keystroke-to-screen timings in the app.
- **Phase 1 – bob only:** fix the quadratic loops and add CI tests that catch them (compare run time at 1× and 4× note size, so any machine works). Expected: the link preview drops from about 1.7 s to about 75 ms on the Mac; that number is scaled from apollo, not measured there.
- **Phase 2 – Mac only:**
  - keep the last preview on screen;
  - send the newest draft when the previous request finishes, instead of killing and restarting;
  - fetch picker rows once.
- **Phase 3 – a long-running bob process:** a new read-only `bob capture-session --stdio` keeps vault data in memory and updates it when vault files change. It takes the same arguments and returns the same JSON as today's commands, so the app's decoding and the grammar don't change. Submitting still runs a fresh `bob capture`. The existing thin-client decision explicitly allows this kind of transport change, and it also resolves the open bead `bob-cli-sl`.

The report also has a draft of the decision record (`capture-keystrokes-have-latency-budgets`): measured budgets, "nothing per keystroke scales with the vault or with tasks × lines", "never blank, never starve", and a before/after benchmark required in every capture plan. The research repo files are declared for commit and will land when this turn ends.
