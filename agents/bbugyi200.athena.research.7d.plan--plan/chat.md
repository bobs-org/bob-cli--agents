# Chat History - ace-run (research.7d.plan--plan)

- **TIMESTAMP:** 2026-12-20 10:55:20 EST
- **MODEL:** claude/opus
- **AGENT:** research.7d.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261220_100516.md`

**Plan:** /home/bryan/.sase/plans/202612/bob_bead_task_mirror.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_bead_task_mirror.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md][1] | Consolidated four-researcher report whose recommended solution and adjustments A1-A11 this epic implements |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md
> <!-- sase:links:end -->
> # Plan: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task
> This epic implements the BUILD recommendation of the consolidated research report
> `research:202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md`, which answers the

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7d) %m:@xlarge
%wait:research.7d.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7d.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^fix-sase-bob task in the ~/bob/sase_bob.md file.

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

Reading the research report (verdict: BUILD) and the decisions roster before I write the plan.

Checking active beads for the 117.1 repair status and any overlap, then I'll verify the bob-cli code claims.

Verified the bob-cli snapshot code matches the report; now checking the image-export path, CLI flags, and docs that Phase B would touch.

Now opening the sase-bob, sase, and sase-core repos (via the repo skill) to spot-check the report's claims about code outside bob-cli.

Code claims check out across all four repos. Checking whether the sase-bob claim skill text and memory mention the publish gate, since A4 would make that text false.

Checking the sase-core task-import decision table and bob-cli's managed-link anatomy so phase contracts use real names.

Designing the phase graph now; checking requirement state names and how sase-bob reads bead-store visibility so the contracts are exact.

Phase graph is settled (8 phases across 4 repos). Quickly reading bob-cli's CLI and docs rules so the bob-cli phases comply.

I have what I need. Writing the epic plan now.

Validation passed. One tightening: unverifiable content should always hold, so `over_cap_media` should cover over-cap files only.

Staged. Finishing through the final declaration.

I wrote the implementation plan as an 8-phase epic across four repos (sase-core, bob-cli, sase, sase-bob). It passed validation and is staged for your review; nothing runs until you approve it.

The research said "build", and its fixes A1–A11 are the plan's starting point. The core change: every bead a Bob task produces (by dispatch, redo or claim) carries all of the task's authored content. Anything that can't be mirrored either shows a labelled placeholder or holds the request with a named reason. Nothing is silently replaced by `·` any more, which is how the video in `sase-21q` was lost.

**Phases:**

| Phase | Repo | Depends on | What it does |
| --- | --- | --- | --- |
| `core-media-policy` | sase-core | — | Fixes HEIC/AVIF/M4A file-type detection, adds MP3, and adds a rule for which mirror attachments may be public. The existing image rule stays as is. |
| `bob-requests-rows` | bob-cli | — | `bob agents requests` gains the task's rows in order, inline links as structured pieces, every embed and clip, and metadata. All additions; old fields unchanged. |
| `sase-attachment-import` | sase | core-media-policy | Imports video, audio, PDF and text, checking each file's contents with no new dependencies. |
| `bob-requests-export` | bob-cli | bob-requests-rows | Adds the task's DEPENDS ON / LINKS / BLOCKS lines, plus `--attachment-index/-a` with the same safety checks as `--image-index`. |
| `bob-sase-renderer` | sase-bob | bob-requests-rows | One renderer shared by dispatch, redo, claim and the `#bob` prompt. Requirements are no longer truncated, and a test proves nothing bob reports goes missing. |
| `bob-sase-media` | sase-bob | renderer, import, export | Attachments go out through the new import and are as public as the bead store. The claim publish gate is retired for mirror attachments. |
| `bob-sase-links` | sase-bob | media, export | Link handling, a Related section, a task-locator header, and a narrower leak check in harvest. |
| `mirror-tooling-proofs` | sase-bob | links | A read-only `sase bob mirror <locator>` preview, real-store end-to-end proofs (including the `sase-21q` video), and docs. |

**Your decisions at review** (my default first):
1. `mirror_audience`: claims publish mirror attachments with no gate, per your 10:19 note (`public_ok`), or keep 117.1's private-plus-gate behaviour for claims (`host_only`).
2. `link_policy`: keep link text, vetted https URLs, `bead:<id>` links and the locator (`surgical`), or keep today's stripping (`strip`).
3. `over_cap_media`: a file over the public size cap holds the request (`hold`), or attaches privately (`private`).
4. `retired_reqs`: one marked line per retired requirement (`stubs`), or a single count line (`count`).
5. `media_scope`: audio and PDF ship in this epic (`all`), or video and clips first.

The research's sixth question, live sync, I decided myself. The last phase stores a digest of each mirror and proposes follow-ups for one-way live sync and for refreshing open beads.

**Where the code differs from the report** (the plan follows the code):
- **bob-cli-117.1 hasn't fully landed.** Its landing agent found remaining claim bugs in sase-bob, and a repair is still pending. Each sase-bob phase reads that epic first and fixes the overlapping bugs itself if the repair hasn't landed.
- **The locator header is a privacy change.** Bead references are a digest precisely so the vault location stays hidden, so showing the locator falls under `link_policy`.
- **Clips are plain links.** Bob clips are ordinary `[[file/clip-…]]` links, not `![[…]]` embeds, so the bob-cli phase looks for links into the clip folder too.
- **Requirement loss happens in sase-bob.** bob-cli already sends full requirement state and the locator; sase-bob drops them.
- **The preview has no `--dry-run` flag.** It ships as plain `sase bob mirror <locator>`, which is always read-only.

**One rollout effect:** bob-cli only reaches the machine through the daily release train. Until the installed `bob` has the new fields, the updated sase-bob will hold all new mirrors with `media_capability` rather than create lossy beads. Both bob-cli phases land first, so that should last about a day at most.

The research report's label didn't resolve from this project, so I read it through its file snapshot instead.
