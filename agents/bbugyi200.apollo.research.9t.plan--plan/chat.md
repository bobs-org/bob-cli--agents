# Chat History - ace-run (research.9t.plan--plan)

- **TIMESTAMP:** 2026-12-18 21:43:30 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9t.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_205035.md`

**Plan:** /home/bryan/.sase/plans/202612/youtube_ref_notes.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/youtube_ref_notes.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/youtube_ref_notes/youtube_ref_notes__final.md][1] | Consolidated architecture, empirical YouTube endpoint verification, requirement adjustments (R1-R6), and open-question defaults for YouTube video references. |
> [1]: https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/youtube_ref_notes/youtube_ref_notes__final.md
> <!-- sase:links:end -->
> # Plan: YouTube Video References (`ref_type: videos`)
> Implements `bob.md#^youtube-ref-notes` based on the consolidated research report
> `research:202612/youtube_ref_notes/youtube_ref_notes__final.md` (verdict: **BUILD**).

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9t) %m:@xlarge
%wait:research.9t.final %q(1.5x)
#gh:gh_bobs-org__bob-cli 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9t.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^youtube-ref-notes task in the ~/bob/gkeep_inbox.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Staged the epic implementation plan for YouTube video references (`ref_type: videos`) derived from `research:202612/youtube_ref_notes/youtube_ref_notes__final.md` (read via snapshot `file:explicit:0bf18d0e2a88b9d56e65018b`).

### Staged Proposal

- **Tier:** `epic` (`staged_ref: 24e37f4e-b51d-4372-8d26-deafc9e233c3`)
- **Lineage:** `links:` `derives-from` entry pointing to `research:202612/youtube_ref_notes/youtube_ref_notes__final.md`
- **Validation:** `sase plan validate` passed with 0 errors and 0 warnings; `sase plan propose` succeeded and staged the handoff (`submission_required: false`, no dirty repos).

### Phase Graph (6 phases)

1. `youtube-url-identity-routing` (`medium`, `bob-cli`, deps: none) — Synchronous `YouTubeLink` parser, title/stem hashtag hygiene, `RouteHint::Video`, exclusion policy (checking both original and canonical host), `youtube:<ID>` identity index, `highlights.youtube.*` config, `duration_seconds` / `video_format` / `shared_at_seconds` marker & `props/roles.rs` registration, and capture `%l` lane with `bench_capture` verification.
2. `youtube-metadata-dossier-render` (`medium`, `bob-cli`, deps: `youtube-url-identity-routing`) — 4-tier bot-gate-resilient extraction (`oEmbed` floor → `/shorts/<ID>` + `ytInitialData` → optional Data API v3 → poster cascade), `youtube_video` Short Poster and Long-Form Dossier PDF templates in `web_clip_render.py`, and write-once `video.json` source-store persistence.
3. `youtube-create-ingest-gkeep` (`medium`, `bob-cli`, deps: `youtube-metadata-dossier-render`) — `bob ref create` (`youtube_route.rs`), background `ingest_url`, Google Keep offline titled-video candidate + online `oEmbed` title verification & repeat-`?t=` handling, CLI help, and reference docs (`!` contract commit).
4. `obsidian-video-ref-card` (`medium`, `bob-plugins`, deps: `youtube-create-ingest-gkeep`) — `videos` vocabulary & Reading Board kind map, sub-minute duration formatting, `Short` pill, primary `▶ Watch` / `▶ Watch · M:SS` + `From start ↗` access chips, Copy Moment modal (`Esc`/`q`/`Ctrl+[`), and `bob plugins sync`.
5. `mac-refs-video-support` (`medium`, `bob-mac-capture`, deps: `youtube-create-ingest-gkeep`, runs in parallel with Phase 4) — `CaptureRefPresentation` `%l` hint ordering fix, `RefKind.video` (`.red`, `play.rectangle.fill`), Inspector Page-1 thumbnail, channel captions, search synonyms, `⇧Return` open-source shortcut, Copy card `V` video moment action, and exact-SHA macOS CI verification.
6. `vault-refs-base-and-migration` (`small`, `expect_commit: false`, deps: `obsidian-video-ref-card`, `mac-refs-video-support`) — Add `🎬 Video` to `~/bob/refs.base` and execute the guarded two-video migration (`CikQoscoTsQ` and `zASe_52Wtfw`).

### Embedded Plan Decisions (5 choices covering Q1–Q6)

1. `youtube_metadata_tier` (Q1) — default `zero_config` (`oEmbed` + `ytInitialData` + `/shorts/<ID>`, auto-enabling Data API v3 when configured).
2. `keep_repeat_timestamp` (Q5) — default `file_task` (file an ordinary task linking `[[ref/videos/<stem>]]` + timestamped URL).
3. `music_youtube_routing` (Q4) — default `exclude_music` (keep `music.youtube.com/*` as ordinary tasks).
4. `unfiltered_library_visibility` (Q6) — default `show_in_all` (show `videos` in unfiltered Reading Boards and Bob Refs `All`).
5. `two_share_migration` (Q2 + Q3) — default `bob_and_read` (`CikQoscoTsQ` in `bob.md` open; `zASe_52Wtfw` in `kelly.md` as `read` linked from `^grim-reaper-video`).

### Code-Verified Adjustments Called Out in the Plan

- **Bob Refs shortcut (`bob-mac-capture`):** Replaced bare `W` with `⇧Return` (`Shift-Return`) because `RefsKeyRouter.swift` routes unmodified printable keys to search and `RefsCopy.swift` already assigns `W` to `.wikiLink`.
- **Capture `%l` preview ordering (`bob-mac-capture`):** `CaptureRefPresentation.swift::detailText` checks `isQueued` before `ref.listenHint` (inverting `src/native/capture/output.rs`); Phase 5 reorders them so queued `%l` previews show the ignored hint.
- **Saved-source route & marker lists (`bob-cli`):** Added `"youtube_video"` registration in `src/native/ref_library/attach.rs` (alongside `source_store.rs` / `web_source.rs` / `overwrite/execute.rs`), added `duration_seconds`, `video_format`, and `shared_at_seconds` to `COMMON_USER_FIELDS` as well as `MARKER_EXTRA_ORDER` and `props/roles.rs`, and included `.video` in `RefsCaption.swift` for channel captions.
