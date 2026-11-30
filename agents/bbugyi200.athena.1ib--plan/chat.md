# Chat History - ace-run (1ib--plan)

- **TIMESTAMP:** 2026-11-30 11:29:05 EST
- **MODEL:** claude/opus
- **AGENT:** 1ib--plan

**Plan:** /home/bryan/.sase/plans/202611/s9_breakage_guards.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/s9_breakage_guards.md`

> # Plan: Guard against breakage from the bob-cli-s9 epic
> ## Context
> Epic `bob-cli-s9` (`plan:202611/bob_obsidian_mac_latency.md`) is landing quickly. Two
> reviews, `research:202611/bob_cli_s9_breaking_change_review.md` and
> `research:202611/bob_cli_s9_breaking_change_review_followup.md`, listed guards the epic
> needs. A re-check at 11:25 ET on 2026-11-30 found **no guard notes on any s9 bead**. Two
> phases have since landed in bob-cli **without** their guards, and five phases that still
> need guards have not started.
> | Item                                                            | Phase       | State now                                             | What this tale does                         |
> | --------------------------------------------------------------- | ----------- | ----------------------------------------------------- | ------------------------------------------- |

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Is there is any work that needs to be done to prepare for / prevent breakage
from the work associated with the bob-cli-s9 epic bead? If so, use your /sase_plan skill to plan the appropriate changes. See the
bob_cli_s9_breaking_change_review_followup.md file in the research sidecar repo for
context. %m:@xlarge

## Response

I'll start by gathering context: the research report, the epic bead, and relevant skills.

Opened the research sidecar; now reading the follow-up report via the audited artifact path.

The follow-up references the first report's guards; reading that next.

Now checking current state: what has landed in bob-cli since the report (11:00 ET), and phase bead notes.

s9.5 (sync-lock precheck) and s9.1 (bench) both landed in bob-cli. Checking whether they include the reports' guards.

Verifying whether the landed s9.5 precheck handles index.lock contention; then I'll check the other phases' beads and code.

`--cold` landed unguarded: it wipes the real `~/.cache/bob-cli`. Checking what the still-running s9.1--1 agent is doing so a plan doesn't collide with it.

s9.1--1 is only benchmarking and closing s9.1, so the `--cold` fix wouldn't collide with it. Loading the planning skill next so the remaining checks feed the plan format.

chezmoi still has the unguarded multiplexing block. Checking s9.3's notes since that agent is still running.

Testing whether the shared `github.com` master holds up under concurrent agent-style git traffic (20 parallel read-only `ls-remote`s).

The Mac already multiplexes bare `github.com` from an unmanaged block, with no keepalive. Its master socket dates from 09:51 today. Checking which host alias the Mac's vault remote uses.

Mac sync is healthy. Back in bob-cli: checking what the precheck's status rewrite can clobber if it races a locked cycle (task-loss state).

A `tasks_gate` already exists in tick. Reading `gates.rs` and the tick tests to see what the future gate would extend.

Tick tests fake their steps, so the guard needs a real-reconcile end-to-end test. Checking `settle_acceptance.rs` for a reusable ended-meeting fixture.

`uv` is only used by the web-clip and Keep adapters, which aren't benchmarked. Checking how the runner executes materialized scripts, since a redirected `XDG_CACHE_HOME` would also move uv's cache.

Safe: the benchmarked commands never reach uv, so a private cache home for bench children is harmless. Verifying the bob-plugins code paths the s9.14/s9.16 guard notes will cite.

All cited code references check out. Last check before writing: whether anyone has already posted these guards as notes on the waiting beads or the epic.

No guard notes exist anywhere yet. One more detail for the tick regression test: how tick config turns individual steps off, so the test can run only the `tasks` step with real reconcile.

Tick config can switch steps off, so the test can isolate `tasks`. Since one plan branch edits a vault setting, reading the Obsidian vault conventions memory first.

Checking how the existing settle test expresses an event buffer, so the plan can pin the exact boundary (end plus buffer).

I have the full picture. Reading the governing decision records before writing the plan, so it cites them accurately.

I have everything needed to write the plan. Two quick checks first: how the bench test runs in `just check`, and which docs describe the precheck and the bench tool.

Writing the plan now.

The `[key:: value]` text broke the YAML. Quoting the labels and adding `title`/`goal`.

Length limits. Tightening the decision text.

The plan validates. Proposing it.

Staged. Finishing through the final declaration.

No declaration is needed: the plan proposal was archived, and the workspace has no other changes. Removing my scratch files.

Yes, there's work to do, and I've proposed a plan for it: **"Guard against breakage from the bob-cli-s9 epic"** (a medium tale, now staged for approval). Since the follow-up report, two phases have landed in bob-cli without the guards the reviews asked for. Five more phases that need guards haven't started yet, and no guard notes are on any s9 bead.

**Landed and unguarded, so the plan fixes them:**
- **s9.1 `bench_scans --cold`:** it deletes your real `~/.cache/bob-cli` (scripts, drawers, themes, gkeep state) before every run. The fix gives each benchmarked bob binary its own private temporary cache, so A/B comparisons can't share cached data either.
- **s9.5 sync precheck, lock contention:** its `git status` runs without the sync lock and without `GIT_OPTIONAL_LOCKS=0`. It can take `.git/index.lock` while another process's locked sync runs `git add`, and that `git add` doesn't retry.
- **s9.5 sync precheck, lost task-loss alerts:** the precheck rewrites the whole status file without the lock. If another sync has just recorded a pending task loss, the precheck can erase it, and that loss is never reported. The fix skips the write and falls back to the normal locked sync when the file changed underneath it.
- **s9.3 SSH keepalives:** the shared GitHub connection still has no keepalive, so a connection that died during sleep or a network change can hang git. The plan adds `ServerAliveInterval 15`, `ServerAliveCountMax 2` and `ConnectTimeout 10`, but only after the still-running s9.3 agent finishes in chezmoi.

**Not started yet, so the plan posts requirements on their beads before the workers launch:**
- **s9.9 / s9.10 (shared cache):** key cached data on the actual bob build, not the version string. Dev builds and the installed `bob` currently share `0.6.0`.
- **s9.12 (tick gates):** the plan also adds a regression test now that runs real reconcile through `bob tick`. It passes today and fails if the gate skips settling a meeting after its buffered end with no edits in between.
- **s9.14 (background ticker):** fire one catch-up tick when the Obsidian window is shown again after being hidden.
- **s9.16 (dependency gestures):** fall back to a full read when Obsidian's metadata cache hasn't caught up with ids bob just wrote.
- **s9.18 (acceptance):** a checklist to verify all of the above.

**Corrections to the follow-up report:**
- **athena already has the new SSH config.** The s9.3 agent ran `chezmoi update` there, so every agent's GitHub git traffic now shares one connection. I ran 20 parallel `git ls-remote`s: GitHub refuses more than 10 sessions per connection, but SSH falls back to a direct connection. All 20 succeeded, each extra one printing two harmless stderr lines.
- **The Mac's risk isn't new.** It has shared one GitHub connection without keepalives since before the epic, from an unmanaged block in its SSH config, and its vault remote is `git@github.com`. The keepalives harden that rather than undo a new problem.
- **Repair flags are confirmed broken.** The dashed repair-flag styles in `bob-ledger-tools` only match Dataview's Live Preview pills, which s9.4 turned off.

**Decision for you:** `dataview_pills`, which defaults to `restore`: turn Dataview's Live Preview pills back on so the repair flags and chips return. Everything else s9.4 changed stays as it is.

**Left for you, outside the plan:**
- Whether to keep s9.4's Excluded files list.
- The 738 KB mail-note question from the s9.4 audit.
- Running `bob plugins sync` on the Mac.
