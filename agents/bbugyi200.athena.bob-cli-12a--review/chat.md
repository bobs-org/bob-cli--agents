# Chat History - ace-run (bob-cli-12a--review)

- **TIMESTAMP:** 2026-12-21 22:18:56 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-12a--review

**Plan:** /home/bryan/.sase/plans/202612/mac_ci_install.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/mac_ci_install.md`

> - **BEAD:** bob-cli-12a
> # Install bob on the Mac from a CI build
> Sponsoring task bead: `bob-cli-12a`.
> ## Outcome
> On an Apple silicon Mac, `just install` and `just install-all` download a `bob` that
> GitHub Actions already built from `master`. Linux keeps compiling as it does today.
> Compiling `bob_cli` needs about 8.7 GB of memory and the Mac has 8 GB, so it swaps
> (`research:202612/mac_install_compile_time/mac_install_compile_time.md`).
> When CI is catching up, show the gap and the workflow status on a second line.
> ```text

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
Review a drafted implementation plan, improve it only where you have high confidence, and then propose it. Do not implement it.

The plan is `sase_plan_mac_ci_install.md` at the root of this workspace (git-ignored, already passes `sase plan validate`). It is for SASE task bead `bob-cli-12a`: make `just install` on the Apple silicon Mac download a bob that CI already built, instead of compiling it there.

Get the scope first:
1. `sase bead read bob-cli-12a -r "Need the task scope"`
2. `sase artifact read research:202612/mac_install_compile_time/mac_install_compile_time.md "Context for reviewing the Mac CI install plan"`
3. Use your `/sase_plan` skill. Read the size guidance and the decisions roster it asks for. The governing decisions are `decisions:bob-cli-releases-ride-a-daily-train` and `decisions:release-bumps-merge-back`.

Then review the plan against the code: the `install` recipe in `justfile`, `scripts/install_all`, `scripts/lib/install_ui.sh`, `scripts/lib/install_ui/`, `scripts/lib/bob_shell.sh`, `scripts/build-version`, `tools/release/train_guard.py`, and `.github/workflows/`. Look for wrong facts, missed failure cases, simpler designs, and missing tests.

What the drafting agent checked directly on 2026-12-21, so you need not repeat it:
- `gh auth status` fails on the Mac over SSH. The GitHub API works anonymously and returns a sha256 digest for each release asset.
- The v0.10.0 Mac archive repacked as xz with a 192 MiB window went from 146 MB to 32 MB. The Mac unpacked it in about 2.5 seconds with Python 3.12 and with /usr/bin/python3 3.9, and its bob ran.
- `cargo install` without `--force` refuses to replace a binary it does not track.
- The plan validator rejects `gotchas.md` as a memory selector because it is always-loaded, so the plan files a memory task bead for that note.

Not checked, only reasoned: the workflow_run trigger after Release, whether the runner stays within the 60 minute limit, and the exact install-all summary wiring.

Rules for your edits:
- Change the plan only for improvements you are highly confident in. Leaving it unchanged is a fine result.
- Keep it short and readable. Bryan reads it to approve it. Do not mention workspace directories in it.
- Keep the frontmatter valid. Run `sase plan validate sase_plan_mac_ci_install.md` after any edit until it passes.
- Never edit files in the Bob vault. Make no other file changes.

When the review is done, submit it yourself with `sase plan propose sase_plan_mac_ci_install.md`, and finish through `/sase_final`. Do not close the bead: the agent that implements the approved plan records `sase bead return` and then closes it. If you find genuinely separate follow-up work, use `/sase_new_task` and name bead `bob-cli-12a`.

In your final reply, say briefly what you changed and why, or that you changed nothing.

## Response

I’ll use `/sase_memory_read` and `/sase_plan` to check the scope and release rules, then review the draft against the installer and workflows. I’ll keep any edits to the plan, validate it, and submit it for approval.

The bead and research confirm the goal is to avoid the Mac’s memory-heavy compile while keeping up with `master`. The draft also proposes a release-policy clarification, so I’ll check `/sase_memory_write` before revising it.

I found three concrete gaps. Tagged builds print a bare version, the release guard’s explain mode reports a date, and `install-all` currently reads `HEAD` for its summary. I’ll correct those and check how the installer handles failed downloads and existing binaries.

I checked GitHub’s [workflow trigger](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) and [concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) rules. The draft’s trigger works in principle. I’ll specify how to select `master` after a release and how to verify a build if another push replaces the queued run. The 60-minute budget still needs a live run.

I found a failure case in the existing migration helper. It can uninstall a legacy `bob-cli` before the replacement is ready. I’ll have the plan defer that step until verification succeeds and add tests for a failed migration, stale receipts, and a partial swap.

The revised plan passes validation with zero warnings. I kept the default to stop on download failure and narrowed the release guard change to `mac-builds`, preserving how it counts other prereleases. I’ll submit the plan now and finish through `/sase_final`, leaving `bob-cli-12a` open.

Revised and proposed the plan for approval. Validation passed with zero warnings.

I tightened download and replacement safety, corrected version verification and `install-all` reporting, and added tests for failure cases. The 60-minute CI budget remains a live verification step.

No implementation changes were made. `bob-cli-12a` remains open.
