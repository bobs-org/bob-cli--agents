# Chat History - ace-run (research.a1.plan--plan)

- **TIMESTAMP:** 2026-12-21 16:05:25 EST
- **MODEL:** claude/opus
- **AGENT:** research.a1.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_151311.md`

**Plan:** /home/bryan/.sase/plans/202612/agent_machine_routing.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/agent_machine_routing.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/agent_machine_routing/agent_machine_routing__final.md][1] | Its recommended pull design, requirement adjustments, and phasing are this plan's baseline. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/agent_machine_routing/agent_machine_routing__final.md
> <!-- sase:links:end -->
> # Plan: Send Bob agent tasks to a chosen machine
> ## What changes for Bryan
> Type `%o:a` at the end of a task and Bob writes `%o:agent %sase:` with a machine menu

*See full plan file for details.*

## Prompt

%id(plan, clan=research.a1) %m:@xlarge
%wait:research.a1.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.a1.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^on-apollo task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I'll read the selected report and the plan skill first.

The canonical label isn't published yet, so I'm falling back to the record's `file:` snapshot, as the contract allows.

The report says build it. Next I'll read the governing decisions and check the report's load-bearing claims against the code.

The shell's working directory carried over into sase-bob, so I'll use absolute paths from here on.

I have what I need. I'll record the memory-skill use and pull the plan schema before writing.

Color choice confirmed (`#agent` is violet). Proposing.

I've staged an epic plan for `^on-apollo` for your review. It follows the swarm's report, which recommended building this. No code has changed, and I ran no builds or tests while checking the report against the repos and hosts.

**How it works:** you type `%o:a` at the end of a task and a machine menu opens. Press `p` for apollo or `t` for athena, add a recipe if you want one, then press Return. The choice is saved on the task's recipe block as `sase @apollo`, and only that machine claims and runs the task. Tasks with no machine still run on athena, so existing notes don't need migrating.

**Phases:** there are 11, across bob-cli, sase-bob, bob-plugins, chezmoi and the Mac app. Routing turns on only once every host has the new builds. The Mac menu waits until you've typed one real test task and it has run on apollo.

**Where I departed from the report, because the code or live hosts differ:**
- **Project limits:** the report's `dispatch_ok` setting no longer exists. Apollo is limited by which projects it has enabled, and it lacks actstat, roost, sase-bob, sase-spotify and snipstop. A task sent there for one of those is refused, with the reason shown.
- **Plugins ship first:** the Obsidian Task Card writes recipe blocks itself and would add a second one beside `sase @apollo`.
- **Menu letters:** `t` and `p` need a small new rule in Bob.
- **Colors:** athena is blue and apollo is orange, because the report's colors aren't in Bob's palette.

**Decisions for you in the review:**
1. How much may apollo launch on its own? The default is the same as athena, including public projects with no approval gate.
2. How should the block name its machine? The default is `sase @apollo`.
3. What should Return do on the untouched menu? The default writes `athena`, and a second Return submits.
4. How should the daily limit work? The default is 12 new requests per machine, so up to 24 a day instead of 12.
5. Should this be recorded in project memory? The default is no.

Telegram delivery for apollo's approval gates and a per-note default machine are left as follow-ups. Until the Agent Card phase ships, you can answer apollo's gates only in `sase tui` on apollo.
