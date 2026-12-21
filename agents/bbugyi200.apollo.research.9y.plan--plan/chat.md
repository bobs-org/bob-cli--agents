# Chat History - ace-run (research.9y.plan--plan)

- **TIMESTAMP:** 2026-12-21 10:09:12 EST
- **MODEL:** claude/opus
- **AGENT:** research.9y.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_091020.md`

**Plan:** /home/bryan/.sase/plans/202612/task_picker_closed_scope.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/task_picker_closed_scope.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/task_picker_closed_scope/task_picker_closed_scope__final.md][1] | Lead research for bob.md#^links-closed-tasks; its audit of four contradictory closed-task models, six verified bugs, and the A1-A8 Open/Closed contract are this plan's baseline. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/task_picker_closed_scope/task_picker_closed_scope__final.md
> <!-- sase:links:end -->
> # Plan: Open by default, Closed on ⌘X: one scope contract for every Bob task picker
> Work `bob.md#^links-closed-tasks`. In Bryan's vault 90% of `#task` lines are history
> (668 open vs 6,063 closed or archived). Because pickers rank by score across the whole

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9y) %m:@xlarge
%wait:research.9y.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9y.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^links-closed-tasks task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

The label doesn't resolve from this project, so per the contract I'll use the record's `file:` ref snapshot.

I've read the research report (verdict: BUILD) and the decisions roster. Next I'm checking the report's main claims against the three repos before I write the plan.

Now the memory carve-out: the report's Phase 0 proposes a new `decisions:` strand, which the original request didn't ask for. I'll author that as a plan decision through the memory-write skill.

I now have everything needed for the plan. Writing it: an 8-phase epic covering bob-cli, then parallel Obsidian and Mac branches, ending with one docs check across all three repos.

I left out the `phases:` list in the frontmatter. Adding it now.

The plan passes validation. Proposing it.

Staged. Finishing through `/sase_final`.

I've submitted the implementation plan for `^links-closed-tasks` as an 8-phase epic; it's waiting for your approval. It spans bob-cli, bob-plugins and bob-mac-capture, and I made no code changes this turn.

**What it builds.** It follows the research report's recommendation (verdict: build it):
- **Open by default.** Every task picker that can show closed tasks opens on open tasks only.
- **⌘X for history.** Pressing ⌘X (Ctrl+X in Obsidian off macOS) switches to closed tasks, meaning Done, Cancelled and `done/` archives, newest close first. ⌘X again switches back.
- **No silent merging.** The Mac app's current habit of mixing closed tasks in when nothing open matches is removed.
- **Same look everywhere.** Every surface gets the same wording, an amber "Closed" pill, and `Done Dec 14` / `Cancelled Nov 30` badges on rows.
- **Bug fixes.** It fixes the six bugs the research found, including that the Linked From picker (`~~`) currently drops every editable closed task.

**Phases.**
1. bob-cli goes first.
2. Then three Obsidian phases and three Mac phases run in two parallel branches.
3. A final phase checks that wording and docs match across all three repos.

Each Mac phase has to pass the macOS CI run, because Swift can't be fully compiled on this host.

**Where the code differs from the report.** I checked the report's claims against all three repos, and all six bugs are real. The plan corrects these points:
- **Pull-In `((` band:** bob-cli already supports the open/closed flags in plain-text link completion, so this fix is Mac-only.
- **bob-cli docs:** `docs/capture.md` currently tells clients to fetch closed tasks when nothing open matches, which describes the silent merge. The first phase rewrites it.
- **Obsidian link API:** when a caller passes no scope, it keeps today's mixed ranking rather than defaulting to open as the report says. That way the Obsidian text-field link bands don't lose closed tasks before their own phase lands.
- **Version check:** I dropped the report's proposed check for older `bob` versions in the Linked From picker. An older `bob` just shows today's list of disabled rows.
- **Recurring chores:** I decided myself not to collapse repeated recurring chores into one `×N` row in this version, and listed it as a follow-up. It would need work in all three repos.

**Decisions waiting for your answer** (defaults in bold):
- **Depends On pickers:** Mac `&` and Obsidian `b` stay **open-only**, or also get ⌘X.
- **Wording:** **Closed / Open**, or keep "Completed". About 15% of closed tasks are Cancelled, which "Completed" mislabels.
- **Linked From in Closed mode:** **leave out** read-only `done/` and daily-note tasks, or list them greyed out.
- **⌘X with text highlighted:** **cuts the text** as usual instead of switching scope.
- **Decision record:** the report proposed recording this rule as a new memory decision. That defaults to **no**, since you didn't ask for memory changes.
