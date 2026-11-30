# Chat History - ace-run (research.6y.gem)

- **TIMESTAMP:** 2026-11-30 11:55:39 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6y.gem
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261130_113154.md`

## Prompt

%id(gem, clan=research.6y)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6y.cdx`, `research.6y.cld`, `research.6y.grk`, `research.6y.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to add a new, configurable behavior to relation labels that is used with
either a label that is configured as a `complete_labels` label or a label that is
configured as a `cancel_labels` and specifies that any task dependencies on the source
task should be handed off to (i.e. moved to) the destination task.

- I'm thinking that the `cancel_labels`/`complete_labels` config fields should support
  complex values (i.e. `{ label: "verified by", transfer_deps: true }`) for this, but
  I'm not sure if that is the right solution. You should think hard about what the best
  configuration schema for this is.
- As our first use-cases, we should configure the "superseded by", "verified by", and
  "implemented by" relation labels to use this functionality (i.e. transfer source task
  deps to the destination task).
- We should make it very clear on the complete/canceled source task which dependencies
  were moved to the destination task.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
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

I have completed the independent design research and written the full report to [relation_label_dependency_handoff__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_22/sase/repos/research/202611/relation_label_dependency_handoff__gem.md), registered as SASE artifact `file:explicit:a2f4645ece3b7a3929a641a9` (label `research:202611/relation_label_dependency_handoff__gem.md`, stored at `/home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130113159/relation_label_dependency_handoff__gem-577bff01e9b5.md`).

### Highlights of the Recommended Design

- **Critique & Key Adjustments:** Making dependency hand-off opt-in per closing label is the right call (closing labels like `followed up by` or `abandoned for` shouldn't silently re-block dependents), and it closes the gap with `task_merge` (`merged into`). Seven adjustments are called out in the report, most importantly:
  1. Hand off **downstream open dependents (`D → S`) only**, never upstream prerequisites (`S → P`), naming the flag `transfer_dependents` to prevent ambiguity (and surfacing `prerequisites_left[]` heads-ups when `S` had open prerequisites).
  2. **Open-target gate:** skip hand-off when target `T` is already closed/archived (`[x]`/`[-]`/`done/`), letting normal recovery unblock `D` with a calm caveat.
  3. **Self-exclusion (MG6):** when `T` itself waited on `S` (common with `verified by`), leave `T → S` intact so closing `S` frees/offers `T` while handing every other `D ≠ T` off to `T`.
  4. **Unify with `task_merge`:** extract one shared pure Rust hand-off engine (`src/native/task_dependencies/handoff.rs`) serving `relations_cancel`, `relations_complete`, and `task_merge`, auto-mint missing dependent `^block-id`s, support multi-target commits (`T1`, `T2`), and give `merged into` the same source-task provenance.
- **Configuration Schema:** Recommend graduating from the four flat `*_labels` lists to a unified declarative **`relations.labels` map** (matching Bob's `types:` idiom in `src/native/config/themes.rs`, with scalar shorthand like `duplicate of: cancel` and mappings like `superseded by: { effect: cancel, transfer_dependents: true }`), keeping legacy lists working as deprecated aliases during rollout. This eliminates 4-way overlap checks by construction and avoids the rolling-upgrade hazard where existing `bob-navigation-hotkeys` and `task-status-cycler` parsers silently drop non-string entries inside `cancel_labels`/`complete_labels`.
- **Source-Task Provenance & Visual Design:** Introduce a dedicated Zone 2 historical managed link line:
  ```markdown
  - 🧱 **HANDED OFF:** [[#^ship-v2]] • [[docs#^announce]] → [[#^verify-login]]
  ```
  It avoids spurious `(💬 mentions)` on moved dependents (M2 exclusion), prevents frozen `🧱 was blocking … ✓ freed N` from lying, handles mixed *"freed `T`, handed off `D`"* cases cleanly, survives reopens and `done/` archiving, reads as plain English with plugins off, and renders in Obsidian using the existing `bob-dep-row` / `bob-dep-chip` family (`🧱 handed off ( ? Ship release v2 ) … → ( ○ Verify login )  2 moved`).
- **Obsidian Architecture:** Use a pure-JS twin in `bob-navigation-hotkeys` pinned by shared JSON vectors (`tests/fixtures/relation_handoff/vectors.json`) — matching `CL8`/`CP8` and reusing nav's existing dependency, cycle, `BLOCKS`, and plain-link tie planners so mobile, native `Ctrl+Z`, req-close audit, mail-close guard, successor picker, and `]s` walk advancement stay intact.

### Open Decisions for Your Input

1. Should **`duplicate of`** also enable `transfer_dependents: true` alongside `superseded by`, `implemented by`, and `verified by`?
2. Do you prefer the unified **`relations.labels`** map (recommended) over mixed string/object items in `cancel_labels`/`complete_labels`, and do you prefer **`transfer_dependents`** or **`transfer_deps`** as the key name?
