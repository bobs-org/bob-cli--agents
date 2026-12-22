# Chat History - ace-run (research.bob-cli-13a.final)

- **TIMESTAMP:** 2026-12-22 13:01:08 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.bob-cli-13a.final

## Prompt

#gh:gh_bobs-org__bob-cli
%clan(research.bob-cli-13a, tribe=research, summary=[[[bold]RESEARCH TASK bob-cli-13a[/bold]
Investigate why these agents (and any agent that works on bob-mac-capture it seems) wind up taking so long to complete and then resolve the underlying issue!]]) %id(research.bob-cli-13a.final, bead=bob-cli-13a) %m:@xxlarge
%wait:research.bob-cli-13a.cdx %wait:research.bob-cli-13a.cld %wait:research.bob-cli-13a.grk %wait:research.bob-cli-13a.gem %q(1.5x, w=0.25)

You are the lead researcher: 4 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

Think hard about the best way to make these agents complete faster without sacrificing reliability.

Task brief from bead bob-cli-13a (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
Investigate why these agents (and any agent that works on bob-mac-capture it seems) wind up taking so long to complete and then resolve the underlying issue!
Task: bob.md#^mac-ci-waiting-agents · in bob ‹ dev ‹ root
Type: FIX · Created: 2026-12-22

Notes:
- It might be necessary to wait for CI to go green, but I don’t think it should take 12 hours for CI to go green.
- image-1.png
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

Research mode delivery (mandatory canonical artifact registration):
- The lead (.final) writes and registers `<YYYYMM>/<name>/<name>__final.md` for .linker and keeps this bead open.
- The linker (.linker) publishes canonical `<YYYYMM>/<name>/<name>.md`, registers it with `sase artifact create -p "<absolute-report-path>" -l "research:<YYYYMM>/<name>/<name>.md"`, records `sase bead return` citing both the returned `file:explicit:<id>` and `research:<YYYYMM>/<name>/<name>.md`, and closes this bead.
- Missing or non-canonical explicit artifact registration is treated as Failed (`report not registered`), never Review.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.
````



A planning agent, `research.bob-cli-13a.plan`, will turn your report into an implementation
plan, so state your verdict (build, don't build, or not yet) plainly and give every
open question a recommended default.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with `sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use
the path it prints as `<research checkout>`. The month directory is
`<research checkout>/$(date +%Y%m)`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, cld, grk, gem, belonging to this
   dispatch's `research.bob-cli-13a.cdx`, `research.bob-cli-13a.cld`, `research.bob-cli-13a.grk`, `research.bob-cli-13a.gem` dependencies, matching by `wait_name` and the canonical research
   label's existing `__<suffix>.md` suffix. Never reassign suffixes from list order.
   Read each report through its canonical research reference (or the `ref` field's
   `file:<id>` reference if the original has
   moved) using `sase artifact read`. Do not read predecessor chat transcripts. If the
   records above do not identify exactly one report per expected suffix, stop and report
   the missing or ambiguous input instead of guessing.
2. Research the request yourself, prioritizing gaps, weak evidence, and disagreements
   between the reports.
3. Pick a descriptive stem `<name>` that collides with nothing in the month directory
   (do NOT end the name with `_consolidated` or `_<YYYYmmdd>` or anything similar unless
   it relates to the research topic), create `<month-dir>/<name>/`, and move each report
   inside it as `<name>__<suffix>.md`, preserving its existing suffix. Each report's
   `source_path` is provenance for where it lives in your own opened research checkout;
   resolve its canonical repo-relative path there before moving it. Never modify the
   other agents' checkouts or the stored snapshot recorded at `ref` — only the copy in
   your own checkout moves. Preserve every file and never overwrite: on any collision,
   pick a different stem first.
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest findings
   from every report above and your own research, resolve conflicts, cut duplication,
   and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker
   agent `research.bob-cli-13a.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.bob-cli-13a.linker` and planning
   agent `research.bob-cli-13a.plan` can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

## Bead delivery (`bob-cli-13a`, linker enabled)

You remain bound to `bob-cli-13a` while producing and registering
`<YYYYMM>/<name>/<name>__final.md` for `research.bob-cli-13a.linker`.
Do NOT publish `<name>.md`, do NOT record a final `done` return on
`bob-cli-13a`, and do NOT close `bob-cli-13a`: keep `bob-cli-13a` open
(`bead_action: "keep"` in `/sase_final`) so `research.bob-cli-13a.linker`
publishes canonical `<name>.md`, records the bead return, and
closes `bob-cli-13a`.

## Response

Consolidated the four independent research reports and primary verification into [`mac_capture_ci_waits__final.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md), registered the durable artifact snapshot, and left `bob-cli-13a` open (`bead_action: "keep"`) for `research.bob-cli-13a.linker`.

### Registered Artifact & Final Directory Layout
- **Label:** `research:202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md`
- **Artifact ID / Ref:** `explicit:49d3aabe06f8fd3cfd7ff3b2` (`file:explicit:49d3aabe06f8fd3cfd7ff3b2`)
- **Stored Snapshot:** `/home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261222122119/mac_capture_ci_waits__final-f40bea517bb2.md`
- **Directory Layout (`202612/mac_capture_ci_waits/`):**
  - [`mac_capture_ci_waits__cdx.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__cdx.md)
  - [`mac_capture_ci_waits__cld.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__cld.md)
  - [`mac_capture_ci_waits__grk.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__grk.md)
  - [`mac_capture_ci_waits__gem.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__gem.md)
  - [`mac_capture_ci_waits__final.md`](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md) *(no `mac_capture_ci_waits.md` created; reserved for `research.bob-cli-13a.linker`)*

### Key Findings & Verdict (**BUILD**)
1. **Why agents wait 6–14 hours for ~33 minutes of Swift tests:** GitHub's hosted `macos-26` arm64 pool cancelled **42%–61%** of macOS job requests with zero steps on 2026-12-22 (`bobs-org` averaged only **2.23 / 5** active slots, hitting 5/5 in **1%–2%** of minutes). Three internal amplifiers turned that shortage into multi-hour livelocks:
   - **3-job sharding (`4a612e40`)** cut first-attempt run acquisition from **~50–58%** ($p$) to **~5–9%** ($p^3$: `1/15`–`1/19`), added a duplicate cold compile (`33–35m` → `43–48m` Mac compute), and raised median green precommit wall time from **76m23s to 133m22s**.
   - **Five `Scripts/macos-ci-check` defects:** 10s unconditional polling (~1,080 REST requests/hr/watcher) exhausts the shared 5,000/hr GitHub quota; `AUTH_MARKERS` matches `"http 403"` before rate limits (exiting `2` as `"gh is not authenticated"` and deleting `ci/precommit/*` while failing to cancel the queued run); bare `gh run rerun` (without `--failed`) discards already-green shards when 2+ jobs miss; the single 90m `BOB_MACOS_CI_TOTAL_SECONDS` clock counts queue wait and kills active runs minutes before finishing; and pre-push lookup ignores in-flight (`queued`/`in_progress`) runs of the identical git tree.
   - **Pre-landing rebase livelock:** Without `bob-cli-ti`'s clean-rebase rule in `bob-mac-capture/AGENTS.md`, agents re-ran full pre-landing `ci/precommit/*` gates after conflict-free rebases (`bob-cli-12c.1.2` passed pre-landing CI twice and still spent 9.8h across 6 gates).
2. **Immediate zero-coverage-loss build plan (`research.bob-cli-13a.plan`):**
   - **Phase 1 (`Scripts/macos-ci-check` in both repos):** Classify 403/429 rate limits before auth using response `X-RateLimit-Reset` / `Retry-After` headers (never `gh api rate_limit`), switch to `If-None-Match` ETag polling (`304 Not Modified` = 0 quota; 45s queued / 15s running with jitter, <25 requests/hr), use `gh run rerun <id> --failed` (`partial=True`) for 2+ runner misses, split `BOB_MACOS_CI_QUEUE_SECONDS=14400` from `BOB_MACOS_CI_RUN_SECONDS=5400` with `MAX_RETRIES=4`, join in-flight same-tree runs, and keep remote refs if `cancel_run` fails.
   - **Phase 2 (`bob-mac-capture` 1-Mac-job consolidation + `macos-26-intel` precommit trial):** Move Python `Check scripts` (97s) to `ubuntu-latest`; run 1 cold build, sequential shard 1 and shard 2 (independent `if:` guards + 20m watchdogs), local shard verification/fixture combine, format lint, bundle, plist/signature, launch signpost, and temp-`HOME` install/reinstall in **1 Mac job**; add `master`-only `concurrency:` coalescing (`cancel-in-progress: false`); and run a 5-run `ci/**` validation of free `macos-26-intel` (4 cores / 14 GB RAM) for precommit checks while keeping `master` on `macos-26` arm64.
   - **Phase 3 (Rebase policy + `bob-cli/macos.yml` retry):** Land `bob-cli-ti` so green pre-landing verification survives conflict-free rebases directly into `push` + `macos-ci-check --landed` (preserving `landed_check = tree`), add `mac-build.yml`'s runner-miss retry to `bob-cli/macos.yml`, and fold/supersede overlapping plan-mode bead `sase-235`.
   - **Phase 4 (Separate follow-up):** Accelerate `BobMacCaptureTests` (17.1m = 92.8% of test time) 3–5× via an in-process/compiled `BobProcessRunning` seam replacing 7,851-line Bash `fake-bob` in unit/model tests, removing fixed `Task.sleep`/`RunLoop.run` waits, and PID-scoping `ci-test-shards` for 2-worker intra-VM `xctest` parallelism.
