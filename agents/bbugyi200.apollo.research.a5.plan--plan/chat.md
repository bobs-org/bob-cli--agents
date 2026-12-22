# Chat History - ace-run (research.a5.plan--plan)

- **TIMESTAMP:** 2026-12-21 23:47:32 EST
- **MODEL:** claude/opus
- **AGENT:** research.a5.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_224751.md`

**Plan:** /home/bryan/.sase/plans/202612/gmail_task_envelope_1.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/gmail_task_envelope_1.md`

> # Plan: Gmail task envelope in the Obsidian status bar
> ## Outcome
> This delivers the Bob task `^gmail-task-indicator`. A small pill appears in Obsidian's
> desktop status bar between the review footer and the Keep bulb:
> ```text
> [ review footer … ]   (✉ 2)›(◇ 1)   (💡 3)›(📥 4)   [agents]   [[ s t w n b ]]
>                       new or  due      Keep, unchanged
>                       replied again
> only news:            (✉ 2)
> only due again:       (◇ 1)

*See full plan file for details.*

## Prompt

%id(plan, clan=research.a5) %m:@xlarge
%wait:research.a5.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.a5.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^gmail-task-indicator task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I'll start with the report and the plan skill.

The report is read, and it recommends building. I'm now checking its main claims against the plugin source before writing the plan.

The core claims hold up so far. Next: how child bullets are read, how the memo is scheduled, and the CSS, docs and test conventions.

Found a gap in the report: Tasks rows carry only the task line, not its child bullets. I'm checking how child wires can be read from memory, and which events fire when only a child changes.

Every claim the plan depends on is now checked. One last look at bundle headroom and the shared Reading-view line helper, then I'll write the plan.

The plan is valid, but the proposal timed out before it reported Staged. I'm checking what it left behind before I retry.

Staged. Finishing through `/sase_final`.

I've proposed a plan for the Gmail task icon, and it's waiting for your approval. No product code has changed. It's sized for one coding agent, with all the code in `bob-ledger-tools` and only docs changes in bob-cli.

**What you'd get:** a small pill in Obsidian's bottom bar, between the review footer and the Keep bulb, with two counts:
- **Sealed envelope (red):** email tasks that are new, or have a reply since you last confirmed them.
- **Open envelope (orange, dashed):** email tasks that are due again.

The pill disappears when both counts are zero. Clicking goes to the task, and clicking again cycles to the next. It never contacts Gmail or writes to your vault.

**Where I departed from the research report**, after checking it against the code:
- **Icon:** the "wilted stem" the report wanted to reuse for the second count draws as a healthy sprout, so I chose an open envelope.
- **Email links in child bullets:** the pill can't see these from data already in memory. The plan adds a small background index and extends the reply badge to match.
- **Reading view:** the reply badge there appears to read the wrong line of the note. The plan proves that with a failing test, then fixes it.

**Questions in the plan** (each has a default):
1. Should the second count include follow-ups and deferrals that came due, or only stale tasks? Default: both.
2. Should a Blocked task light the pill when a newer reply arrives? Default: yes.
3. Should the first envelope be red or blue? Default: red, because blue already has other meanings in that bar.
4. Should the second icon be an open envelope or a newly drawn wilted flower? Default: open envelope.
5. Should the agent file a follow-up for replies that arrive the same day you confirm a Next or In Progress task? The pill would miss those until the task's next review. Default: yes.

When I checked your vault, all six open email tasks were confirmed with no newer reply, so the correct pill right now is no pill. This machine has no Obsidian, so the plan ends with a four-step check for you to run in the app.

The first proposal attempt timed out and left an unused copy, `gmail_task_envelope.md`, in `~/.sase/plans/202612/`. The live one is `gmail_task_envelope_1.md`.
