# Chat History - ace-run (research.9v.plan--plan)

- **TIMESTAMP:** 2026-12-20 10:51:41 EST
- **MODEL:** claude/opus
- **AGENT:** research.9v.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261220_100600.md`

**Plan:** /home/bryan/.sase/plans/202612/gcal_private_note_editing.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/gcal_private_note_editing.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/gcal_private_note_editing/gcal_private_note_editing__final.md][1] | Lead consolidation for ^ez-event-task-note-edits; its verdict, rulings, R1–R7 requirement adjustments, and two-phase recommendation are this epic's baseline. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/gcal_private_note_editing/gcal_private_note_editing__final.md
> <!-- sase:links:end -->
> # Plan: Edit private event notes from `bob gcal`
> Task: `bob.md#^ez-event-task-note-edits` — _"Make it way easier to edit event task notes
> with `bob gcal`!"_ (it absorbed the superseded `^edit-acked-events`, so acked events are

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9v) %m:@xlarge
%wait:research.9v.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9v.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^ez-event-task-note-edits task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Reading the research report (done) and the size guidance / decisions roster, then I'll verify the report's key claims in the code before writing the plan.

Verifying the report's cited defects in `note.rs`, `note/write.rs`, and `ack.rs` — most check out so far.

Code claims check out. Now checking a couple of details that affect phase boundaries (Mac's call path for the optional `via` field, glossary terms that could go stale).

Now loading the memory-write skill, since the report proposes a new decision record (a memory change I must gate behind a plan decision).

Verification done; the report's claims hold, with one nuance (success JSON `warnings` are plain strings, so the "additive warning kind" is really one more warning string). Drafting the epic plan now.

Forgot the `phases:` list in the frontmatter — adding it now.

Plan is valid. Proposing it.

Staged. Finishing through `/sase_final`.

I've proposed an epic plan for `^ez-event-task-note-edits` and it's waiting for your review. Nothing starts until you approve it.

I followed the research report's recommendation to build. I checked its cited defects against the code at `746677ae1` and they hold. Two points in the code differ from the report, and the plan follows the code:
- **JSON warnings:** on a successful save, `warnings` in the JSON output is a list of plain strings. So the report's "additive warning kind" becomes one more warning string, and the JSON schema keeps its shape.
- **`via` field:** bob can't tell Bob Mac Capture apart from any other JSON caller. The report's `via: mac` is recorded as `via: json` instead.

I also found one bug the report didn't mention: the existing pickers (choosing an event or a scope) treat end-of-input as picking row 1 or "This event". The plan fixes that.

**The eight phases:**
1. **`lookalike-guard`** (medium): typing a bare route word like `love` asks `` `love` is a route · save it as @love? [Y/n/e] `` before saving. Every save then prints a line saying what the root became, e.g. `● love (was meet_inbox)`.
2. **`note-truth`** (small, runs alongside phase 1): if the notes journal can't be read, edits stop instead of treating the note as empty. It also fixes the `-a` list header, the scope label on events with no note, and which notes show as orphans.
3. **`edit-picker`** (medium): `bob gcal note -e` with nothing else, in a terminal, opens a numbered list grouped by day. It also fixes the bug where a title search opens the wrong occurrence of a repeating event. An unchanged edit saves nothing, and emptying an existing note asks before clearing it.
4. **`ack-keys`** (small): arrow keys no longer quit `bob gcal ack`, `b` goes back to the previous card, and a one-line grammar reminder shows above the note prompt.
5. **`session-extract`** (medium): moves the ack session's card and key handling into a shared module, with no change in behaviour.
6. **`edit-guards`** (medium): refuses to save over a note that changed while you were editing it, adds more context below the editor's cut line, and makes the clear and sync messages accurate.
7. **`browse-walk`** (medium): the picker opens a card per event with keys to edit, add a line, clear, switch scope, ack, adopt, open, and move between events.
8. **`browse-undo-orphans`** (small): adds single-step undo and clear-only cards for notes whose event is gone.

**Decisions for you at review:**
- **`bare_note_tty`** (default no): plain `bob gcal note` stays the static list; the picker lives on `-e`.
- **`browse_n`** (default append): `n` on a card adds a line rather than replacing the note.
- **`via_field`** (default yes): new note records say which surface wrote them.
- **`decision_record`** (default no): whether to add a decision record about the route guard. You didn't ask for one, so it's off by default.

I made three of the report's open questions myself instead of offering them: no full-screen interface, no new `-n` flag, and the Mac Capture fix-it is left as a follow-up note.

**You need to run this yourself on the Mac.** Two upcoming events still have this morning's bare `love` notes and will land with root `meet_inbox`. These two commands fix them:
```sh
bob gcal note -i b5g9a277620821njvq7gmge2p0 -- @love   # Lenny's Birthday · Mon Dec 21
bob gcal note -i tkbtcl86ce782ut6p7n0r0u914 -- @love   # Christmas Eve party · Thu Dec 24
```
