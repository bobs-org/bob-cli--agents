# Chat History - ace-run (research.73.final)

- **TIMESTAMP:** 2026-12-01 14:18:32 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.73.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_133127.md`

## Prompt

%clan(research.73, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I would like to have the capture panel's task type completion (triggered by typing `#`,
for example) start expanding (i.e. selecting the corresponding task type) after the
minimal number of characters have been typed to uniquely identify a particular
configured task type.

- See the ^type-cmpl-in-one-key task in the ~/bob/bob.md file for context.
- We should do something very similar for the `=` and `x=` capture syntaxes, both of
  which trigger task type completion (these should not insert a space after the task
  type name on expansion).
- This might require that we start disallowing custom pomodoro names, which are a
  historical artifact anyway (i.e. an old architecture choice that I was too afraid to
  fully migrate away from at the time, but I'm ready now).

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.73.final %m:claude-fable-5
%wait:research.73.cdx %wait:research.73.cld %wait:research.73.grk %wait:research.73.mus %wait:research.73.gem %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are the lead researcher: 5 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I would like to have the capture panel's task type completion (triggered by typing `#`,
for example) start expanding (i.e. selecting the corresponding task type) after the
minimal number of characters have been typed to uniquely identify a particular
configured task type.

- See the ^type-cmpl-in-one-key task in the ~/bob/bob.md file for context.
- We should do something very similar for the `=` and `x=` capture syntaxes, both of
  which trigger task type completion (these should not insert a space after the task
  type name on expansion).
- This might require that we start disallowing custom pomodoro names, which are a
  historical artifact anyway (i.e. an old architecture choice that I was too afraid to
  fully migrate away from at the time, but I'm ready now).

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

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
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, cld, grk, mus, gem, belonging to this
   dispatch's `research.73.cdx`, `research.73.cld`, `research.73.grk`, `research.73.mus`, `research.73.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.73.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.73.linker`, can find it:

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
├── <name>__mus.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

I'll start by opening the research checkout and reading the five registered reports, then do my own research on the codebase.

Now I'll read all five researcher reports through their canonical references.

Two reports were saved to files due to size. Let me read them.

Decisions roster read. Now let me read the key governing decisions and verify the disputed code facts in bob-cli.

Now verifying the disputed code facts in bob-cli (rewrite lane contract, commit-time prefix matching, completion ranking).

The capture-rewrite doc confirms it's "purely lexical except bounded route-policy reads" — a key fact against gem's claim. Let me check the rewrite source directly for config loads.

All key facts verified. Let me check the task's work log for in-flight work and survey the month directory for a non-colliding stem.

The work log entry is just this research swarm. Now I'll stage the new directory, move the reports, and write the consolidated report. Checking grk's directory first since it carries figure PNGs.

All files are in place. Now writing the consolidated report (no Mermaid diagrams authored or carried over — I reference grk's already-rendered figures by filename instead).

Now registering the consolidated report as a durable artifact for the linker.

The report is registered. Now I'll submit the SASE final declaration as my last action before the summary.

Consolidation complete. The five swarm reports and my own verification pass are merged into `202612/capture_type_auto_apply/capture_type_auto_apply__final.md` in the research repo (registered as `file:explicit:3a19a2c1bbb1f09398930133`), with the five source reports and grk's figures moved alongside it as `capture_type_auto_apply__{cdx,cld,grk,mus,gem}.md`.

**The consolidated recommendation, in brief:**

- **Build it — all five researchers said yes independently.** Your seven configured types have distinct first letters, so every type is one key today. But implement a general *minimal-unique-prefix* rule over the configured `types:` vocabulary, computed by bob and applied by the Mac, never a hardcoded "one key" and never inferred from visible menu rows (live probes show `#o` returns exactly one usable row — CHORE, a substring match — so row-counting would mis-expand).
- **Transport:** an additive `auto_apply` object on `bob capture-complete` (4 of 5 reports converged on this design under different names). I verified that gem's dissenting pick — a `capture-rewrite` rule — rested on a false premise: the rewrite lane is documented and coded as "purely lexical except bounded route-policy reads" and loads no theme config. gem's *latency* critique is real though, so the design bypasses the 50 ms debounce for this narrow trigger, generation-tags every application, and guards submit so a fast `=f⏎` can never submit unexpanded. gem's design stays documented as the fallback if on-Mac measurement shows the completion lane can't keep up.
- **Marker-only expansion** (`#f` → `#fix ␣`, exactly your spec); the configured lead stays on Tab, which keeps the old `#f⇥` reflex byte-identical. One Backspace peels back to `#` and reopens the menu, per your task.
- **Custom pomodoro names: retire creation, but as its own `feat(capture)!` change, not a prerequisite.** Three independent censuses agree you haven't used a non-type name since 2026-10-19 (0 across ~670–738 named sessions). Expansion works either way because create rows are excluded from the uniqueness domain; landing closure first removes the remaining ugly edge (a racing `=f⏎` silently creating a session named `F`). History, stats, composites of configured types, and `gcal` MEET all stay untouched.
- **Key guardrails from the swarm:** prefix-only matching (never substring), reserved clock tags (`#off`/`#on`) compete as blockers, hidden types block but are never auto-targets, today's open session names block `=`/`x=` expansion (so `=b` can't steal an open `BOB`), and overtype absorption only on `=`/`x=` — on `#` it would silently eat the first letter of titles like "Email…" after `#r` → `#read `.

Two sub-decisions are flagged for you in the report: whether the quoted `=#"LABEL"` escape hatch survives closure (I lean no, matching your "ready to migrate" framing), and whether CLI commit-time prefix matching in `select_named` gets tightened to exact (I lean defer).
