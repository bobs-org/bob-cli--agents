# Chat History - ace-run (research.7f.plan--plan)

- **TIMESTAMP:** 2026-12-21 08:37:33 EST
- **MODEL:** claude/opus
- **AGENT:** research.7f.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_074802.md`

**Plan:** /home/bryan/.sase/plans/202612/same_capture_dependencies.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/same_capture_dependencies.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/same_capture_dependencies/same_capture_dependencies__final.md][1] | Final swarm report; its grammar, planner, picker, and phasing are this epic's baseline. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/same_capture_dependencies/same_capture_dependencies__final.md
> <!-- sase:links:end -->
> # Plan: Same-capture dependencies (`&-`, `&^id`, draft-aware pickers)
> ## Context
> Bryan asked for `bob.md#^local-dep-capture-syntax`: capture syntax for depending on

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7f) %m:@xlarge
%wait:research.7f.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7f.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^local-dep-capture-syntax task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

The label didn't resolve from this project, so I'll use the record's `file:` ref snapshot as the contract allows.

Reading the research report is done (verdict: **Build**). Now I'm checking its key code claims against the repo before I write the epic plan.

Still verifying the report against code — next I'm checking the Mac Capture repo's capture-complete flag handling and bob-cli's project-note and capture-complete paths.

Checking how `:id` and requested block IDs work in capture today, then I'll draft the plan.

Verification complete. Writing the epic plan now.

The proposal is staged. Finishing through `/sase_final`.

I've proposed an 8-phase epic for `^local-dep-capture-syntax`, and it's waiting for your review; nothing starts until you approve it. The research verdict was **Build**, and I used its recommended design as the baseline. I checked its key code claims against master `12682e39a` and they all hold: the two fresh-stamp spots with no newborn check, the dependency graph rereading the vault on every call, the `.ok()` that drops errors in `item.rs:876` (open bead `bob-cli-11u`), grammar still at 52, and the Mac's existing grammar-revision gate.

**Design in brief:**
- **Syntax:** `&-` means "depends on the previous task in this capture". `&^id` means "depends on the task named `^id` in this capture", whether it sits above or below. The same forms work for `*`, `~` and `~~`, and they never fall back to tasks already in the vault.
- **Picker:** Mac Capture's picker gets an "In this capture" section first, so `. ↵` wires a chain in two keystrokes.
- **Planning:** a check up front catches bad references and cycles, then backward edges are written, then forward ones.
- **Vault:** nothing new is stored. It's all ordinary Depends On / Blocks lines.

**Phases:**
1. `list-directives` (small): fixes `bob-cli-11u`.
2. `born-together` (medium): three fixes that need no new syntax.
   - Tasks created in the same capture no longer get stamped fresh by `*` or by dependency drops.
   - Earlier preview cards show the final state.
   - The dependency graph reads the vault once per capture instead of once per dependency.
3. `draft-grammar` (medium): the new tokens, trailing `^id` on blank-line tasks, all the error messages, and the grammar bump to 53. Capture refuses the new tokens until phase 4.
4. `backward-edges` (medium): makes references to earlier tasks actually write; references to later tasks still refuse until phase 6.
5. `draft-complete` (medium): the picker data, behind a new `--draft-candidates` flag so older Mac builds see no change.
6. `forward-edges` (medium): references to later tasks, deferred Pomodoro links, a test that checks the output is identical however a 3-task dependency set is written, and the user docs.
7. `mac-picker` (medium): the Mac picker section, a single ⌘Z undo for two-line edits, highlighting, and the macOS CI run.
8. `project-bullets` (large, plans first): the same syntax on project-note bullets.

**Where I departed from the report:**
- **Step-by-step safety:** each intermediate release refuses the unfinished parts clearly rather than half-running them, because phases ship on the daily train.
- **Link deferral:** the report's rule for when to hold back a Pomodoro link missed one case: an earlier task's `*^id` pointing at a later task that has `:id`. I defined the rule fully.
- **Preview fix moved earlier:** stale preview cards already happen today with explicit `&route:id` references, so that fix moved to phase 2.
- **Endpoint underline:** `capture-parse` now also returns where the target task sits. The Mac can then underline it without working anything out itself.
- **Docs:** each phase documents what it ships instead of leaving it all to the Mac phase.

**Your five decisions at review:**

| Decision | Default |
|---|---|
| "Previous task" token | `&-` (rather than `&^`) |
| Trailing `^id` on blank-line tasks | Yes, a breaking change marked `!` |
| Picking an unnamed task further up | Add a suggested `^id` to it and insert `&^id`, as one undoable edit |
| Include `~` / `~~` relations | Yes |
| Record a new decision note | No, since you didn't ask for memory changes |

The report had six open questions, but a plan allows only five decisions, so I settled two myself:
- **Blocked tasks that have `:id`:** they keep today's behavior. They're created Blocked and not linked to today's Pomodoro, and their open prerequisites move up to Next.
- **Project bullets:** included as the last phase.
