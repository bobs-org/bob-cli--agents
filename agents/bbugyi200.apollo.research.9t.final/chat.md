# Chat History - ace-run (research.9t.final)

- **TIMESTAMP:** 2026-12-18 21:27:48 EST
- **MODEL:** agy/gemini-4-carbon-high
- **AGENT:** research.9t.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_205035.md`

## Prompt

%clan(research.9t, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to work the ^youtube-ref-notes task in the ~/bob/gkeep_inbox.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.]]) %id:research.9t.final %m:@xxl
%wait:research.9t.cdx %wait:research.9t.grk %wait:research.9t.gem %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are the lead researcher: 3 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to work the ^youtube-ref-notes task in the ~/bob/gkeep_inbox.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

A planning agent, `research.9t.plan`, will turn your report into an implementation
plan, so state your verdict (build, don't build, or not yet) plainly and give every
open question a recommended default.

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
   in cdx, grk, gem, belonging to this
   dispatch's `research.9t.cdx`, `research.9t.grk`, `research.9t.gem` dependencies, matching by `wait_name` and the canonical research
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
   agent `research.9t.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent `research.9t.linker` and planning
   agent `research.9t.plan` can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__grk.md
├── <name>__gem.md
└── <name>__final.md
```

## Response

Opened the research sidecar repository and loaded the reference architecture decisions; reading the three predecessor research reports and the live vault task block next.
Read all three predecessor reports via `sase artifact read`; next I am opening the linked `bob-plugins` and `bob-mac-capture` repositories and verifying the codebase seams and live vault links to resolve disagreements across the reports.
Verified the URL routing conventions, property-role invariants, Ref Card and Chapters cabinet implementations, and live YouTube `oEmbed` and `/shorts/<ID>` responses; next I am organizing the `<month-dir>/<name>/` directory and rendering our Mermaid diagrams under the PDF configuration.
Moved all three predecessor reports into `202612/youtube_ref_notes/` and visually verified our zero-crossing Mermaid routing diagram at 90.0% PDF fit; next I am writing the consolidated report `youtube_ref_notes__final.md`, registering its durable artifact snapshot, and submitting the turn's final declaration.
Consolidated all three predecessor reports (`cdx`, `grk`, `gem`) and lead verification into the `202612/youtube_ref_notes/` research bundle and registered the durable artifact snapshot.

### Files & Registered Snapshot

- **Consolidated report:** [youtube_ref_notes__final.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/youtube_ref_notes/youtube_ref_notes__final.md)
  - Artifact label: `research:202612/youtube_ref_notes/youtube_ref_notes__final.md`
  - Artifact ref: `file:explicit:0bf18d0e2a88b9d56e65018b` (`id: explicit:0bf18d0e2a88b9d56e65018b`, stored at [youtube_ref_notes__final-82a2c7f0757b.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261218205039/youtube_ref_notes__final-82a2c7f0757b.md))
- **Moved predecessor reports:**
  - [youtube_ref_notes__cdx.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/youtube_ref_notes/youtube_ref_notes__cdx.md)
  - [youtube_ref_notes__grk.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/youtube_ref_notes/youtube_ref_notes__grk.md)
  - [youtube_ref_notes__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/youtube_ref_notes/youtube_ref_notes__gem.md)

### Verdict & Summary for `research.9t.plan`

- **Verdict: BUILD** — implement YouTube single-video support as a PDF-backed **`ref_type: videos`** (`lib/videos/<stem>.pdf`, `ref/videos/<stem>.md`) media dossier route with **`RouteHint::Video` (`"video"`)**, modeled directly on the shipped Spotify (`podcast_route.rs`) and Audible (`audiobook_route.rs`) routes.
- **Key empirical findings & resolved conflicts:**
  1. **Bare-share trigger + Google Keep `oEmbed` title check:** Both real Android YouTube → Keep shares (`CikQoscoTsQ` and `zASe_52Wtfw`) arrived in Keep with `title = <video title>` and **`links: []`** (no `WebLink` preview). Keep `bob capture`, `bob gkeep list`, and `bob gkeep pull -d` 100% offline (classifying titled YouTube shares without a `WebLink` as candidates), and verify `fold_title(note.title)` against YouTube `oEmbed` during `bob gkeep pull` — filing a `videos` reference on match and preserving an ordinary task on mismatch (protecting human-written errands like `Show grim reaper video to Kelly!`).
  2. **Bot-gate-resilient 3-tier metadata & Short-detection ladder:** Unauthenticated `yt-dlp` and `ytInitialPlayerResponse` failed 4/4 on Linux (`LOGIN_REQUIRED`), whereas `oEmbed` (<100 ms floor, fail closed), non-redirecting `GET /shorts/<ID>` (`HTTP 200` + exact `lengthSeconds` proves Short even for `youtu.be/<ID>` shares; `HTTP 303` proves standard video), and watch-page `ytInitialData` (publish date, description, creator chapters, and auto-chapters) succeeded 4/4 without auth, backed by optional YouTube Data API v3 (`highlights.youtube.api_key` / `BOB_YOUTUBE_API_KEY`) and `oar2.jpg`-first vertical poster frames for Shorts.
  3. **Clean Markdown, two adaptive Dossier PDFs, and native Watch/Moment UX:** Strip trailing `#hashtag` runs from display titles/stems so `v2_birth_body`'s `# <title>` H1 never pollutes Obsidian's tag index; register `duration_seconds`, `video_format: short`, and `shared_at_seconds` as `owned_derived` keys; render a **1-Page Short Poster** or **16:9 Long-Form Video Dossier** (with clickable `?t=` chapters indexed in `code.json`); add **`▶ Watch`** (`▶ Watch · M:SS` + `From start ↗`), sub-minute `45 sec` duration display, and **Copy moment** (`[1:23](...&t=83s)`) on Obsidian's Ref Card plus `RefKind.video` (`.red`, `play.rectangle.fill`, Page-1 thumbnail, `W` shortcut) in Bob Refs — without fragile `app://obsidian.md` Electron `<iframe>` embeds (YouTube Error 153) or Book Project `[!chapters]` collisions.
  4. **Guarded two-share migration:** File `CikQoscoTsQ` as an open `ref/videos/` reference in `bob.md` (`^ref-credits-to-gasisa-ai`, superseding `^goku-vs-satima` with zero dual-engine non-`^ref-` residence hacks), and file `zASe_52Wtfw` via `bob ref create ... -P kelly -s read` linked inside `kelly.md#^grim-reaper-video` so `kelly.md` retains a single open errand task.
