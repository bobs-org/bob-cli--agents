# Chat History - ace-run (bob-cli-125--review)

- **TIMESTAMP:** 2026-12-21 20:55:15 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-125--review

**Plan:** /home/bryan/.sase/plans/202612/shorter_ci_waits.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/shorter_ci_waits.md`

> # Cut the time agents spend waiting on CI
> ## What is slow, measured 2026-12-21
> The bead's screenshot circles two agents in `WATCHING CI`. They wait on different
> systems.
> | Wait                          | Measured                                                                        | Cause                                                                   |
> | ----------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
> | `dev-z.6.1` on Mac Capture CI | 9 waits, 4.5 h in one phase; at least 21 h across 63 waits since 12-10          | One 35 min job does everything in sequence                              |
> | `sase-21t` on SASE Full CI    | 6 waits, 20.6 h                                                                 | A 2 h run that starts every 3 to 22 h and passed 1 of the last 30 times |
> | bob-cli `ci.yml`              | Last 200 runs through `42dfd969` — 3 passed, 44 failed, 152 cancelled, 1 queued | Runs outlast the gap between pushes, and master has failing checks      |
> **Mac Capture.** The 39 green precommit runs in the 200-run sample took a median 33.9

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
You are the plan reviewer for SASE task bead bob-cli-125 in the bob-cli project. Bryan asked that this plan be reviewed and improved by you before it is proposed, and that you then propose it.

The plan is the file sase_plan_shorter_ci_waits.md at the root of this workspace (it is globally git-ignored, so git status does not show it). It is an epic, and it already passes validation. Nothing has been proposed or implemented yet.

Do this, in order:

1. Run: sase bead read bob-cli-125 -r "Need the task scope for the plan review". The attached screenshot circles two agents in WATCHING CI: dev-z.6.1 (waiting on bob-mac-capture CI) and sase-21t (waiting on SASE Full CI).
2. Load your sase_plan skill and follow it. That includes reading sase_sizes.md and roster:decisions through sase memory read.
3. Read the plan in full, then review it against the real code: .github/workflows/ci.yml, .github/workflows/release.yml, scripts/dev/macos-ci-check and its offline tests, tools/release/package_check.py, Cargo.toml, src/native/highlights_ref/local_links.rs and local_links/carry.rs, docs/develop/ci.md. Open bob-mac-capture and sase with your sase_repo skill before reading their workflows, Package.swift or AGENTS.md.
4. Improve the plan only where you have high confidence that the change makes it better: a wrong fact, a step that cannot work, a missing dependency or risk, lost test coverage, or a simpler way to the same result. Do not reword for taste and do not add scope. Leaving it unchanged is a fine outcome.

Points that deserve the hardest look:
- Whether sharding Mac Capture tests with a filter list in one shard and a skip list of the same classes in the other really runs every test exactly once.
- Whether gh run rerun with the failed option also picks up cancelled jobs, and whether head_commit.tree_id is a sound key for reusing a green run.
- Whether the bob-cli job split really keeps each job to one large rustc process, and what the lint and package jobs do to memory.
- Whether splitting macOS into its own workflow keeps the release train running full CI on the exact SHA, as decisions:bob-cli-releases-ride-a-daily-train requires.
- Whether the out-of-memory explanation is stated no more strongly than its evidence supports.

Known and deliberate: validation prints one warning, decision-memory-uncovered. The generated note sase.md cannot be named by a memory decision, so the bob_cli_rule decision asks Bryan about that regeneration directly.

Constraints:
- Make no file changes except to the plan file. Push nothing, and do not start or cancel any CI run.
- Do not close, reopen or return bead bob-cli-125. The epic land agent records its return.
- Do not mention any workspace directory path in the plan.
- Keep the plan readable for Bryan: plain words, short sections, and numbers that match their source.
- Do not hand off to another agent. You are the last reviewer.

5. Revalidate with sase plan validate sase_plan_shorter_ci_waits.md until it exits 0, then submit it with sase plan propose sase_plan_shorter_ci_waits.md. When that reports Staged, finish through your sase_final skill. In your final reply, list what you changed and why, or say that you changed nothing.

## Response

I’ll start with the bead, then use the SASE plan, memory, and repository skills to check the plan against all three projects. I’ll keep any edits confined to the plan, validate it, and propose it before finishing through `sase_final`.

The plan covers both waits in the screenshot and a separate bob-cli CI problem. I’ll use the `sase_memory_write` skill to check the proposed rule regeneration. I won’t change any memory files.

I found two places where the code changes the plan. The production link resolver already canonicalizes the source directory and repository boundary, while the failing tests bypass it. Mac Capture also stamps the bundle with the commit and history, so a matching file tree alone can’t verify the landed package.

The GitHub connector can look up runs by commit, but it can’t list the historical sample in the plan. I’ll use read-only Actions API queries to check those totals. I also found a unit test that invokes `cargo build --bin bob`, so the proposed `--lib` job can still compile the library twice.

I checked the run history. The 200 bob-cli runs include one queued run, which explains the missing count. Two of the 19 Mac master runs with an earlier green snapshot failed in Test. The plan should make that risk visible when Bryan chooses when agents may stop watching.

SwiftPM applies complementary regexes to XCTest IDs, but matching counts can hide one missing test and one duplicate. I’ll require an ID-by-ID check. I also found that the docs importer expects one `render-fixtures` artifact, so the plan needs to preserve that name when the shards upload their results.

The failed bob-cli run showed separate problems in the export fixtures, claim ordering, cache schema, and stale-write test. I’ve corrected those steps and separated the runner shutdown evidence from the memory hypothesis. The plan now calls for checking memory and disk use before attributing the failures to either.

I’ve added the release safeguards. Both reusable workflows must check out the guard’s SHA and pass before release or preview. I also checked SASE’s test runner and found that it rejects sharding in coverage mode, so the SASE phase now calls out that dependency and the existing 50% coverage threshold.

The offline split accounted for all 6,852 XCTest IDs from the sample run, with 3,379 in one shard and 3,473 in the other. Validation exited 0 with only the expected `decision-memory-uncovered` warning. I’ll submit the epic now.

**Reviewed, improved, validated, and staged the epic for approval.**

I changed the plan to:

- Verify Mac test sharding by individual test IDs and preserve the combined render fixtures.
- Retry confirmed runner acquisition failures without assuming `--failed` covers cancellations.
- Clarify that matching trees cannot certify commit-specific bundle stamps.
- Account for nested Rust builds, Clippy and package verification memory usage.
- Preserve full, exact-SHA release checks on both platforms.
- Correct the failing-test diagnoses and distinguish suspected memory pressure from proven causes.
- Address SASE’s existing sharding restrictions and coverage threshold.

Validation passed with the one expected `decision-memory-uncovered` warning.

Only the plan was edited. Nothing was pushed, no CI runs were started or cancelled, and `bob-cli-125` remains open and unreturned.
