# Chat History - ace-run (1pm)

- **TIMESTAMP:** 2026-12-21 20:06:41 EST
- **MODEL:** claude/opus
- **AGENT:** 1pm

## Prompt

#gh:gh_bobs-org__bob-cli Something has caused the compile times for this project (i.e. the
`just install` command) to go up drastically in the last day or so. Can you do some
research to help me figure out what is going on and then recommend a fix? Make sure your
report is concise, easy to understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %m:@xlarge
%q(1.5x,w=0.3)

## Response

I'll open the research checkout and look at the build setup and recent history.

Leads so far: a `rustc-wrapper`, a relocated `build-dir`, an incremental `local-install` profile, and a heavily loaded machine. I'll look at each one.

The installer keeps its own history, so I can measure the regression from real runs instead of guessing. The build dir also sits under a `tmp` path, which makes cache deletion a suspect.

The sweep log never names `build-targets`, but that directory was emptied at 17:41, exactly when the sweep runs. I'll find out what did it. I also got the memory key wrong, so I'll retry that.

The culprit candidate is SASE's managed-tmp reaper: `build-targets` is on its reap list. Next I'll look at its policy, when it last changed, and what the other two machines recorded.

The vault change was another agent's routine note sync, not my benchmark. I'll run the capture lanes against a throwaway local clone, where nothing else is writing, and check the revised figures.

The charts read cleanly now. The diagram stacked "Proposed" above "Today", so I'll force them side by side. I'll also read the one capture lane that finished.

Now I have what I need. I'll check the diagram and write the report.

The report is written and has no private details in it. Next I'll confirm `just install` really passes that variable through to cargo, register the snapshot, and clean up my scratch builds.

The report is registered, and my 20 GB of scratch builds is gone. Project policy is to file discovered follow-up work, so I'll check whether this is already tracked before filing anything.

There's already a task for exactly this: `bob-cli-i7`, "Measure and speed up the bob-cli local-install build on the 8 GB M1". I'll read it and add this evidence there instead of filing a duplicate.

Same goal and same machine, and it even names memory pressure as something to investigate. I'll add my evidence to it, then close out the turn.

`just install` got slow because compiling `bob_cli` now needs about 8.7 GB of memory, and your MacBook has 8 GB. Once memory runs out, macOS swaps to disk, and an 8-minute build turned into a 43-minute one.

- **Only the Mac jumped:** its last three installs today took 21, 38 and 43 minutes. On athena the same compile step stayed under 5.
- **No single commit did it:** the crate has nearly doubled since November 7, from 0.67 to 1.30 million lines, and compiler memory grew with it.
- **Why today was so bad:** during the 43-minute build, two Swift builds and Obsidian were competing for the same memory. That's probably what pushed it over, but I didn't see what was running during the 21- and 38-minute builds.

## Recommended fix
1. **Now, on the Mac:** run `CARGO_PROFILE_LOCAL_INSTALL_LTO=off just install`, ideally with heavy apps closed and no Swift builds running.
   - **Gain:** on athena this cut compiler CPU by about 70% for a one-commit change. I haven't timed it on the Mac. The first install after switching is a full rebuild.
   - **Cost:** `bob` runs 10–17% slower and peak memory doesn't drop, so don't keep it permanently.
2. **Next:** have CI build the Mac binary and make `just install` download it. The release workflow already builds one in about 23 minutes, so the Mac would run at least that far behind `master`.
3. **Later:** split `bob_cli` into smaller crates. This is the lasting cure, but I haven't checked how hard the code is to separate.

Compiler settings alone won't fix it: the compiler reaches 6.5 GB before they have any effect.

The report has three charts and a before/after diagram. It's registered as a durable snapshot, and the commit to the research repo happens automatically after this turn. `bob-cli-i7` already tracked slow Mac builds, so I added this evidence there instead of opening a new task.

The report is `202612/mac_install_compile_time/mac_install_compile_time.md` in the research repo.
